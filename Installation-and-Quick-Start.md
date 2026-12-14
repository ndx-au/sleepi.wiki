# Installation and Quick Start

Sleepi requires **Python 3.11 or newer** (`python3 -m venv`, such as `python3-venv` on Debian) and runs as a foreground process.

## User-Scope Installation (Recommended for Trying Sleepi)

From a checkout of the repository, run the installer as an ordinary (non-root) user:

```sh
./scripts/install-user.sh
```

> [!NOTE]
> The user installer refuses to run as root and refuses unsupported platforms (such as native Windows outside WSL) before writing any files.

What `./scripts/install-user.sh` does:
1. Creates an isolated virtual environment and installs the launcher at `~/.local/bin/sleepi`.
2. On first run, writes:
   - `~/.sleepi/AGENTS.md` — local setup notes
   - `~/.sleepi/COMPOSE.md` — Compose group guide
   - `~/.sleepi/config.json` — default config with the bundled `test` service
   - `~/.sleepi/svc/test/` — helper scripts (`start.sh`, `stop.sh`, `idle.sh`, `absent.sh`) and notes
3. On subsequent runs, upgrades the Sleepi package while leaving your existing `config.json`, notes, and helper scripts untouched.

To install from a built wheel instead of the source checkout:

```sh
./scripts/install-user.sh dist/sleepi-0.1.0-py3-none-any.whl
```

For a package-only install without the user kit or demo service:

```sh
python3 -m pip install .
```

## Try the Bundled `test` Service

1. Start the foreground daemon in Terminal 1:

```sh
~/.local/bin/sleepi
```

2. Open `http://127.0.0.1:18766/` in your browser. It remains asleep (HTTP 503 wake page) until you click **Wake service** or wake it from the CLI.

3. In Terminal 2 (as the same user):

```sh
export PATH="$HOME/.local/bin:$PATH"
sleepi status
sleepi wake test
sleepi status
```

The bundled `test` service uses a 3-second idle threshold and a 3-second minimum awake hold so you can watch it wake, serve `sleepi-test-upstream`, and automatically go back to sleep when quiet.
