# Safe Shutdown and Idle Probes

An HTTP proxy alone cannot tell whether a background worker is still processing a job after the browser disconnects. Sleepi is **fail-safe by design**: if any signal is missing, stale, failed, or ambiguous, it keeps the service awake.

## Choosing Your First Service

Start with a **noncritical, interactively used tool** (such as a document converter with a visible queue). Keep automatic sleep disabled while testing:
- Inventory every route, scheduled job, background worker, and client.
- If an unattended caller cannot tolerate the 503 wake page, or a scheduled job must run while asleep, **do not enable automatic sleep**.
- Your `stop` helper must prevent new producers from submitting work while atomically checking for pending work and shutting down.

## Idle Probe Formats

### 1. Direct `idle_seconds` Probe

A command (`stdout`) or HTTP GET (`2xx` body) returning:

```json
{"idle_seconds": 1200}
```

- `0` means work is happening right now.
- `>= idle.after_seconds` means the service is eligible for shutdown.
- A failed, timed-out, malformed, or duplicate-key JSON response **keeps the service awake**.

### 2. Cached Activity File (`sleepi.activity`)

For apps that write a periodic status file (atomically replaced at least once per second), use the built-in freshness-enforcing reader:

```json
["/opt/sleepi/bin/python", "-m", "sleepi.activity", "--max-age", "5", "/path/to/activity.json"]
```

Expected file format:

```json
{"observed_at": 1700000000, "queued": 1, "workers": 0, "transfers": 0, "idle_seconds": 90}
```

`observed_at` must be the oldest source's Unix timestamp in whole seconds. Expired, future, missing, or malformed files fail the probe and keep the service running.

## Two-Stage Confirmation & In-Flight Request Veto

Sleepi never stops a service on a single idle reading:
1. **Candidate poll:** An idle poll meets `idle.after_seconds` and `wake.min_awake_seconds` has elapsed.
2. **Fresh re-poll:** Sleepi runs a second probe right before committing to stop.
3. **HTTP veto:** With `idle.veto_inflight_requests: true` (the default), any active upload, response, or pending WebSocket handshake—including one that occurred during the confirmation window—defers shutdown.

## Previewing Decisions with `sleepi --check`

Test your probes safely during active work and quiet periods without touching listeners or saved state:

```sh
sleepi --check
```

- When the daemon is running for the same user/config, `sleepi --check` reads the daemon's latest poll over a private Unix socket (`observation_source: "live"`).
- Otherwise, it runs read-only probes (`observation_source: "offline"`) and marks runtime-only fields (like remaining wake hold) as `"unknown"`.
- A healthy busy service exits `0`. A configuration or probe error exits `1`.
