<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Systemd and Operations

For always-on Linux hosts, run Sleepi as the `sleepi` system user under systemd.
The unit file is `docs/systemd/sleepi.service`.
The system wrapper `scripts/sleepi-system` always passes `--config /etc/sleepi/config.json`.

## Directory and Permission Layout

| Path | Owner and Mode | Purpose |
| --- | --- | --- |
| `/opt/sleepi` | `root:root` | Dedicated Python virtual environment with Sleepi |
| `/etc/sleepi/config.json` | `root:sleepi` (`0640`) | System configuration (readable by `sleepi`, writable by `root`) |
| `/etc/sleepi/svc/<id>/` | `root:sleepi` (`0750`) | Helper scripts (`start.sh`, `stop.sh`, `idle.sh`, `absent.sh`) |
| `/var/lib/sleepi` | `sleepi:sleepi` (`0700`) | Durable per-service state outside `/etc/sleepi` |

> [!NOTE]
> When migrating a service from user scope, keep the existing state directory instead of creating an empty one.

<!-- ndx-ste-mode: procedure -->
## Install and Enable

1. Create the system account, directories, and virtual environment.

```sh
sudo useradd --system --user-group --shell /usr/sbin/nologin sleepi
sudo install -d -o root -g sleepi -m 0750 /etc/sleepi /etc/sleepi/svc
sudo python3 -m venv /opt/sleepi
sudo /opt/sleepi/bin/python -m pip install /path/to/sleepi-0.1.0-py3-none-any.whl
sudo install -o root -g sleepi -m 0640 ./config.json /etc/sleepi/config.json
sudo install -m 0755 scripts/sleepi-system /usr/local/bin/sleepi-system
sudo install -m 0644 /opt/sleepi/share/sleepi/sleepi.service /etc/systemd/system/sleepi.service
sudo install -d -o sleepi -g sleepi -m 0700 /var/lib/sleepi
```

2. Test the configuration and enable the systemd unit.

```sh
sudo -u sleepi /usr/local/bin/sleepi-system --check
sudo systemctl daemon-reload
sudo systemctl enable --now sleepi.service
```

## Operator Commands Under Systemd

Run status, `--check`, `tui`, or `dashboard` as the `sleepi` user with `XDG_RUNTIME_DIR=/run/sleepi`.

```sh
systemctl status sleepi.service
journalctl -b -u sleepi.service
sudo -u sleepi env XDG_RUNTIME_DIR=/run/sleepi /usr/local/bin/sleepi-system --check
sudo -u sleepi env XDG_RUNTIME_DIR=/run/sleepi /usr/local/bin/sleepi-system tui
sudo -u sleepi env XDG_RUNTIME_DIR=/run/sleepi /usr/local/bin/sleepi-system dashboard
```

## Revert to Direct Access

1. Stop and disable `sleepi.service`.

```sh
sudo systemctl disable --now sleepi.service
```

2. Make sure Sleepi released its port with `ss -ltnp`.
3. Restore the original application bind address, start the app, and restore the client route.
4. Make sure the client URL returns the application response.
