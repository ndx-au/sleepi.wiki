<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Configuration

Sleepi reads a UTF-8 JSON file with a nonempty `services` array.
User commands read `~/.sleepi/config.json` by default from any directory.
Pass `--config PATH` to select another file, such as `/etc/sleepi/config.json`.
If the file is missing, Sleepi prints the path to `stderr` and exits `1` before binding listeners.

## Field Reference

| Field | Accepted Values and Default |
| --- | --- |
| `id` | Unique nonblank string (`[A-Za-z0-9._-]+`). Do not rename after deployment. |
| `listen` | `host:port` or `[IPv6]:port` (port `1`–`65535`). |
| `upstream` | Absolute `http://` or `https://` URL without a fragment. |
| `idle.probe` | `{"type":"http","url":"..."}` or `{"type":"command","argv":["..."]}`. |
| `idle.after_seconds` | Nonnegative integer. Default: `1800` (30 minutes). |
| `idle.poll_seconds` | Positive integer. Default: `60`. |
| `idle.timeout_seconds` | Positive integer. Default: `5`. |
| `idle.veto_inflight_requests` | Boolean. Default: `true` (active HTTP transfers defer stop). |
| `wake.min_awake_seconds` | Nonnegative integer. Optional. Defaults to `idle.after_seconds`. |
| `start`, `stop` | Object with `argv` array starting with an absolute executable path. |
| `ready.probe` | HTTP (expects 2xx) or command (expects exit `0`). |
| `ready.absent_probe` | Optional read-only command. Exits `0` only when the service is down. |
| `ready.deadline_seconds` | Required positive integer covering `start` and readiness polling. |
| `on_boot` | `awake`, `restore`, or `asleep`. |
| `admission` | Optional Linux-only Resource Cop `startup_lease` v1 block. |

## Boot Behavior and Restart Recovery

Sleepi saves per-service state (keyed by SHA-256 of `id`) in `--state-dir` (default `<config>.state`).
It reads the platform boot UUID (`/proc/sys/kernel/random/boot_id` on Linux):

- **Same boot UUID (daemon restart):** Adopts live readiness or absence and keeps wake-hold deadlines. `on_boot` does not run.
- **Changed boot UUID (host reboot):** Applies `on_boot` (`awake`, `asleep`, or `restore`). Prior wake holds expire.
- **Unreadable record:** Logs the error, proxies a ready upstream, and disables lifecycle actions.

## In-Flight Transfer Veto

With `idle.veto_inflight_requests: true` (default), active uploads, responses, and pending WebSocket handshakes defer stop.
Established WebSockets clear the HTTP veto, so use an `idle.probe` when socket activity must keep the service awake.
