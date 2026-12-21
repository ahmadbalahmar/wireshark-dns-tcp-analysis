# Phase 0 - Lab Setup

## What I did
- Installed **Wireshark 5.0.0 (x64)** on Windows.
- One installer included everything: **Wireshark** (GUI), **TShark** (command line) and **Npcap** (capture driver).
- Created the project folder and a public GitHub repo.

## What I learned

### The installer components
| Component | What it is | My choice |
| --- | --- | --- |
| TShark | Command-line version of Wireshark | Installed |
| Extcap tools (Androiddump, Etwdump, Randpktdump, Sshdump/Ciscodump/Wifidump, UDPdump) | Optional plugins to capture from other places (phones, remote machines, routers) | Only the defaults |
| **Npcap** | The driver that lets Wireshark capture network traffic. Without it, no capture | Installed (essential) |
| USBPcap | Captures USB traffic. Experimental | Not installed |

### Npcap options (all left unticked)
- **Restrict to Administrators only**: would force me to run Wireshark as admin every time.
- **Raw 802.11 / monitor mode**: capture all Wi-Fi frames in the air. Most laptop cards don't support it on Windows.
- **WinPcap API-compatible mode**: only for very old tools. Wireshark doesn't need it.

### Project structure
```
wireshark-dns-tcp-analysis/
├── capture/       -> my .pcapng capture
├── screenshots/   -> annotated screenshots
├── report/        -> final analysis report
├── notes/         -> these learning notes
├── filters.md     -> display filters I used
└── README.md      -> project front page on GitHub
```
- `.gitkeep` = an empty file so GitHub keeps empty folders (Git ignores empty folders).
- `.md` = Markdown. GitHub shows `README.md` as a formatted page. Windows chooses which app opens `.md` files (Open with -> Choose another app -> Always).

## Commands I used
```
:: Check TShark is installed
"C:\Program Files\Wireshark\tshark.exe" -v

:: List capture interfaces TShark can see
"C:\Program Files\Wireshark\tshark.exe" -D

:: Create folders and empty files (CMD, inside the project folder)
mkdir capture screenshots report
type nul > filters.md
type nul > README.md
```
Tip: in File Explorer, click the address bar, type `cmd`, press Enter -> Command Prompt opens in that folder.

## Check it works
- Wireshark start screen shows **Wi-Fi** with a moving activity line = Npcap is working.
