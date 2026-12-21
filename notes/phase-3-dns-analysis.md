# Phase 3 - DNS Analysis

## The big idea
DNS is a **question and an answer**. My laptop asks the router "where does this name live?", and the router answers. I read both packets like letters.

## How to tell a question from an answer
| Clue | Question | Answer |
| --- | --- | --- |
| Info column | `Standard query` | `Standard query response` |
| DNS layer name | Domain Name System (query) | Domain Name System (response) |
| Flags -> Response bit (the real proof) | `0` = Message is a query | `1` = Message is a response |
| Direction | laptop -> router | router -> laptop |
| Ports | random port -> **53** | **53** -> same random port |
| Answer RRs | 0 | 1 or more |
| Wireshark link | `[Response In: N]` | `[Request In: N]` |

## Matching questions and answers
- Match by **Transaction ID**, NOT by position. Like a restaurant ticket number.
- Answers often arrive later and out of order, with other packets in between.
- Slow names get **asked several times** (retries) with the same ID, then one answer comes back.
- Tricks: click the **Transaction ID** column header to sort pairs together, or filter `dns.id == 0x9923`.

## Key packets in my capture
| Packets | What | Transaction ID | Result |
| --- | --- | --- | --- |
| 1157 -> 1158 | MX lookup for `gmail.com` | 0x0003 | 5 mail servers, TTL 408 s, answered in **139 ms** |
| 1143 -> 1289 | MX lookup for `gmail.com.local` | 0x0002 | **NXDOMAIN**, answered after **about 8 s** |
| 163 -> 391 | AAAA lookup for a `.local` device name | 0x548b | **NXDOMAIN** after **about 7 s** |
| 5914 -> 5916 | A lookup for `example.com` (browser) | 0x2232 | 2 IPs (104.20.23.154, 172.66.147.243), TTL 294 s, about 6 ms |

### Gmail answer (1158), MX records
| Mail server | Preference |
| --- | --- |
| gmail-smtp-in.l.google.com | 5 (used first) |
| alt1 ... alt4.gmail-smtp-in.l.google.com | 10, 20, 30, 40 (backups) |

## Important fields
| Field | Meaning |
| --- | --- |
| UDP port 53 | The DNS "door" on the server |
| Transaction ID | Ticket number linking question and answer |
| Flags 0x0100 | Standard query, **Recursion desired** = "please find the full answer for me" |
| Flags 0x8180 | Response, recursion available, **No error** |
| Flags 0x8183 | Response, **No such name** (NXDOMAIN) |
| Reply code (RCODE) | 0 = No error, 3 = NXDOMAIN, 5 = Refused |
| Answer RRs | How many answers are inside |
| Authority RRs | Who is in charge. NXDOMAIN for `.local` pointed to the **root zone** (SOA) |
| TTL | Seconds the answer may be cached |
| [Time: ...] | Response time, calculated by Wireshark |

## My findings (for the report)
1. **The `.local` timeouts**: my network's DNS suffix is `local`, so Windows first asked for `gmail.com.local`. The router took about 8 s to say "No such name", so `nslookup` printed "DNS request timed out" and then asked for `gmail.com`, answered in 0.14 s. Same pattern with other `.local` names (about 7 s). **Correction after checking the whole capture:** it's not only `.local`: **28 of the 29 NXDOMAIN answers took 6-8 s** (including `thisdomainindoesnotexit12345.com`), while successful answers had a **median of 6 ms**. The router is slow to say "this name doesn't exist".
2. **DNS over IPv6**: my laptop asks the router mainly via `fe80::1`, not `192.168.1.1`.
3. **Browsers ask 3 record types at once** (A, AAAA, HTTPS); `curl` asks only A and AAAA.
4. **Router refuses HTTPS-type records** (`Refused`, RCODE 5). Websites still load via A/AAAA.
5. **Typosquatting**: `exmaple.com` is a registered domain that returns IPs.
6. **DNS is not encrypted**: every name is readable in Wireshark, so anyone on the path could see which sites I look up. Fix: DNS over HTTPS (DoH) or DNS over TLS (DoT).

## Why DNS matters in security
- **Spoofing**: fake answers sending users to a malicious IP.
- **Tunnelling**: hiding data inside DNS queries (very long or strange names).
- **Malware (DGA)**: many random lookups produce many NXDOMAIN answers.
- To spot abnormal DNS, I first need to know what **normal** looks like.

## Questions I must answer in `report/dns-notes.md`
- [ ] Why does DNS use UDP instead of TCP? (When does it use TCP?)
- [ ] How does the client know which answer belongs to which question?
- [ ] What do A, AAAA and MX mean?
- [ ] What is TTL and why did I flush the cache?
- [ ] Why did `gmail.com.local` take 8 seconds?
- [ ] Is my DNS encrypted? What would fix it?

## Screenshots to take (collapse Ethernet II first)
- [ ] `03-dns-query.png` (packet 1157)
- [ ] `04-dns-response.png` (packet 1158)
- [ ] `05-dns-nxdomain.png` (packet 1289)

## Filters for this phase
```
dns.qry.type == 15
dns.id == 0x0003
dns.flags.rcode == 3
dns.flags.rcode == 5
dns.time > 1          slow answers (more than 1 second)
frame.number == 1157 || frame.number == 1158
```
