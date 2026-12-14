# Platform Support and Status

Sleepi requires **Python 3.11+**. Only environments with recorded verification evidence are listed as qualified.

## Platform Matrix

| Platform | Status | Boot Identity Source | Notes |
| --- | --- | --- | --- |
| **Debian Linux** (Debian 13, CPython 3.13.5, ext4) | **Verified** | `/proc/sys/kernel/random/boot_id` | User install, sockets, advisory state lock, same-boot restart, systemd unit, and KVM guest new-boot `on_boot` (`awake`/`asleep`/`restore`) verified |
| **macOS** | Code implemented; not live-qualified | `kern.bootsessionuuid` | Open gate (`P07-S08`) |
| **FreeBSD** | Code implemented; not live-qualified | Derived from `kern.boottime` | Open gate (`P07-S09`) |
| **Windows (WSL 2)** | Code implemented; not live-qualified | `/proc/sys/kernel/random/boot_id` | Open gate (`P07-S10`); run inside WSL |
| **Native Windows** | **Unsupported** | — | Refused by installer before writing files |

## Current Project Status

From `full-auto-exit.md`:
- **Clean phases (9/12):** Preview/check mode, HTTP/WebSocket proxy, idle policy, restart recovery, TUI/dashboard/status, setup/user-kit, Compose group plan/actions, and isolated Resource Cop startup admission.
- **Open gates (3/12):**
  1. **Live non-Debian host runs** (`P07-S08`–`S10` on macOS, FreeBSD, WSL 2).
  2. **Live household/media service qualification** (`P04-S04`–`S08` for supervised long-idle and reboot policies).
  3. **Approved live workload comparison trial** (`P10-S02`–`S03`, measuring memory savings, wake latency, and zero interrupted jobs on an operator-approved target).
