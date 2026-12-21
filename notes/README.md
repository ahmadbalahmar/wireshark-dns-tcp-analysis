# My Wireshark Project Notes

Personal learning notes for the DNS & TCP Traffic Analysis project.
One file per phase, each with what I learned and the commands I used.

| File | Phase | Status |
| --- | --- | --- |
| [phase-0-setup.md](phase-0-setup.md) | Lab setup: Wireshark, Npcap, folders, GitHub | Done |
| [phase-1-capture.md](phase-1-capture.md) | Capturing my own traffic | Done |
| [phase-2-wireshark-setup.md](phase-2-wireshark-setup.md) | Profile, columns, filters, statistics | Done |
| [phase-3-dns-analysis.md](phase-3-dns-analysis.md) | Reading DNS packets field by field | Done (6 answers still to write) |
| [phase-4-tcp-analysis.md](phase-4-tcp-analysis.md) | TCP handshake, data, teardown | Done (answers still to write) |
| [phase-5-evidence.md](phase-5-evidence.md) | Comments, screenshots, safe capture | Done |
| [../report/analysis.md](../report/analysis.md) (+ PDF) | Phase 6: the full analysis report | Done |
| Phase 7 | GitHub README, upload, CV and LinkedIn | Done |

## My lab at a glance
- Laptop (Wi-Fi): `192.168.1.110` (IPv4), `fe80::110` (IPv6 link-local)
- Router / DNS server: `192.168.1.1` (IPv4), `fe80::1` (IPv6), name `hgw.local`
- Capture file: `capture/lab-capture.pcapng`: 7,701 packets, about 389 seconds (6.5 min)
- GitHub repo: https://github.com/ahmadbalahmar/wireshark-dns-tcp-analysis

> Privacy rule: never publish my public IPv6 (`2a00:...`), my MAC addresses, or anything showing my name.
