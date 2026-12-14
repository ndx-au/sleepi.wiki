<!-- ndx-ste-mode: description -->
# CLI, TUI, and Dashboard

Run all operator commands as the daemon user with the same `--config` and `XDG_RUNTIME_DIR`.

## Command Reference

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

## Terminal UI (`sleepi tui`)

`sleepi tui` runs cleanly over SSH.
It shows each service, its state, its decision reason, and its remaining hold time.

- Opening or refreshing the TUI never wakes or probes applications.
- Select a sleeping service to wake it (`c` cancels a pending wait, `q` quits).
- For system installs, run `sleepi-system tui`.

<!-- ndx-ste-mode: procedure -->
## Browser Dashboard (`sleepi dashboard`)

`sleepi dashboard` binds to `127.0.0.1:8765` by default.

1. Forward port `8765` over SSH from a desktop host.

```sh
ssh -N -L 8765:127.0.0.1:8765 operator@daemon-host
```

2. Open `http://127.0.0.1:8765/` in a browser.

> [!WARNING]
> `sleepi dashboard` has no login and checks the browser `Host` header against its listener.
> Keep it on `127.0.0.1:8765` behind SSH forwarding, or restrict access when using `--listen`.
