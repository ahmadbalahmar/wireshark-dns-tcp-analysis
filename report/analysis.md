# DNS and TCP Traffic Analysis with Wireshark

**Author:** Ahmad · **Capture date:** 4 December 2026 · **Report date:** 20 December 2026
**Tools:** Wireshark 5.0.0 (Npcap 1.89), TShark · **Platform:** Windows 11, Wi-Fi

---

## 1. Summary

I captured about 6.5 minutes of my own network traffic (7,701 packets) while running a planned set of DNS lookups and web requests, then analysed the DNS and TCP exchanges packet by packet. DNS lookups for names that exist were answered quickly (median 6 ms), but almost every lookup for a name that does **not** exist took 6 to 8 seconds to return NXDOMAIN, which explains the "DNS request timed out" messages I saw in `nslookup`. A complete HTTP conversation with example.com showed a textbook TCP lifecycle (3-way handshake, data, graceful FIN close) with a round-trip time of about 50 ms. I also found an IPv4 connection attempt that was never answered and was retried with exponential backoff (1, 2, 4, 8 s). All DNS and HTTP traffic was readable in plaintext; HTTPS hid the content but still exposed the website name through SNI.

---

## 2. Lab setup and scope

| Item | Value |
| --- | --- |
| Device | My own Windows 11 laptop on my home Wi-Fi |
| Laptop address | `192.168.1.110` (IPv4), link-local IPv6 (shown as `fe80::110` in the published file) |
| Router / DNS server | `192.168.1.1` / `fe80::1` (`hgw.local`), DNS search suffix `local` |
| Capture | Wireshark on the Wi-Fi interface, 7,701 packets, about 389 seconds |

**Preparation.** I closed most applications and flushed the DNS cache (`ipconfig /flushdns`, as Administrator) so that the operating system had to send fresh DNS queries that would appear in the capture.

**Actions performed during the capture:**

1. `nslookup -type=MX gmail.com` (mail-server lookup)
2. `nslookup exmaple.com` (an accidental typo, which turned out to be useful)
3. `nslookup thisdomainindoesnotexit12345.com` (a name that does not exist)
4. Visited `http://neverssl.com` (an unencrypted site) in the browser
5. Visited `example.com` in the browser
6. `curl -v http://example.com` (one short, clean TCP conversation)

**Ethics and privacy.** Only my own device on my own network was captured. The published capture (`capture/lab-capture-evidence-anonymised.pcapng`) contains only 24 evidence packets. My public IPv6 address was replaced with the documentation range `2001:db8::/32` and my MAC addresses with fake values; checksums were recalculated. Frame numbers in this report refer to the **original** capture; the mapping to the published file is in `notes/phase-5-evidence.md`.

---

## 3. Capture overview

![Protocol hierarchy](../screenshots/01-protocol-hierarchy.png)

- Traffic was split almost evenly between **IPv6 (49.6%)** and **IPv4 (47.9%)**.
- Of the 575 DNS packets on port 53, **550 travelled over IPv6** to the router at `fe80::1`. My laptop prefers IPv6 for DNS.
- **QUIC (15.8% of packets)** carried HTTP/3 over UDP. Most web traffic was encrypted (TLS or QUIC); only my deliberate HTTP tests were plaintext.
- Background "chatter" from other home devices and Windows services was constant: mDNS, LLMNR, SSDP, NetBIOS and ARP.

![Conversations](../screenshots/02-conversations.png)

In 6.5 minutes the laptop took part in **72 IPv4 conversations, 128 TCP and 591 UDP conversations**, most of them caused by background applications rather than my test actions. One app queried Google's public resolver `8.8.8.8` directly instead of the router. This volume is why display filters are essential.

---

## 4. DNS analysis

### 4.1 A successful lookup: MX records for gmail.com

![DNS query](../screenshots/03-dns-query.png)

**Query, frame 1157.** My laptop sent a UDP packet from a random port (50973) to **port 53** on the router. The **Transaction ID was 0x0003**. The flags were `0x0100`: the *Response* bit was 0 (this is a question) and *Recursion desired* was set, meaning "please find the full answer for me". The question was `gmail.com: type MX, class IN`.

![DNS response](../screenshots/04-dns-response.png)

**Response, frame 1158.** The router answered from port 53 back to port 50973 with **the same Transaction ID, 0x0003**. That shared ID is how the client matches an answer to its question, even when many queries are in flight and answers arrive out of order. The flags were `0x8180` (*Response*, *Recursion available*, *No error*). The answer section contained **five MX records**, with `gmail-smtp-in.l.google.com` at preference 5 (used first) and `alt1` to `alt4` at preferences 10 to 40 as backups. The **TTL was 408 seconds**, so the answer may be cached for about 7 minutes. It arrived **139 ms** after the query. The answer was *non-authoritative*: it came from a resolver's cache, not from Google's own name servers.

