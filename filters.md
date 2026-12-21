# Wireshark Display Filters Used

Filters used in this project, grouped by topic. Type one into Wireshark's display filter bar and press Enter.

## DNS
| Filter | What it shows |
| --- | --- |
| `dns` | All DNS packets |
| `udp.port == 53` | Unicast DNS only (excludes mDNS/LLMNR) |
| `dns.flags.response == 0` | DNS queries only |
| `dns.flags.response == 1` | DNS responses only |
| `dns.qry.type == 15` | MX (mail server) lookups |
| `dns.qry.name contains "example"` | Lookups for a given name |
| `dns.id == 0x0003` | One query and its matching response (Transaction ID) |
| `dns.flags.rcode == 3` | NXDOMAIN: the name does not exist |
| `dns.flags.rcode == 5` | REFUSED responses |
| `dns.time > 1` | Responses that took more than 1 second |

## TCP
| Filter | What it shows |
| --- | --- |
| `tcp` | All TCP packets |
| `tcp.stream eq 125` | One whole TCP conversation (the `curl` request) |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | The first packet of every connection attempt (SYN) |
| `tcp.flags.fin == 1 \|\| tcp.flags.reset == 1` | Connection endings (FIN / RST) |
| `tcp.analysis.retransmission` | Retransmitted packets |
| `tcp.analysis.flags` | Any TCP problem Wireshark detects |
| `tcp.port == 80` | Unencrypted HTTP traffic |

## HTTP and TLS
| Filter | What it shows |
| --- | --- |
| `http.request` | HTTP requests |
| `tls.handshake.type == 1` | TLS Client Hello (shows the SNI website name) |
| `tls.handshake.extensions_server_name` | Packets carrying an SNI name |

## General
| Filter | What it shows |
| --- | --- |
| `frame.number == 1157` | One packet by number |
| `frame.number == 1157 \|\| frame.number == 1158` | Two packets (`\|\|` = or) |
| `ip.addr == 192.168.1.110` | Traffic to or from one IPv4 address |
| `!(arp \|\| mdns \|\| ssdp \|\| llmnr)` | Hide local network "chatter" (`!` = not) |
| `frame.comment` | Packets I annotated with comments |
