# CLI, TUI, and Dashboard

Run all operator commands as the **daemon user** with the same `--config` (and `XDG_RUNTIME_DIR` if applicable).

## Command Reference

| Command | Behavior |
| --- | --- |
| `sleepi` | Start the foreground daemon, bind configured front doors, and reconcile `on_boot` policies |
| `sleepi status` | Read daemon snapshots as JSON (safe for monitoring; never probes upstreams or providers) |
| `sleepi --check` | Preview shutdown decisions (`live` from daemon socket when running, `offline` probes otherwise) |
| `sleepi wake <SERVICE>` | Request startup; concurrent requests join the same attempt |
| `sleepi cancel <SERVICE>` | Cancel a pending Resource Cop capacity wait (leaves an already-started service running) |
| `sleepi tui` | Open the interactive terminal overview |
| `sleepi dashboard [--listen HOST:PORT]` | Serve the browser overview (defaults to `127.0.0.1:8765`) |

Global options:
- `--config PATH` — Config file path (defaults to `~/.sleepi/config.json`)
- `--state-dir PATH` — Persistent state directory (daemon mode only; defaults to `<CONFIG>.state`)

## Terminal UI (`sleepi tui`)

`sleepi tui` works cleanly over SSH and shows every managed service, its current state, the reason for its sleep/wake decision, and remaining keep-awake time.

- Opening or refreshing the TUI never wakes or probes applications.
- Select a sleeping service to request a wake (`c` cancels a pending capacity wait; `q` quits).
- For a system-wide install, use `sleepi-system tui` (see [Systemd and Operations](Systemd-and-Operations)).

## Browser Dashboard (`sleepi dashboard`)

`sleepi dashboard` runs as a separate process and binds to `127.0.0.1:8765` by default.

To view it from a desktop browser when Sleepi runs on a remote host, forward the port over SSH:

```sh
ssh -N -L 8765:127.0.0.1:8765 operator@daemon-host
```

Then open `http://127.0.0.1:8765/`.

> [!WARNING]
> The dashboard has no built-in login and checks the browser `Host` header against its listener address. Keep it bound to `127.0.0.1:8765` behind SSH forwarding, or restrict network access if using `--listen`.
