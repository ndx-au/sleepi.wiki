# Systemd and Operations

For always-on Linux hosts, run Sleepi as a dedicated system account (`sleepi`) under systemd. The reference unit is `docs/systemd/sleepi.service` and the wrapper is `scripts/sleepi-system` (which always passes `--config /etc/sleepi/config.json`).

## Directory & Permission Layout

| Path | Owner / Mode | Purpose |
| --- | --- | --- |
| `/opt/sleepi` | `root:root` | Dedicated Python virtual environment with Sleepi installed |
| `/etc/sleepi/config.json` | `root:sleepi` (`0640`) | System configuration (readable by `sleepi`, writable only by `root`) |
| `/etc/sleepi/svc/<id>/` | `root:sleepi` (`0750`) | Helper scripts (`start.sh`, `stop.sh`, `idle.sh`, `absent.sh`) |
| `/var/lib/sleepi` | `sleepi:sleepi` (`0700`) | Durable per-service state (never put state under `/etc/sleepi`) |

> [!TIP]
> If migrating an existing service from a user install to system scope, preserve the state directory holding that service ID rather than starting with an empty directory.

## Install and Enable

```sh
sudo useradd --system --user-group --shell /usr/sbin/nologin sleepi
sudo install -d -o root -g sleepi -m 0750 /etc/sleepi /etc/sleepi/svc
sudo python3 -m venv /opt/sleepi
sudo /opt/sleepi/bin/python -m pip install /path/to/sleepi-0.1.0-py3-none-any.whl
sudo install -o root -g sleepi -m 0640 ./config.json /etc/sleepi/config.json
sudo install -m 0755 scripts/sleepi-system /usr/local/bin/sleepi-system
sudo install -m 0644 /opt/sleepi/share/sleepi/sleepi.service /etc/systemd/system/sleepi.service
sudo install -d -o sleepi -g sleepi -m 0700 /var/lib/sleepi

# Validate before starting
sudo -u sleepi /usr/local/bin/sleepi-system --check
sudo systemctl daemon-reload
sudo systemctl enable --now sleepi.service
```

## Operator Commands Under Systemd

```sh
# Check status and logs
systemctl status sleepi.service
journalctl -b -u sleepi.service

# Run --check, TUI, or dashboard against the running daemon
sudo -u sleepi env XDG_RUNTIME_DIR=/run/sleepi /usr/local/bin/sleepi-system --check
sudo -u sleepi env XDG_RUNTIME_DIR=/run/sleepi /usr/local/bin/sleepi-system tui
sudo -u sleepi env XDG_RUNTIME_DIR=/run/sleepi /usr/local/bin/sleepi-system dashboard
```

## Rollback to Direct Access

Before putting a service behind Sleepi, record its original listener, unit enablement, and client URL. To roll back cleanly:

1. `sudo systemctl disable --now sleepi.service`
2. Verify Sleepi released the listener (`ss -ltnp`).
3. Restore the application's original bind address, start it with its own manager, and restore the client/reverse-proxy route.
4. Verify the client-visible URL returns the application response.
