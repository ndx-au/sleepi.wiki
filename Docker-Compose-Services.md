<!-- ndx-ste-mode: description -->

> **Legacy documentation.** Standalone development has ended. This page documents the legacy release. Development continues privately in NDU pending beta. Please do not file new work here.

# Docker Compose Services

Sleepi can manage a single Docker Compose service or an owned group of Compose services.
It leaves shared infrastructure (such as a shared database or peer service) running.

> [!NOTE]
> Sleepi itself needs no Docker client.
> `sleepi.compose` runs only inside your helper script (`group.sh`) under a Docker-authorized account.

## Single Service Compared with Owned Group

- **Single Compose service:** Simple `docker compose -p "$PROJECT" -f "$FILE" up -d` and `down` scripts work.
- **Multi-container group with shared dependencies:** Use `python -m sleepi.compose /path/to/group.json <action>`.
- The `sleepi.compose` helper never runs a group-wide `down` that stops shared containers.

## Eligibility Rules for Compose Groups

1. One replica per service, one loopback frontend (`127.0.0.1`), no host networking, and persistent volumes.
2. `restart: "no"` on owned members so Docker does not restart stopped containers.
3. Health checks on every owned service and required shared dependency.
4. `io.sleepi.role` labels matching `group.json` (`app`, `worker`, `dependency`, `shared`, or `peer`).
5. Pre-created containers: `sleepi.compose` never creates, recreates, or removes containers or volumes.

No `shared` or `peer` service can depend on an owned member.

## Example `group.json` and `group.sh`

This `group.json` example defines five members.

```json
{
  "project": "documents",
  "port": 18081,
  "activity": ["/etc/sleepi/svc/docs/activity.sh"],
  "after_seconds": 1800,
  "alternate_routes": [],
  "schedules": [],
  "exclusive_ingress": true,
  "members": {
    "frontend": {"role": "app", "needs": ["worker", "db"]},
    "worker": {"role": "worker", "needs": ["queue"]},
    "queue": {"role": "dependency", "needs": []},
    "db": {"role": "shared", "needs": []},
    "peer": {"role": "peer", "needs": []}
  }
}
```

This script wraps `group.json`.

```sh
#!/bin/sh
exec "/opt/sleepi/bin/python" -m sleepi.compose /etc/sleepi/svc/docs/group.json "$1"
```

Map `group.sh` arguments into `config.json`.

| `config.json` Field | `group.sh` Argument |
| --- | --- |
| `start.argv` | `["/etc/sleepi/svc/docs/group.sh", "start"]`. |
| `stop.argv` | `["/etc/sleepi/svc/docs/group.sh", "stop"]`. |
| `idle.probe` | `{"type": "command", "argv": ["/etc/sleepi/svc/docs/group.sh", "idle"]}`. |
| `ready.probe` | `{"type": "command", "argv": ["/etc/sleepi/svc/docs/group.sh", "ready"]}`. |
| `ready.absent_probe` | `{"type": "command", "argv": ["/etc/sleepi/svc/docs/group.sh", "absent"]}`. |

Your `activity.sh` command must print a fresh JSON snapshot.

```json
{"observed_at":1730000000.25,"idle_seconds":{"frontend":90,"worker":0,"queue":0}}
```

The minimum `idle_seconds` across owned members controls the group.
A busy worker keeps the group awake even when the frontend is idle.
Run `group.sh status` first to inspect Docker metadata before registration.
