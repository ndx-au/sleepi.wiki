<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Installation

Sleepi needs **Python 3.11 or newer** (`python3 -m venv`, such as `python3-venv` on Debian).

<!-- ndx-ste-mode: procedure -->
## NDU Suite Install (`v0.1.0-alpha.3`)

The suite installer requires GitHub CLI (`gh`) with active `ndx-au` membership (`read:org`).

1. Review `~/.sleepi/config.json` before installing without `--no-services`.
2. Run the reviewed suite installer (`--no-services` skips user units).

```sh
curl -fsSL https://ndx.au/ndx-dev-utils | sh
curl -fsSL https://ndx.au/ndx-dev-utils | sh -s -- --no-services
```

3. Answer `y` if unmanaged files exist in `~/.local/bin`, or pass `--replace` noninteractively.

<!-- ndx-ste-mode: description -->
When `~/.sleepi/config.json` is missing, NDU defers Sleepi service setup.
Create `~/.sleepi/config.json` and rerun `ndx-dev-utils` when ready.
To remove the suite offline while keeping configuration and history, run `~/.local/bin/ndx-dev-utils -rm`.

<!-- ndx-ste-mode: procedure -->
## Standalone User Install

Run the user installer as an ordinary (non-root) user from a repository checkout.

```sh
./scripts/install-user.sh
```

<!-- ndx-ste-mode: description -->
On first run, `./scripts/install-user.sh` creates `~/.local/bin/sleepi`, `~/.sleepi/config.json`, and `~/.sleepi/svc/test/`.
On later runs, it upgrades Sleepi and keeps existing `config.json`, notes, and helper scripts.
For a package-only install without the demo service, run `python3 -m pip install .`.
