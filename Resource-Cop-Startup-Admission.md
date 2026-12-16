<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Resource Cop Startup Admission

On Linux, Sleepi can coordinate cold starts with a [Resource Cop](https://github.com/ndx-au/resource-cop) `startup_lease` v1 provider.
Admission is off by default.

## Design Principles

- **Admission only:** Resource Cop decides whether RAM, disk, and I/O headroom allow a start.
- **Consumer ownership:** Sleepi owns lifecycle, readiness, and shutdown.
- **No provider shutdown:** Resource pressure or a lost lease never authorizes stopping a running service.
- **Fail-closed:** When `admission` is present, a missing or invalid provider blocks new starts.

## Configuration Example

Add an `admission` block to the service in `config.json`:

```json
{
  "admission": {
    "socket": "/run/user/1000/resource-cop/daemon.sock",
    "memory_bytes": 1073741824,
    "destination": "/var/lib/my-app/cache",
    "expected_bytes": 1048576,
    "wait_seconds": 20
  }
}
```

Field requirements:

- **`socket`:** Absolute path to the private Resource Cop Unix socket (usually `$XDG_RUNTIME_DIR/resource-cop/daemon.sock`).
- **`memory_bytes` and `expected_bytes`:** Positive peak RAM and extra disk estimates.
- **`destination`:** Existing local directory on the target filesystem (`/proc/self/fdinfo` mount IDs must be readable).
- **`wait_seconds`:** Queue wait limit (default `30`, range `1`–`3600`).
- **Readiness bounds:** Configure `ready.absent_probe`, idempotent `start` scripts, and `ready.deadline_seconds` (`1`–`55` s).

## Operating with Admission Enabled

- `sleepi wake SERVICE`, the 503 wake page, `tui`, `dashboard`, and `on_boot` starts share the admission path.
- `sleepi status` shows the retry reason and delay when a wake waits.
- `sleepi cancel SERVICE` cancels a pending wait without interrupting a started service.
- Remove the `admission` block and restart Sleepi to return to standalone operation.

> [!NOTE]
> Isolated pairing tests (`tests.test_startup_contract`, `tests.test_admission`) passed against a synthetic `resource-copd` daemon.
> Live production pairing awaits Resource Cop M4 qualification.
