<!-- ndx-ste-mode: description -->
# Installation and Quick Start

Sleepi needs **Python 3.11 or newer** (`python3 -m venv`, such as `python3-venv` on Debian).
It runs as a foreground process.

<!-- ndx-ste-mode: procedure -->
## User-Scope Installation

Run the installer as an ordinary (non-root) user from a repository checkout.

```sh
./scripts/install-user.sh
```

> [!NOTE]
> The installer refuses root and unsupported platforms (such as native Windows outside WSL) before writing files.

<!-- ndx-ste-mode: description -->
The `./scripts/install-user.sh` script does three things:

1. It creates a virtual environment and installs `~/.local/bin/sleepi`.
2. On first run, it writes `~/.sleepi/AGENTS.md`, `COMPOSE.md`, `config.json`, and `~/.sleepi/svc/test/`.
3. On later runs, it upgrades Sleepi and keeps existing `config.json`, notes, and helper scripts.

<!-- ndx-ste-mode: procedure -->
To install from a built wheel instead of the checkout, pass the wheel path.

```sh
./scripts/install-user.sh dist/sleepi-0.1.0-py3-none-any.whl
```

For a package-only install without the user kit, run `pip install`.

```sh
python3 -m pip install .
```

## Try the Bundled `test` Service

1. Start the daemon in Terminal 1.

```sh
~/.local/bin/sleepi
```

2. Open `http://127.0.0.1:18766/` in a browser.
It shows the HTTP 503 wake page until woken.

3. In Terminal 2, wake the service as the same user.

```sh
export PATH="$HOME/.local/bin:$PATH"
sleepi status
sleepi wake test
sleepi status
```

<!-- ndx-ste-mode: description -->
The `test` service uses a 3-second idle threshold and a 3-second minimum awake hold.
It serves `sleepi-test-upstream` when awake and sleeps again when quiet.
