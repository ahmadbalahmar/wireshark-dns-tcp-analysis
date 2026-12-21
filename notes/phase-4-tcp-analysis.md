# Phase 4 - TCP Analysis

## The big idea
- **DNS (UDP) = postcards**: one question, one answer, no connection.
- **TCP = a phone call**: reliable, ordered delivery, in 3 parts:
  1. **Three-way handshake**: dial and say hello (SYN, SYN-ACK, ACK)
  2. **Data transfer**: the actual talking
  3. **Teardown**: say goodbye and hang up (FIN, ACK)

## The conversation I analysed
- `curl http://example.com` -> **stream 125**, frames **7335-7347** (11 packets), at about 357.5 s
- IPv6, my port **51544** -> server port **80** (HTTP, unencrypted)
- Filter: `tcp.stream eq 125` (or `http.request` -> right-click -> Conversation Filter -> TCP)
- Reading tips: click **No.** to sort oldest -> newest; hide DNS-only columns so **Info** is visible

## How to read an Info line
`51544 -> 80 [SYN] Seq=0 Win=65535 Len=0 MSS=1440 WS=256 SACK_PERM`

| Part | Meaning |
| --- | --- |
| `51544 -> 80` | Direction: me -> server (`80 -> 51544` = server -> me) |
| `[SYN]` | Flag = type of message |
| `Seq` | Where this data starts (page number) |
| `Ack` | Next byte I expect from the other side |
| `Win` | Window: how much I can receive before I must ACK (my inbox size) |
| `Len` | Bytes of data inside (0 = just a signal) |
| `MSS=1440` | Max data per packet |
| `WS=256` | Window scale: multiply Win by 256 |
| `SACK_PERM` | Report exactly which parts were lost |

## TCP flags
| Flag | Meaning |
| --- | --- |
| SYN | "Let's start a conversation" |
| ACK | "I received your data" |
| PSH | "Real data inside, deliver it now" |
| FIN | "I'm done, close politely" |
| RST | "Stop now!" (abrupt hang-up) |

## The 11 packets
| Frame | Who | Info | Plain words |
| --- | --- | --- | --- |
| 7335 | Me | [SYN] Seq=0 | Hello, can we talk? |
| 7336 | Server | [SYN, ACK] Seq=0 Ack=1 | Yes, I hear you. Do you hear me? |
| 7337 | Me | [ACK] Seq=1 Ack=1 | Yes. **Connected** |
| 7338 | Me | GET / HTTP/1.1 (75 bytes) | Please send your homepage |
| 7340 | Server | [ACK] Ack=76 | Got your 75 bytes |
| 7341 | Server | [PSH, ACK] Len=928 | Here's the page (biggest packet, 1002 bytes) |
| 7342 | Server | HTTP/1.1 200 OK (5 bytes) | That's the end. 200 OK = success |
| 7343 | Me | [ACK] Ack=934 | Got all 933 bytes |
| 7344 | Me | [FIN, ACK] | Goodbye (I closed first) |
| 7346 | Server | [FIN, ACK] Ack=77 | Goodbye too |
| 7347 | Me | [ACK] Ack=935 | OK, bye. **Closed** |

(7339 and 7345 are other background packets, hidden by the filter.)

## Seq/Ack rule
- **Ack = the other side's Seq + bytes received**
  - My GET: Seq 1 + 75 bytes -> server Ack **76**
  - Server's answer: Seq 1 + 933 bytes -> my Ack **934**
- **SYN and FIN count as 1 "phantom" byte** each (that's why Ack=1, 77, 935).
- Wireshark shows **relative** numbers (from 0). Real starting numbers are **random** (mine 2781726541, server 334874295) to prevent **session hijacking**.
- `[TCP PDU reassembled in 7342]` = the page was split across 7341 + 7342; Wireshark glued it together.

## Timing and sizes
- **RTT (round-trip time) about 50 ms** (SYN -> SYN-ACK; also `[iRTT]` under SEQ/ACK analysis in 7336)
- Whole conversation: **about 0.23 s**
- Length 86 = handshake (carries options), 74 = empty flag packet, 149 = GET, 1002 = web page

## HTTP vs HTTPS
| | HTTP (80) | HTTPS (443) |
| --- | --- | --- |
| TCP handshake | Same | Same |
| Content readable? | Yes (Follow TCP Stream shows everything) | No, encrypted (TLS "Application Data") |
| Website name visible? | Yes | **Yes, in the SNI** of the Client Hello |
| IPs, ports, timing, sizes visible? | Yes | Yes |

## Bonus finding: SYN retransmissions (stream 59)
- Browser tried neverssl.com over **IPv4** (192.168.1.110 -> 34.223.124.45:80). **No answer.**
- SYN retries: frames 3494, 3640, 3965, 4169, 4353 at about 244, 245, 247, 251, 259 s
- Waits **1 -> 2 -> 4 -> 8 s** = **exponential backoff** (doubles each time)
- Page still loaded over **IPv6** (tried in parallel = **"Happy Eyeballs"**)

## FIN vs RST
- **FIN** = polite close, both sides say goodbye, no data lost (my curl conversation).
- **RST** = abrupt stop: refused connection, error, or a fast close. Many RSTs from many ports can mean a **port scan**.

## Security lessons
- **SYN flood**: thousands of SYNs, almost no final ACKs (denial of service).
- **Port scan**: one source sending SYNs to many ports; open ports reply SYN-ACK, closed ones RST.
- **Session hijacking**: injecting fake packets; random sequence numbers make it hard.
- **HTTP** is readable by anyone on the path; **HTTPS** hides content but leaks the site name via SNI.

## Filters for this phase
```
tcp.stream eq 125                            the curl conversation
tcp.stream eq 59                             the failed IPv4 SYNs
http.request                                 HTTP requests
tcp.flags.syn == 1 && tcp.flags.ack == 0     every connection attempt (SYN)
tcp.flags.fin == 1 || tcp.flags.reset == 1   connection endings (FIN / RST)
tcp.analysis.retransmission                  packets sent again
tcp.analysis.flags                           all TCP problems Wireshark spots
tls.handshake.type == 1                      TLS Client Hello (SNI website name)
tls.handshake.extensions_server_name         SNI names as a field/column
```

## Useful actions
- Right-click a packet -> **Follow -> TCP Stream** (read the conversation as text)
- **Statistics -> Flow Graph** (tick "Limit to display filter")
- Right-click a packet -> **Conversation Filter -> TCP**

## To do
- [ ] Follow TCP Stream on 7338
- [ ] Flow Graph of stream 125
- [ ] HTTPS comparison (find an SNI name)
- [ ] Screenshots (blur my `2a00:...` address): `06-tcp-handshake.png`, `07-follow-tcp-stream.png`, `08-tcp-teardown.png`, `09-flow-graph.png`, `10-syn-retransmissions.png`
- [ ] Answer: Why does TCP need a handshake? FIN vs RST? What does HTTPS hide and not hide? What do a SYN flood and a port scan look like?
