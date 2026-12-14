# Configuring Services

Sleepi reads a UTF-8 JSON file containing a nonempty `services` array. By default, user commands read `~/.sleepi/config.json` from any working directory. Pass `--config PATH` to select another file (such as `/etc/sleepi/config.json` or `./sleepi.json`). If the selected file is missing, Sleepi prints the full path and exits before binding listeners or running probes.

## Example `config.json`

```json
{
  "services": [
    {
      "id": "photos",
      "listen": "127.0.0.1:8080",
      "upstream": "http://127.0.0.1:2283",
      "idle": {
        "probe": {"type": "http", "url": "http://127.0.0.1:2283/idle"},
        "after_seconds": 1800,
        "poll_seconds": 60,
        "timeout_seconds": 5,
        "veto_inflight_requests": true
      },
      "wake": {"min_awake_seconds": 1800},
      "start": {"argv": ["/etc/sleepi/svc/photos/start.sh"]},
      "stop": {"argv": ["/etc/sleepi/svc/photos/stop.sh"]},
      "ready": {
        "probe": {"type": "http", "url": "http://127.0.0.1:2283/health"},
        "absent_probe": {"argv": ["/etc/sleepi/svc/photos/absent.sh"]},
        "deadline_seconds": 120
      },
      "on_boot": "restore"
    }
  ]
}
```

## Field Reference

| Field | Accepted Values / Default |
| --- | --- |
| `id` | Unique nonblank string (`[A-Za-z0-9._-]+`). Also used as the saved-state key—do not rename after deployment. |
| `listen` | `host:port` or `[IPv6]:port` (port `1`–`65535`). |
| `upstream` | Absolute `http://` or `https://` URL without a fragment. If it includes a path or query, it acts as a prefix. |
| `idle.probe` | `{"type":"http","url":"..."}` or `{"type":"command","argv":["..."]}`. |
| `idle.after_seconds` | Nonnegative integer. Default: `1800` (30 minutes). |
| `idle.poll_seconds` | Positive integer. Default: `60`. |
| `idle.timeout_seconds` | Positive integer. Default: `5`. |
| `idle.veto_inflight_requests` | Boolean. Default: `true` (active HTTP uploads/responses/pending WebSocket handshakes defer sleep). |
| `wake.min_awake_seconds` | Nonnegative integer. Optional; defaults to `idle.after_seconds`. |
| `start`, `stop` | Object with `argv` array of strings starting with the executable (use absolute paths in system configs). |
| `ready.probe` | HTTP (expects 2xx) or command (expects exit `0`) probe. |
| `ready.absent_probe` | Optional read-only command `{"argv":["..."]}`. Must exit `0` **only** when the service is confirmed down. |
| `ready.deadline_seconds` | Required positive integer covering both `start` and readiness polling. |
| `on_boot` | `awake`, `restore`, or `asleep`. |
| `admission` | Optional Linux-only Resource Cop `startup_lease v1` block (see [Resource Cop Startup Admission](Resource-Cop-Startup-Admission)). |

## Manual Wake & Path Handling

- When asleep, the front door returns HTTP 503 with a wake button (`POST /.sleepi/wake`) and an editable **Keep awake for at least** duration (defaulting to `wake.min_awake_seconds`).
- Concurrent wake clicks join the same startup attempt without restarting it.
- Encoded paths, query parameters, response status codes, and `Location` headers pass through unchanged. Established WebSockets relay text, binary, and control frames in both directions (established WebSockets leave the HTTP in-flight veto clear, so use an `idle.probe` if socket activity should keep the service awake).

## Restart Recovery & `on_boot`

State is persisted per service (keyed by SHA-256 of its UTF-8 `id`) in `--state-dir` (defaulting to `<config>.state`, e.g. `~/.sleepi/config.json.state`).

Sleepi reads the platform boot UUID (`/proc/sys/kernel/random/boot_id` on Linux):
- **Same boot UUID (daemon restart):** Adopts observed readiness or absence and preserves remaining wake-hold deadlines. `on_boot` does **not** run.
- **Changed boot UUID (host reboot):** Applies `on_boot` (`awake`, `asleep`, or `restore` to the prior confirmed stable state). Prior wake holds expire with the old boot.
- **Invalid/unreadable record:** Logs the error, proxies if the upstream is confirmed ready, and disables lifecycle actions for that service until resolved.
