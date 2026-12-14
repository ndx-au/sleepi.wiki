<!-- ndx-ste-mode: description -->
# Platform Support and Status

Sleepi needs **Python 3.11+**.
Only environments with recorded evidence are marked qualified.

## Platform Matrix

Sleepi runs on these platforms.

- **Debian 13:** Qualified (`/proc/sys/kernel/random/boot_id`). User install, systemd, and `on_boot` passed.
- **macOS:** Not live-qualified (`kern.bootsessionuuid`). Open gate (`P07-S08`).
- **FreeBSD:** Not live-qualified (`kern.boottime`). Open gate (`P07-S09`).
- **Windows (WSL 2):** Not live-qualified (`/proc/sys/kernel/random/boot_id`). Open gate (`P07-S10`).
- **Native Windows:** Unsupported. The installer refuses it before writing files.

## Current Status

`full-auto-exit.md` records 9 clean phases and 3 open gates.

- **Clean (9/12):** Preview mode, HTTP/WebSocket relay, idle policy, restart recovery, TUI/dashboard, user kit, Compose groups, and isolated admission.
- **Open (3/12):** Live macOS/FreeBSD/WSL 2 runs (`P07-S08`–`S10`), live household service tests (`P04-S04`–`S08`), and an approved workload trial (`P10-S02`–`S03`).
