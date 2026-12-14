<!-- ndx-ste-mode: description -->
# Configuring Services

Sleepi reads a UTF-8 JSON file with a nonempty `services` array.
User commands read `~/.sleepi/config.json` by default from any directory.
Pass `--config PATH` to select another file, such as `/etc/sleepi/config.json` or `./sleepi.json`.
If the file is missing, Sleepi prints the path and exits before binding listeners.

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

| Field | Accepted Values and Default |
| --- | --- |
| `id` | Unique nonblank string (`[A-Za-z0-9._-]+`). Do not rename it after deployment. |
| `listen` | `host:port` or `[IPv6]:port` (port `1`–`65535`). |
| `upstream` | Absolute `http://` or `https://` URL without a fragment. Any path or query acts as a prefix. |
| `idle.probe` | `{"type":"http","url":"..."}` or `{"type":"command","argv":["..."]}`. |
| `idle.after_seconds` | Nonnegative integer. Default: `1800` (30 minutes). |
| `idle.poll_seconds` | Positive integer. Default: `60`. |
| `idle.timeout_seconds` | Positive integer. Default: `5`. |
| `idle.veto_inflight_requests` | Boolean. Default: `true`. |
| `wake.min_awake_seconds` | Nonnegative integer. Optional. Defaults to `idle.after_seconds`. |
| `start`, `stop` | Object with `argv` array starting with the executable. Use absolute paths in system files. |
| `ready.probe` | HTTP (expects 2xx) or command (expects exit `0`) probe. |
| `ready.absent_probe` | Optional read-only command `{"argv":["..."]}`. Exits `0` only when the service is down. |
| `ready.deadline_seconds` | Required positive integer covering `start` and readiness polling. |
| `on_boot` | `awake`, `restore`, or `asleep`. |
| `admission` | Optional Linux-only Resource Cop `startup_lease v1` block. |

## Manual Wake and Path Handling

- When asleep, the listener returns HTTP 503 with a wake button (`POST /.sleepi/wake`).
- Visitors can edit the **Keep awake for at least** duration (default `wake.min_awake_seconds`).
- Concurrent wake clicks join the same startup attempt without restarting it.
- Encoded paths, query strings, status codes, and `Location` headers pass through unchanged.
- Established WebSockets relay text, binary, and control frames in both directions.
- Established WebSockets clear the HTTP in-flight veto, so use an `idle.probe` for socket work.

## Restart Recovery and `on_boot`

Sleepi saves per-service state (keyed by SHA-256 of `id`) in `--state-dir`.
By default, `--state-dir` is `<config>.state` (for example `~/.sleepi/config.json.state`).

Sleepi reads the platform boot UUID (`/proc/sys/kernel/random/boot_id` on Linux):

- **Same boot UUID (daemon restart):** Adopts live readiness or absence and keeps wake-hold deadlines. `on_boot` does not run.
- **Changed boot UUID (host reboot):** Applies `on_boot` (`awake`, `asleep`, or `restore`). Prior wake holds expire.
- **Unreadable record:** Logs the error, proxies a ready upstream, and disables lifecycle actions.
