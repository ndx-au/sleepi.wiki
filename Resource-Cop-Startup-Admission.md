# Resource Cop Startup Admission

On Linux, Sleepi can optionally coordinate cold starts for heavy applications with a compatible **[Resource Cop](https://github.com/ndx-au/resource-cop) `startup_lease` v1** provider. Admission is **off by default**.

## Design Principles

- **Admission only:** Resource Cop decides whether RAM, disk, and I/O headroom allow a start. Sleepi owns the service lifecycle, readiness, and shutdown.
- **Never triggers shutdown:** Resource pressure or a lost lease **never** authorizes stopping a running service.
- **Fail-closed:** When `admission` is configured, a missing, timed-out, or invalid provider blocks new starts until repaired.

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

Requirements:
- **`socket`**: Absolute path to the private Resource Cop Unix socket (typically `$XDG_RUNTIME_DIR/resource-cop/daemon.sock`; expand variables yourself).
- **`memory_bytes` / `expected_bytes`**: Positive peak RAM and extra disk estimates.
- **`destination`**: Existing local directory on the target filesystem (`/proc/self/fdinfo` mount IDs must be readable).
- **`wait_seconds`**: Queue wait limit (default `30`, range `1`–`3600`; provider tickets expire after 120 s).
- **`ready.absent_probe`** and **`ready.deadline_seconds`** (`1`–`55` s to fit inside the 60 s lease with a 5 s margin) must be configured, and `start` scripts must be idempotent.

## Operating with Admission Enabled

- `sleepi wake SERVICE`, the 503 wake page, `tui`, `dashboard`, and `on_boot` starts all share the admission path.
- `sleepi status` shows the retry reason and delay when a wake is queued.
- `sleepi cancel SERVICE` cancels a pending capacity wait without interrupting a service that has already started.
- To return to standalone operation, remove the `admission` block and restart Sleepi.

> [!NOTE]
> Isolated pairing tests (`tests.test_startup_contract`, `tests.test_admission`) passed against a synthetic `resource-copd` daemon. Live production pairing remains pending Resource Cop M4 qualification.
