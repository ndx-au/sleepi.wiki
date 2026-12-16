<!-- ndx-ste-mode: procedure -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Quick Start

1. Run `sleepi --check` without a configuration file to see the missing-configuration path.

```sh
sleepi --check
```

Expected `stderr` (`exit 1`):

```text
sleepi: config error: configuration file not found: /home/user/.sleepi/config.json
```

2. Test a minimal safe configuration file (`on_boot: "asleep"`, no destructive stop) with `--check`.

```sh
cat > /tmp/sleepi-demo.json <<'EOF'
{
  "services": [
    {
      "id": "demo",
      "listen": "127.0.0.1:19991",
      "upstream": "http://127.0.0.1:19992",
      "idle": {
        "probe": {"type": "command", "argv": ["/bin/sh", "-c", "printf '{\"idle_seconds\": 10}\n'"]},
        "after_seconds": 5,
        "poll_seconds": 1
      },
      "start": {"argv": ["/bin/true"]},
      "stop": {"argv": ["/bin/true"]},
      "ready": {
        "probe": {"type": "command", "argv": ["/bin/true"]},
        "absent_probe": {"argv": ["/bin/true"]},
        "deadline_seconds": 5
      },
      "on_boot": "asleep"
    }
  ]
}
EOF
sleepi --check --config /tmp/sleepi-demo.json
```

Expected output (`exit 0`):

```json
{"id": "demo", "idle_seconds": 10, "probe_error": null, "idle_after_seconds": 5, "min_awake_seconds": 5, "remaining_min_awake_seconds": "unknown", "veto_inflight_requests": true, "request_veto_active": "unknown", "decision": "conditional", "decision_reasons": ["Minimum-awake interval must have expired.", "No in-flight HTTP request may veto shutdown."], "observation_source": "offline"}
```

3. For the bundled `test` service from `./scripts/install-user.sh`, start `~/.local/bin/sleepi` and open `http://127.0.0.1:18766/`.
4. Wake and inspect the `test` service from a second terminal.

```sh
sleepi status
sleepi wake test
sleepi status
```