**A simple A lookup, frames 5914 and 5916.** The browser's lookup for `example.com` (ID `0x2232`) returned **two IPv4 addresses** (`104.20.23.154` and `172.66.147.243`) with a TTL of 294 s in about **6 ms**. Two addresses give the client a fallback if one server fails. The browser asked for **A, AAAA and HTTPS** records at the same time; `curl` asked only for A and AAAA.

### 4.2 Failed lookups are slow (NXDOMAIN)

![NXDOMAIN](../screenshots/05-dns-nxdomain.png)

Because the network's DNS search suffix is `local`, Windows first tried `gmail.com.local` (frame 1143, ID `0x0002`). The router took **8.04 seconds** to reply **"No such name" (reply code 3, NXDOMAIN)** (frame 1289), pointing to the root zone's SOA record. Meanwhile `nslookup` gave up after 2 seconds, printed *"DNS request timed out"*, and successfully queried `gmail.com` instead.

This was not limited to `.local` names. Across the capture there were **29 NXDOMAIN answers**; **28 of them took 6 to 8 seconds**, including my test name `thisdomainindoesnotexit12345.com` (about 7.9 s). Only one came back quickly (about 10 ms). By contrast, the **285 successful answers had a median response time of 6 ms**. **Conclusion:** the home router answers existing names quickly but is very slow to report that a name does not exist, which causes noticeable delays and retries.

### 4.3 Other DNS observations

- **Refused HTTPS records.** 33 queries were answered with **REFUSED (reply code 5)**, and 32 of them were for the newer **HTTPS record type (type 65)** that browsers request. The router does not support this record type; pages still loaded through normal A/AAAA records.
- **Typosquatting.** My typo `exmaple.com` is a registered domain that resolved to real IP addresses. Attackers register misspellings like this to catch users' mistakes.
- **WPAD lookups.** Windows repeatedly asked for `wpad.local` (8 NXDOMAIN answers), searching for an automatic web-proxy configuration. WPAD is a known attack vector: if an attacker on the local network answers this query, they can redirect a victim's web traffic through their own proxy.

### 4.4 Why DNS uses UDP, and why it matters for security

DNS normally uses **UDP** because one small question and one small answer fit in a single packet each, so setting up a TCP connection first would only add delay. DNS switches to TCP when an answer is too large for one UDP packet or for zone transfers. Every DNS name in my capture was **readable in plaintext**, so anyone on the network path could see which sites I look up. **DNS over HTTPS (DoH)** or **DNS over TLS (DoT)** would encrypt these lookups. Analysts watch DNS closely because it is abused for **spoofing** (fake answers), **tunnelling** (data hidden in queries) and **malware command-and-control**, which often shows up as large numbers of NXDOMAIN answers for random names.

---

## 5. TCP analysis

### 5.1 The three-way handshake

The `curl http://example.com` command produced one complete TCP conversation: **stream 125, frames 7335 to 7347**, between my laptop (port 51544) and example.com's server (port 80) over IPv6.

![TCP handshake](../screenshots/06-tcp-handshake.png)

| # | Frame | Direction | Flags | Seq (rel.) | Ack (rel.) | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 7335 | Client → Server | SYN | 0 | – | Options: MSS 1440, Window Scale 256, SACK permitted |
| 2 | 7336 | Server → Client | SYN, ACK | 0 | 1 | Server acknowledges the client's SYN; iRTT ≈ 50 ms |
| 3 | 7337 | Client → Server | ACK | 1 | 1 | Connection established |

The client's real (raw) initial sequence number was **2,781,726,541** and the server's was **334,874,295**. Initial sequence numbers are chosen at random so that an attacker cannot predict them and inject packets into the connection (**TCP session hijacking**). TCP needs this handshake, while DNS over UDP does not, because TCP guarantees reliable, ordered delivery: both sides must agree to talk and agree on starting sequence numbers and parameters before any data is sent.

### 5.2 Data transfer

![Follow TCP stream](../screenshots/07-follow-tcp-stream.png)

- **Frame 7338:** the client sent `GET / HTTP/1.1` with `Host: example.com` (**75 bytes**, flags PSH and ACK).
- **Frame 7340:** the server acknowledged with **Ack = 76** (1 + 75 bytes), meaning "received bytes 1 to 75, next I expect 76".
- **Frames 7341 and 7342:** the server sent **`HTTP/1.1 200 OK`** and the HTML page (928 + 5 = **933 bytes**). Wireshark reassembled the two segments into one HTTP response.
- **Frame 7343:** the client acknowledged with **Ack = 934**.

This shows the core TCP rule: **Ack = the other side's sequence number + bytes received**. If any bytes were lost, the numbers would not line up and the missing data would be retransmitted. SYN and FIN each count as one "phantom" byte so that they can be acknowledged too. *Follow TCP Stream* displayed the entire request and response as readable text, because **HTTP on port 80 is not encrypted**.

### 5.3 Teardown

![TCP teardown](../screenshots/08-tcp-teardown.png)

