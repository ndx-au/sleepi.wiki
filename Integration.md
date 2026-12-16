<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Integration

## Resource Cop Startup Admission (`startup_lease` v1)

On Linux, Sleepi can coordinate cold starts with [Resource Cop](https://github.com/ndx-au/resource-cop/wiki) (`startup_lease` v1).
Admission is off by default.
Resource Cop decides whether RAM, disk, and I/O headroom allow a start, while Sleepi owns lifecycle and shutdown.
Resource pressure never authorizes stopping a running service.
See [Resource Cop Startup Admission](Resource-Cop-Startup-Admission) for configuration and fail-closed rules.

## Ops Man Integration

[Ops Man](https://github.com/ndx-au/ops-man/wiki) reads `sleepi status` passively.
Opt-in wake (`ops-man wake --id <ID> --controls --confirm`) is supported on Linux.
Capacity-wait cancellation from Ops Man is refused until Sleepi exposes structured `can_cancel` permission.

---

## Roadmap and Proposed Features (Not in `v0.1.0-alpha.3`)

- **`mesh` / `meshd` v1:** Planned NDU suite telemetry sharing is proposed in `ndx-au/ndu` and not released in `v0.1.0-alpha.3`.
- **Standalone Rust updater:** Planned NDU updater will separate from Sleepi Python dependencies in `ndx-au/ndu` P01.
- **Live field trials:** Household service (`#22`–`#26`), Unix hosts (`#46`–`#49`), and developer workload (`#59`, `#60`) trials remain open.
