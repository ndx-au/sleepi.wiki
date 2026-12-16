<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# CLI

Run operator commands as the daemon user with the same `--config` and `XDG_RUNTIME_DIR`.

## Subcommands and Flags

| Command | Behavior |
| --- | --- |
| `sleepi` | Start the foreground daemon, bind listeners, and apply `on_boot` rules. |
| `sleepi status` | Print daemon snapshots as JSON without probing upstreams. |
| `sleepi --check` | Preview shutdown decisions (`live` from socket or `offline` probes). |
| `sleepi wake <SERVICE>` | Request startup. Repeated requests join the same attempt. |
| `sleepi cancel <SERVICE>` | Cancel a pending capacity wait without stopping a started service. |
| `sleepi tui` | Open the interactive terminal overview. |
| `sleepi dashboard [--listen HOST:PORT]` | Serve the browser overview (default `127.0.0.1:8765`). |

Global flags:

- `--config PATH`: Configuration file path (default `~/.sleepi/config.json`).
- `--state-dir PATH`: Persistent state directory for daemon mode (default `<CONFIG>.state`).

## Exit Codes, `stdout`, and `stderr`

- **Missing configuration:** Prints `sleepi: config error: configuration file not found: <PATH>` to `stderr` and exits `1`.
- **`sleepi --check`:** Prints one JSON object per service to `stdout`. Exits `0` for healthy services and `1` for configuration or probe errors.
- **`sleepi status`:** Prints a JSON array to `stdout`. Observation timestamps (`ns`) use the host monotonic clock.

## Cancellation Limits

`sleepi cancel <SERVICE>` cancels only a pending capacity wait before `start.argv` runs.
Once a service starts, `cancel` leaves it running.
In `v0.1.0-alpha.3`, `sleepi status` can report a capacity wait as `starting` without a structured `can_cancel` flag.
