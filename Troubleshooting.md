<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Troubleshooting

## Common Issues

- **Missing configuration (`exit 1`):** `sleepi` prints the exact missing path to `stderr`. Create `~/.sleepi/config.json` or pass `--config <PATH>`.
- **Service stays awake:** Run `sleepi --check`. A failed, timed-out, malformed, or zero-idle probe keeps the service running.
- **Unreadable state record:** Sleepi proxies a ready upstream and disables lifecycle actions. Inspect `--state-dir` before removing a bad record.
- **Daemon unreachable in TUI:** Make sure the daemon runs as the same user with the same `--config` and `XDG_RUNTIME_DIR`.
- **NDU suite removal:** Run `~/.local/bin/ndx-dev-utils -rm` to stop `ndx-sleepi.service` offline while keeping `~/.sleepi/config.json` and state.

<!-- ndx-ste-mode: procedure -->
## Revert to Direct Access (Systemd)

1. Stop and disable `sleepi.service`.

```sh
sudo systemctl disable --now sleepi.service
```

2. Make sure Sleepi released its port with `ss -ltnp`.
3. Restore the original application bind address, start the app, and restore the client route.

<!-- ndx-ste-mode: description -->
## Open Upstream Qualification Issues

- [`#22`–`#26`](https://github.com/ndx-au/sleepi/issues/22): Household Immich deployment, boot policies, and rollback.
- [`#46`–`#49`](https://github.com/ndx-au/sleepi/issues/46): Live macOS, FreeBSD, and WSL 2 qualification.
- [`#59`, `#60`, `#66`](https://github.com/ndx-au/sleepi/issues/59): Approved developer service comparison trial and rollback checklist.
