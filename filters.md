# Wireshark Display Filters Used

| Filter | What it shows |
| --- | --- |
| `dns` | All DNS packets |
| `dns.flags.response == 0` | DNS queries only |
| `dns.flags.rcode == 3` | NXDOMAIN (name does not exist) |
| `dns.qry.type == 15` | MX record lookups |
| `tcp.flags.syn == 1 && tcp.flags.ack == 0` | Start of every TCP connection (SYN) |
| `tcp.flags.fin == 1 \|\| tcp.flags.reset == 1` | Connection endings (FIN / RST) |
| `tcp.stream eq 0` | One whole TCP conversation |
| `tcp.analysis.flags` | TCP problems: retransmissions, dup ACKs, zero window |
| `http.request` | HTTP requests |
| `tls.handshake.type == 1` | TLS Client Hello (shows the SNI hostname) |
| `frame.comment` | Packets I annotated with comments |

<!-- Add any extra filters you use during the analysis below, with one line explaining each. -->
