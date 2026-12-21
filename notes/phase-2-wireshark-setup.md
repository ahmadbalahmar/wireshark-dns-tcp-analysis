# Phase 2 - Setting Up Wireshark for Analysis

## What I did
- Created a profile called **Analysis** (bottom-right: Profile -> New, or Edit -> Configuration Profiles -> +, then double-click to rename).
- Time format: **View -> Time Display Format -> Seconds Since First Captured Packet** (Ctrl+Alt+4). Optional: precision = Milliseconds.
- Added columns: **Name**, **Transaction ID**, **Stream index**.
- Practised display filters.
- Saved `01-protocol-hierarchy.png` and `02-conversations.png`.

## What I learned

### The 3 panes
| Pane | Shows |
| --- | --- |
| Top: packet list | One row per packet (No., Time, Source, Destination, Protocol, Length, Info) |
| Middle-left: packet details | The selected packet opened layer by layer |
| Bottom/right: packet bytes | Raw data in hex |

### Layers inside one packet (outside -> inside)
1. **Frame**: the whole packet (size, interface)
2. **Ethernet II**: MAC addresses (my Wi-Fi card <-> router). Collapse it in screenshots
3. **IPv4 / IPv6**: IP addresses (who -> who)
4. **UDP / TCP**: ports (which "door")
5. **Application** (DNS, HTTP, TLS...): the actual message

### Columns = labels on the outside of the envelope
- Add one: select a packet -> right-click a field in the details pane -> **Apply as Column**.
- Remove one: right-click a column header -> untick it.
- **Name**: which website the DNS packet is about.
- **Transaction ID**: the ticket number that matches a DNS question with its answer.
- **Stream index**: TCP conversation number. **Empty for DNS**, because DNS uses UDP (no connection).

### Filter bar
- **Green** = valid filter, **red** = mistake. Clear with the X.
- The filter bar is NOT for packet numbers. To jump to a packet: **Ctrl+G** (or Go -> Go to Packet), or filter `frame.number == 1157`.
- Status bar at the bottom: `Packets: 7701 - Displayed: X` = how many match.
- Filters are "magic glasses": ask one question, hide everything else.

### Statistics findings
- **Protocol Hierarchy**: IPv6 49.6% vs IPv4 47.9%. DNS mostly over IPv6 (550 packets vs 25 over IPv4). QUIC 15.8% (HTTP/3 over UDP). Only 8 HTTP packets (my neverssl/curl tests). The rest was encrypted (TLS/QUIC). Background chatter: mDNS, LLMNR, SSDP, NetBIOS, ARP.
- **Conversations**: 72 IPv4 conversations, 128 TCP, 591 UDP in 6.5 minutes. `8.8.8.8` (Google DNS) appeared once.

### Other protocols I saw (background)
| Protocol | What it is |
| --- | --- |
| STUN "Binding Indication" | Calling apps (e.g. Teams/WhatsApp) testing how to get through the router |
| TLSv1.2 "Application Data" | Encrypted data. Can't read inside |
| TCP Keep-Alive / FIN, ACK | "Still here" / "closing the connection" |
| UDP 192.168.1.110 <-> 192.168.1.111 | My laptop talking to another device at home |

## Filters I use
```
dns                                         all DNS
dns.flags.response == 0                     DNS questions only
dns.flags.response == 1                     DNS answers only
dns.flags.rcode == 3                        NXDOMAIN (no such name)
dns.flags.rcode == 5                        Refused
dns.qry.type == 15                          MX lookups
dns.qry.name contains "example"             lookups for a name
dns.id == 0x0003                            one question + its answer
frame.number == 1157                        one packet
frame.number == 1157 || frame.number == 1158   two packets ( || = or )
ip.addr == 192.168.1.110                    one IPv4 address
tcp                                         all TCP
tcp.flags.syn == 1 && tcp.flags.ack == 0    start of every TCP connection
tcp.stream eq 7                             one TCP conversation
tcp.port == 80                              unencrypted HTTP traffic
http.request                                HTTP requests
tls.handshake.type == 1                     TLS Client Hello (shows SNI hostname)
!(arp || mdns || ssdp || llmnr)             hide local "chatter" ( ! = not )
frame.comment                               packets I annotated
```

## Useful shortcuts
| Shortcut | Action |
| --- | --- |
| Ctrl+G | Go to packet number |
| Ctrl+/ | Jump to the filter bar |
| Ctrl+Right / Ctrl+Left | Expand all / collapse all details |
| Ctrl+Alt+4 | Time = seconds since first packet |
| Win+Shift+S | Windows screenshot |
| Click a column header | Sort by that column (e.g. Transaction ID groups pairs) |
