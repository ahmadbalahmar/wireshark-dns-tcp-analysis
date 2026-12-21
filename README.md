# DNS & TCP Traffic Analysis with Wireshark

I captured my own lab traffic and analysed it packet by packet, explaining how DNS resolution and TCP connections really work, and what a defender can and cannot see on the wire.

📄 **[Read the full report](report/analysis.md)** · [PDF version](report/analysis.pdf) · [Display filters used](filters.md)

---

## Key findings

- **Failed DNS lookups are slow.** Names that exist were answered in a **median of 6 ms**, but **28 of 29 NXDOMAIN ("no such name") answers took 6–8 seconds**. This explained the `DNS request timed out` messages I saw in `nslookup`: Windows first tries the search suffix (`gmail.com.local`), and the router is very slow to report that it doesn't exist.
- **Complete TCP lifecycle documented.** A `curl` request to example.com showed the 3-way handshake, data transfer with Seq/Ack verification (Ack = Seq + bytes received), and a graceful FIN close: **11 packets, ~50 ms round-trip time, 0.23 s in total**.
- **TCP exponential backoff observed.** An IPv4 connection attempt was never answered, and the SYN was retried after **1, 2, 4 and 8 seconds**. The page loaded over IPv6 instead.
- **Plaintext exposure.** All DNS lookups and HTTP traffic were readable. HTTPS hid the content, but the **website name still leaked through SNI** in the TLS Client Hello.
- **Other observations:** the router **refuses the newer HTTPS DNS record type** (32 REFUSED answers), Windows repeatedly queried **`wpad.local`** (a known proxy-hijacking vector), and a one-letter typo (`exmaple.com`) resolved to a real registered domain (**typosquatting**).

## Screenshots

| DNS: failed lookup took 8.04 s | TCP: 3-way handshake and full conversation |
| --- | --- |
| ![NXDOMAIN](screenshots/05-dns-nxdomain.png) | ![TCP handshake](screenshots/06-tcp-handshake.png) |
| **HTTP is readable in plaintext** | **SYN retries with exponential backoff** |
| ![Follow TCP stream](screenshots/07-follow-tcp-stream.png) | ![SYN retransmissions](screenshots/10-syn-retransmissions.png) |

<details>
<summary>All 11 screenshots</summary>

| # | Screenshot | What it shows |
| --- | --- | --- |
| 01 | [Protocol hierarchy](screenshots/01-protocol-hierarchy.png) | IPv6 vs IPv4, DNS, QUIC, TLS, background protocols |
| 02 | [Conversations](screenshots/02-conversations.png) | 72 IPv4 / 128 TCP / 591 UDP conversations in 6.5 min |
| 03 | [DNS query](screenshots/03-dns-query.png) | MX query for gmail.com, Transaction ID 0x0003 |
| 04 | [DNS response](screenshots/04-dns-response.png) | 5 MX records, TTL 408 s, matching ID |
| 05 | [NXDOMAIN](screenshots/05-dns-nxdomain.png) | "No such name" after 8.04 s |
| 06 | [TCP handshake](screenshots/06-tcp-handshake.png) | SYN details, random ISN, complete conversation |
| 07 | [Follow TCP stream](screenshots/07-follow-tcp-stream.png) | Readable HTTP request and response |
| 08 | [TCP teardown](screenshots/08-tcp-teardown.png) | Client FIN, graceful close |
| 09 | [Flow graph](screenshots/09-flow-graph.png) | The 11-packet conversation as a diagram |
| 10 | [SYN retransmissions](screenshots/10-syn-retransmissions.png) | Backoff 1, 2, 4, 8 s; "Incomplete, SYN_SENT" |
| 11 | [TLS Client Hello](screenshots/11-tls-client-hello-sni.png) | SNI reveals the site name despite encryption |

</details>

## What's inside

```
├── report/
│   ├── analysis.md      full analysis report
│   └── analysis.pdf     PDF version
├── screenshots/         11 annotated Wireshark screenshots
├── capture/
│   └── lab-capture-evidence-anonymised.pcapng   24 evidence packets, 22 packet comments
├── notes/               my learning notes for each phase
└── filters.md           every display filter used, with explanations
```

To explore the evidence yourself, open the `.pcapng` file in Wireshark and apply the filter `frame.comment` to see all annotated packets.

## How I did it

1. **Lab setup:** Wireshark 5.0 with Npcap and TShark on Windows 11.
2. **Planned capture:** flushed the DNS cache, then ran a scripted set of actions (`nslookup` A/MX lookups, a non-existent domain, HTTP and HTTPS sites, `curl`) while capturing 7,701 packets over about 6.5 minutes.
3. **Setup for analysis:** custom profile, columns (DNS name, Transaction ID, TCP stream index) and display filters.
4. **DNS analysis:** matched queries to responses by Transaction ID, decoded flags, reply codes and TTLs, and measured response times.
5. **TCP analysis:** followed one conversation through handshake, data and teardown, verified the Seq/Ack arithmetic, compared HTTP with HTTPS, and investigated retransmissions.
6. **Evidence:** trimmed the capture to 24 evidence packets, anonymised it, added packet comments and took screenshots.
7. **Report:** documented the findings and security implications.

## Skills demonstrated

Wireshark · TShark · packet capture · display filters · TCP/IP · DNS · UDP vs TCP · TLS/SNI · HTTP · network troubleshooting · traffic anonymisation · technical reporting

## Ethics and privacy

All traffic was captured from **my own device on my own network**. The raw capture is **not published**. The published evidence file contains only the 24 packets discussed in the report; my public IPv6 address was replaced with the documentation range `2001:db8::/32`, MAC addresses with fake values, and checksums were recalculated.

---

*Part of my cybersecurity portfolio. Built after completing my BSc in Cybersecurity at UCLan.*
