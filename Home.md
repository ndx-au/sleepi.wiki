<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Sleepi Manual

**Sleepi** is a Python (3.11+) HTTP sleep relay and lifecycle manager.
It lets occasionally used services sleep between visits while keeping the same URL available.
When the service is awake, Sleepi forwards HTTP traffic to it.
When the service is asleep, Sleepi serves a 503 wake page with a **Wake service** button.

Sleepi works standalone without Docker, [Resource Cop](https://github.com/ndx-au/resource-cop/wiki), or an external reverse relay.

## Released Version and Tested Platforms

The latest coordinated prerelease is **`v0.1.0-alpha.3`** (published `2026-12-15`).

| Target | Build Artifact | Status | Notes |
| --- | --- | --- | --- |
| **Debian 13 (glibc)** | `sleepi-0.1.0-py3-none-any.whl` | Qualified | CPython 3.13.5, ext4, systemd, same-boot and new-boot `on_boot` passed. |
| **WSL 2 (Linux)** | `sleepi-0.1.0-py3-none-any.whl` | Alpha prerelease | Supported via NDU user units. Live qualification open (`#48`). |
| **macOS 15** | `sleepi-0.1.0-py3-none-any.whl` | Alpha prerelease | LaunchAgent supported. Live qualification open (`#46`). |
| **FreeBSD** | Python wheel | Not live-qualified | Boot identity implemented (`#47`). |
| **Native Windows** | — | Unsupported | Refused by installer before writing files. |

## Manual Contents

- [Installation](Installation): Standalone installer and NDU suite (`ndx-dev-utils`), deferred setup, `--no-services`, and `-rm`.
- [Quick Start](Quick-Start): Missing-configuration error, safe minimal example, and bundled `test` service.
- [Configuration](Configuration): `config.json` fields, `on_boot` rules, transfer veto, and restart recovery.
- [CLI](CLI): `sleepi`, `status`, `--check`, `wake`, `cancel`, exit codes, and cancellation limits.
- [TUI and Dashboard](TUI-and-Dashboard): `sleepi tui`, `sleepi dashboard`, and SSH port forwarding.
- [Integration](Integration): [Resource Cop](https://github.com/ndx-au/resource-cop/wiki) `startup_lease` v1, Ops Man limits, and proposed `mesh` work.
- [Troubleshooting](Troubleshooting): Missing configuration, failed probes, rollback, and open issues (`#22`–`#26`, `#46`–`#49`, `#59`, `#60`, `#66`).
- [Agent Guide](Agent-Guide): Safe onboarding checklist and `sleepi --check` / `sleepi status` JSON contracts.
- [Docker Compose Services](Docker-Compose-Services): Owned Compose groups and shared dependencies.
- [Safe Shutdown and Idle Probes](Safe-Shutdown-and-Idle-Probes): Probe structure, request veto, and `sleepi --check`.
- [Systemd and Operations](Systemd-and-Operations): System deployment (`/etc/sleepi/config.json`) and rollback.
- [Resource Cop Startup Admission](Resource-Cop-Startup-Admission): Optional `startup_lease` v1 details.
