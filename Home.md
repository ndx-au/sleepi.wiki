# Sleepi Manual

**Sleepi** is a lightweight Python (3.11+) HTTP sleep proxy and lifecycle manager that lets occasionally used services sleep between visits. Visitors keep using the same URL: when the service is awake, Sleepi proxies traffic to it; when it is asleep, Sleepi serves a clean 503 wake page where a user can click **Wake service** and choose how long to keep it awake.

Applications can run as standalone processes (for example via user systemd) or as an owned group of Docker Compose services. Sleepi works without Docker, [Resource Cop](https://github.com/ndx-au/resource-cop), or an external reverse proxy.

> [!NOTE]
> **Project maturity:** Debian (CPython 3.13.5, ext4, systemd, same-boot and new-boot restarts) is verified. Live macOS, FreeBSD, and WSL 2 qualification, plus live household/production workload trials, remain open. See [Platform Support and Status](Platform-Support-and-Status).

---

## How a Request Flows

```mermaid
flowchart TD
    Visitor["Visitor / Browser"] -->|"HTTP request to listen URL"| Proxy["Sleepi Front Door"]
    Proxy -->|"Service Ready"| Upstream["Application Upstream"]
    Proxy -->|"Service Asleep"| WakePage["503 Wake Page (POST /.sleepi/wake)"]
    WakePage -->|"User clicks Wake"| Start["Optional Capacity Check -> start.argv -> ready.probe"]
    Start -->|"Ready"| Upstream
    Idle["Periodic Idle Poll + In-Flight Request Veto"] -->|"Idle >= after_seconds & min_awake elapsed"| Stop["Fresh Re-Poll -> stop.argv -> absent_probe"]
```

---

## Quick Start (Bundled `test` Service)

```sh
# 1. Install for the current user (creates ~/.local/bin/sleepi and ~/.sleepi/)
./scripts/install-user.sh

# 2. Start the foreground daemon (applies on_boot policies in ~/.sleepi/config.json)
~/.local/bin/sleepi

# 3. In another terminal, check status and wake the bundled test service
sleepi status
sleepi wake test
sleepi status
```

Open `http://127.0.0.1:18766/` in a browser to see the wake page before waking, and `sleepi-test-upstream` once awake.

---

## Manual Contents

- [Installation and Quick Start](Installation-and-Quick-Start) — User installer, wheel/pip install, `~/.sleepi/` layout, and trying the `test` service.
- [Configuring Services](Configuring-Services) — Complete `config.json` schema, probes, `on_boot` policies, URL path handling, and restart recovery.
- [Docker Compose Services](Docker-Compose-Services) — Managing owned Compose groups safely while leaving shared dependencies running.
- [Safe Shutdown and Idle Probes](Safe-Shutdown-and-Idle-Probes) — Choosing a first service, readiness/absence/idle probes, request veto, and `sleepi --check`.
- [CLI, TUI, and Dashboard](CLI-TUI-and-Dashboard) — Operator commands (`status`, `wake`, `cancel`, `--check`, `tui`, `dashboard`) and SSH access.
- [Systemd and Operations](Systemd-and-Operations) — System-scope deployment (`/etc/sleepi/config.json`, `sleepi.service`, `sleepi-system`), permissions, and rollback.
- [Resource Cop Startup Admission](Resource-Cop-Startup-Admission) — Optional `startup_lease v1` capacity coordination on Linux.
- [Platform Support and Status](Platform-Support-and-Status) — Verified Debian environment, boot identity sources, and open qualification items.
