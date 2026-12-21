# Phase 1 - Capturing My Own Traffic

## What I did
1. Closed noisy apps.
2. Flushed the DNS cache (needs **Administrator** Command Prompt).
3. Started capturing on **Wi-Fi** in Wireshark.
4. Ran planned actions: `nslookup` lookups, visited `http://neverssl.com` and `https://example.com`, ran `curl -v http://example.com`.
5. Stopped and saved as `capture/lab-capture.pcapng` (pcapng keeps packet comments).

Result: **7,701 packets in about 389 seconds**.

## What I learned

### Why flush the DNS cache?
- The DNS cache is my computer's **phone book** of recently looked-up names.
- If a name is cached, the computer doesn't ask the network, so **no DNS packets appear** in the capture.
- Flushing forces fresh DNS queries that Wireshark can record.
- `nslookup` **ignores the cache** and always asks the DNS server. The cache matters for the **browser and curl**.
- Within minutes after flushing, background apps (Windows, Spotify, antivirus) filled the cache again. A normal PC is always "talking".

### "The requested operation requires elevation"
- Means Command Prompt was **not** running as Administrator.
- Fix: Windows key -> type `cmd` -> **Run as administrator** (or Ctrl+Shift+Enter, or Win+X -> Terminal (Admin)).
- A taskbar customisation app (NotchPixel) hid the "Run as administrator" option. Disabling it fixed it.

### My network (from `ipconfig`)
| Item | Value | Meaning |
| --- | --- | --- |
| Adapter | Wireless LAN adapter WiFi | I'm on Wi-Fi |
| IPv4 | 192.168.1.110 | My laptop on the home network (private, safe to show) |
| Gateway | 192.168.1.1 | My router |
| DNS suffix | `local` | Windows may add `.local` to names (explains the timeouts in Phase 3) |
| IPv6 `2a00:...` | public | Can identify my home connection. Never publish |
| IPv6 `fe80::...` | link-local | Only valid on my local network |

### Reading `nslookup` output
- `Server: hgw.local / Address: fe80::1` = who answered: my router ("home gateway"), over IPv6.
- `DNS request timed out` = no reply within 2 seconds, so it retried.
- `Non-authoritative answer` = came from a cache, not from the domain owner's own DNS server.
- **MX preference**: lower number = used first (Gmail: 5 is main, 10-40 are backups).
- My typo `exmaple.com` **exists** and resolves = an example of **typosquatting**.

### DNS record type numbers
| Number | Type | Meaning |
| --- | --- | --- |
| 1 | A | Name -> IPv4 address |
| 28 | AAAA | Name -> IPv6 address |
| 5 | CNAME | Name -> another name (alias) |
| 12 | PTR | IP -> name (reverse lookup, IP written backwards + `in-addr.arpa`) |
| 15 | MX | Domain -> mail servers |
| 65 | HTTPS | Newer record browsers ask for (connection hints) |

- **TTL** = seconds an answer may stay in the cache.

### Ethics and privacy
- Capture only **my own device on my own network**. Never shared/work/university Wi-Fi without permission.
- Captures can contain my MAC addresses, public IPv6 and device names. Trim or blur before publishing.

## Commands I used
```
:: Network info
ipconfig
ipconfig /all

:: DNS cache (Administrator)
ipconfig /flushdns
ipconfig /displaydns

:: DNS lookups
nslookup example.com
nslookup -type=MX gmail.com
nslookup -type=AAAA example.com
nslookup thisdomaindoesnotexist12345.com
nslookup example.com 8.8.8.8          :: ask a specific DNS server (Google)

:: Simple HTTP request with details
curl -v http://example.com
```
Optional, capture from the command line with TShark:
```
"C:\Program Files\Wireshark\tshark.exe" -D
"C:\Program Files\Wireshark\tshark.exe" -i Wi-Fi -a duration:120 -w capture\test.pcapng
```
