<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# TUI and Dashboard

## Terminal UI (`sleepi tui`)

`sleepi tui` runs over SSH and shows each service, its state, its decision reason, and its remaining hold time.

- Opening or refreshing the TUI never wakes or probes applications.
- Select a sleeping service to wake it (`c` cancels a pending wait, `q` quits).
- For system installs, run `sleepi-system tui`.

<!-- ndx-ste-mode: procedure -->
## Browser Dashboard (`sleepi dashboard`)

`sleepi dashboard` runs as a separate process on `127.0.0.1:8765` by default.

1. Forward port `8765` over SSH from a desktop host.

```sh
ssh -N -L 8765:127.0.0.1:8765 operator@daemon-host
```

2. Open `http://127.0.0.1:8765/` in a browser.

> [!WARNING]
> `sleepi dashboard` has no login and checks the browser `Host` header against its listener.
> Keep it on `127.0.0.1:8765` behind SSH forwarding, or restrict access when using `--listen`.
