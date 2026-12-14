<!-- ndx-ste-mode: description -->
# Sleepi Manual

**Sleepi** is a Python (3.11+) HTTP sleep relay and lifecycle manager.
It lets occasionally used services sleep between visits.
Visitors use the same URL whether the service is awake or asleep.
When the service is awake, Sleepi forwards HTTP traffic to it.
When the service is asleep, Sleepi serves a 503 wake page.
On that page, a visitor can click **Wake service** and choose a hold duration.

Applications can run as standalone processes or as an owned Docker Compose group.
Sleepi works without Docker, [Resource Cop](https://github.com/ndx-au/resource-cop), or an external reverse relay.

> [!NOTE]
> Debian (CPython 3.13.5, ext4, systemd, same-boot and new-boot restarts) passed qualification.
> Live macOS, FreeBSD, WSL 2, and production workload trials remain open.
> See [Platform Support and Status](Platform-Support-and-Status) for details.

---

## How a Request Flows

```mermaid
flowchart TD
    Visitor["Visitor / Browser"] -->|"HTTP request to listen URL"| Proxy["Sleepi Listener"]
    Proxy -->|"Service Ready"| Upstream["Application Upstream"]
    Proxy -->|"Service Asleep"| WakePage["503 Wake Page (POST /.sleepi/wake)"]
    WakePage -->|"User clicks Wake"| Start["Optional Capacity Check -> start.argv -> ready.probe"]
    Start -->|"Ready"| Upstream
    Idle["Periodic Idle Poll + In-Flight Request Veto"] -->|"Idle >= after_seconds & min_awake elapsed"| Stop["Fresh Re-Poll -> stop.argv -> absent_probe"]
```

---

<!-- ndx-ste-mode: procedure -->
## Quick Start

1. Install Sleepi for the current user.

```sh
./scripts/install-user.sh
```

2. Start the foreground daemon.

```sh
~/.local/bin/sleepi
```

3. Wake the bundled `test` service from a second terminal.

```sh
sleepi status
sleepi wake test
sleepi status
```

<!-- ndx-ste-mode: description -->
Open `http://127.0.0.1:18766/` in a browser to see the wake page before waking.
The page shows `sleepi-test-upstream` after the service wakes.

---

## Manual Contents

The manual contains these pages:

- [Installation and Quick Start](Installation-and-Quick-Start): User installer, wheel install, `~/.sleepi/` layout, and the `test` service.
- [Configuring Services](Configuring-Services): `config.json` fields, probes, `on_boot` rules, URL paths, and restart recovery.
- [Docker Compose Services](Docker-Compose-Services): Owned Compose groups and shared dependencies.
- [Safe Shutdown and Idle Probes](Safe-Shutdown-and-Idle-Probes): Service selection, probes, request veto, and `sleepi --check`.
- [CLI, TUI, and Dashboard](CLI-TUI-and-Dashboard): Operator commands (`status`, `wake`, `cancel`, `--check`, `tui`, `dashboard`).
- [Systemd and Operations](Systemd-and-Operations): System deployment (`/etc/sleepi/config.json`, `sleepi.service`, `sleepi-system`) and rollback.
- [Resource Cop Startup Admission](Resource-Cop-Startup-Admission): Optional `startup_lease v1` coordination on Linux.
- [Platform Support and Status](Platform-Support-and-Status): Qualified Debian environment, boot identity sources, and open gates.
