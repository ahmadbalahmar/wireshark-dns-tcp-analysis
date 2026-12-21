# Phase 5 - Evidence (comments, screenshots, safe capture)

## What was made
- `capture/lab-capture-evidence-anonymised.pcapng`: **24 evidence packets** with **22 packet comments**. Safe to publish.
- `screenshots/03` to `11`: real Wireshark screenshots taken from that safe file.
- The original `capture/lab-capture.pcapng` is **unchanged** (keep it private).

## What "anonymised" means
| Real value | Replaced with | Why |
| --- | --- | --- |
| Public IPv6 `2a00:...` | `2001:db8:1:5400::a` | `2001:db8::` is the official "documentation" range, never used on the real internet |
| Link-local `fe80::2534:...` | `fe80::110` | Shorter and easy to read |
| Laptop MAC | `02:00:00:aa:aa:01` | Fake hardware address |
| Router MAC | `02:00:00:bb:bb:01` | Fake hardware address |
| `192.168.1.110` and server IPs | kept | Private or public servers, not personal |
Checksums were recalculated, so Wireshark sees every packet as valid.

## Frame numbers: original -> evidence file
Times in the evidence file start at its first packet, so they differ from the original.

| Evidence | Original | What |
| --- | --- | --- |
| 1 | 1143 | DNS query gmail.com.local |
| 2 | 1157 | DNS query gmail.com (ID 0x0003) |
| 3 | 1158 | DNS response, 5 MX |
| 4 | 1289 | NXDOMAIN after 8.04 s |
| 5-9 | 3494, 3640, 3965, 4169, 4353 | IPv4 SYN + 4 retransmissions (1, 2, 4, 8 s) |
| 10-11 | 4536-4537 | TLS Client Hello (SNI neverssl subdomain) |
| 12-13 | 5914, 5916 | DNS A example.com |
| 14-24 | 7335-7347 | Full curl TCP conversation (stream 125 originally, stream 2 here) |

## Screenshots
| File | Shows |
| --- | --- |
| 03-dns-query.png | Query fields, Response bit = 0, recursion desired, [Response In: 3] |
| 04-dns-response.png | Flags 0x8180 No error, 5 MX answers, TTL 408 s |
| 05-dns-nxdomain.png | Reply code: No such name (3), root SOA, [Time: 8.04 s] |
| 06-tcp-handshake.png | All 11 packets, SYN details, raw Seq 2781726541, "Conversation completeness: Complete" |
| 07-follow-tcp-stream.png | Readable HTTP request (red) and response (blue) |
| 08-tcp-teardown.png | Client FIN, ACK: Seq 76, Ack 934 |
| 09-flow-graph.png | Arrow diagram of the 11 packets |
| 10-syn-retransmissions.png | 5 SYNs, Delta 1, 2, 4, 8 s, "Incomplete, SYN_SENT" |
| 11-tls-client-hello-sni.png | Client Hello with Extension: server_name visible |

## Useful filters in the evidence file
```
frame.comment           all annotated packets
dns                     DNS evidence
tcp.port == 51544       the curl conversation
tcp.port == 64900       the failed SYN retries
tls.handshake.type == 1 the Client Hello
```