The client closed first with **FIN, ACK** (frame 7344, Seq 76, Ack 934). The server replied with its own **FIN, ACK** (frame 7346, Ack 77), and the client sent the final **ACK** (frame 7347, Ack 935). This is a **graceful close**: both sides confirm they are finished and no data is lost. An **RST** would instead abort the connection immediately; it is sent for refused connections or errors, and many RSTs from many ports can indicate a port scan. The whole conversation, from SYN to final ACK, took about **0.23 seconds**.

![Flow graph](../screenshots/09-flow-graph.png)

### 5.4 HTTP versus HTTPS

![TLS Client Hello with SNI](../screenshots/11-tls-client-hello-sni.png)

HTTPS connections began with the same TCP handshake, followed by a **TLS handshake**; after that the data appeared only as encrypted *Application Data*. However, the **TLS Client Hello** still carries the website name in plaintext in the **Server Name Indication (SNI)** extension; in this example `sereneyoungwonderoussunrise.neverssl.com`.

| What an observer on the network can see | HTTP | HTTPS |
| --- | --- | --- |
| Page content, URLs, headers | Yes | No |
| Website name | Yes | Yes (via SNI) |
| IP addresses, ports, timing, sizes | Yes | Yes |

### 5.5 Anomaly: unanswered SYNs and exponential backoff

![SYN retransmissions](../screenshots/10-syn-retransmissions.png)

When I visited neverssl.com, the browser tried to connect over **IPv4** to `34.223.124.45:80` (stream 59). The server never replied. The laptop resent the SYN at increasing intervals:

| Frame | Time (s) | Wait since previous try |
| --- | --- | --- |
| 3494 | 244.0 | first attempt |
| 3640 | 245.0 | 1 s |
| 3965 | 247.0 | 2 s |
| 4169 | 251.1 | 4 s |
| 4353 | 259.1 | 8 s |

The doubling wait is TCP's **exponential backoff**. Wireshark rated this conversation *"Incomplete, SYN_SENT"*. The browser had also tried **IPv6** in parallel, and the page was eventually fetched over IPv6. Across the full capture Wireshark flagged 122 retransmitted packets; the SYN retries are the clearest example.

---

## 6. Security observations

- **Plaintext DNS.** Every website name looked up was visible on the network. Recommendation: enable DNS over HTTPS (DoH) or DNS over TLS (DoT).
- **Plaintext HTTP.** The full request and response were readable with *Follow TCP Stream*. Any login or form on an HTTP site would be exposed.
- **SNI leakage.** HTTPS hides content but still reveals the website name. Encrypted Client Hello (ECH), which I saw being offered in the Client Hello, is designed to close this gap.
- **WPAD queries.** Windows broadcasts requests for `wpad.local`; an attacker on the same network could answer and redirect web traffic. Disabling automatic proxy detection reduces this risk where it is not needed.
- **Typosquatting.** `exmaple.com` resolves, demonstrating how a single typo can send users to a domain owned by someone else.
- **What abnormal traffic would look like.** A **SYN flood** would show thousands of SYNs with almost no final ACKs. A **port scan** would show one source sending SYNs to many different ports, answered by SYN-ACKs (open) or RSTs (closed). Large numbers of NXDOMAIN answers for random-looking names could indicate malware using a domain-generation algorithm (DGA). Knowing what normal looks like, as documented above, is what makes these patterns stand out.

---

## 7. Filters used

All display filters are listed with explanations in [`filters.md`](../filters.md). The most important ones were:

```
dns.qry.type == 15                          MX lookups
dns.id == 0x0003                            one query and its response
dns.flags.rcode == 3                        NXDOMAIN
dns.time > 1                                slow DNS answers
tcp.stream eq 125                           the curl conversation
tcp.flags.syn == 1 && tcp.flags.ack == 0    every connection attempt
tcp.analysis.retransmission                 retransmitted packets
tls.handshake.type == 1                     TLS Client Hello (SNI)
frame.comment                               annotated packets
```

---

## 8. Lessons learned

- **Filters are the core skill.** A normal laptop produced 7,701 packets in 6.5 minutes; asking one precise question at a time is the only way to find anything.
- **Match by Transaction ID, not by position.** DNS answers often arrive out of order, with retries and unrelated packets in between.
- **Packets explain symptoms.** The vague "DNS request timed out" message became a measurable, explainable finding: the router takes about 8 s to report NXDOMAIN.
- **TCP's numbers tell the whole story.** Following Seq and Ack through a conversation shows exactly which bytes were delivered.
- **Encryption is not invisibility.** HTTPS protects content, but names (via DNS and SNI), addresses and timing remain visible.
- **Privacy matters in the analyst's own work.** A raw capture contains MAC addresses, public IP addresses and device names; evidence must be trimmed and anonymised before it is shared.

**Next steps:** capture DHCP, ARP and ICMP for a network-fundamentals follow-up; simulate a port scan between two virtual machines and compare it with the normal handshakes above; and test DNS over HTTPS to confirm the lookups disappear from plaintext.
