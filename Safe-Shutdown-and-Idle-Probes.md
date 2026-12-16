<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Safe Shutdown and Idle Probes

An HTTP relay alone cannot detect background work after a browser disconnects.
Sleepi is fail-safe: if any signal is missing, stale, or failed, the service stays awake.

<!-- ndx-ste-mode: procedure -->
## Choose a First Service

1. Start with a noncritical interactive tool, such as a document converter.
2. Disable automatic shutdown during initial tests.
3. Inventory every route, scheduled job, worker, and client.
4. If an unattended caller cannot tolerate the 503 wake page, keep the service awake.
5. Make sure your `stop` script blocks new work before shutdown begins.

<!-- ndx-ste-mode: description -->
## Idle Probe Structure

### 1. Direct `idle_seconds` Probe

A command (`stdout`) or HTTP GET (`2xx` body) prints JSON.

```json
{"idle_seconds": 1200}
```

- `0` means work is in progress now.
- A value at or above `idle.after_seconds` marks the service eligible for shutdown.
- A failed, timed-out, malformed, or duplicate-key JSON response keeps the service awake.

### 2. Cached Activity File (`sleepi.activity`)

For apps that replace a status file atomically once per second, use `sleepi.activity`.

```json
["/opt/sleepi/bin/python", "-m", "sleepi.activity", "--max-age", "5", "/path/to/activity.json"]
```

Expected file structure:

```json
{"observed_at": 1700000000, "queued": 1, "workers": 0, "transfers": 0, "idle_seconds": 90}
```

`observed_at` must be the oldest source Unix timestamp in whole seconds.
Expired, future, missing, or malformed files fail the probe and keep the service awake.

## Two-Stage Confirmation and Request Veto

Sleepi never stops a service on one idle reading:

1. **Candidate poll:** An idle poll meets `idle.after_seconds` and `wake.min_awake_seconds` has elapsed.
2. **Fresh re-poll:** Sleepi runs a second probe right before stopping.
3. **HTTP veto:** With `idle.veto_inflight_requests: true`, active HTTP transfers or pending WebSocket handshakes defer stop.

<!-- ndx-ste-mode: procedure -->
## Preview Decisions with `sleepi --check`

Run `sleepi --check` during active work and quiet periods without touching listeners or saved state.

```sh
sleepi --check
```

<!-- ndx-ste-mode: description -->
- When the daemon runs for the same user, `sleepi --check` reads the daemon socket (`observation_source: "live"`).
- Otherwise, it runs read-only probes (`observation_source: "offline"`) and marks runtime fields `"unknown"`.
- A healthy busy service exits `0`.
- A configuration or probe error exits `1`.
