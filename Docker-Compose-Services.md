# Docker Compose Services

Sleepi can manage either a dedicated single-service Compose project or an **owned group** of Compose services (for example a web frontend, background worker, and dedicated queue) while leaving shared infrastructure (such as a shared database or peer service) untouched.

> [!IMPORTANT]
> Sleepi itself never needs a Docker client. The `sleepi.compose` helper runs only when invoked by your service helper script (`group.sh`) under an account already authorized to talk to Docker.

## Single-Service Compose vs. Owned Group

- **Dedicated single-service project** (no shared dependencies or unrelated containers): simple `docker compose -p "$PROJECT" -f "$FILE" up -d` / `down` helpers work.
- **Multi-container project or shared dependencies**: use `python -m sleepi.compose /path/to/group.json <action>` so Sleepi never runs a project-wide `down` that would tear down shared containers.

## Eligibility Rules for Compose Groups

1. **One replica per service**, one frontend bound to loopback (`127.0.0.1`), no published worker/dependency ports, no host networking, and persistent data volumes.
2. **`restart: "no"`** on owned members (otherwise Docker restarts containers behind Sleepi's back).
3. **Health checks** on every owned service and required shared dependency.
4. **Explicit roles via `io.sleepi.role` labels** and a matching `group.json` plan. Only `app`, `worker`, and `dependency` are owned; `shared` and `peer` services are never stopped or started by Sleepi. No `shared` or `peer` service may depend on an owned member.
5. **Pre-created containers:** The helper never creates, recreates, or removes containers or volumes—it only starts/stops existing owned containers.

## Example `group.json` and `group.sh`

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

Wrapper script (`group.sh`):

```sh
#!/bin/sh
exec "/opt/sleepi/bin/python" -m sleepi.compose /etc/sleepi/svc/docs/group.json "$1"
```

Wire `group.sh` into `config.json`:

| `config.json` Setting | `group.sh` Argument |
| --- | --- |
| `start.argv` | `["/etc/sleepi/svc/docs/group.sh", "start"]` |
| `stop.argv` | `["/etc/sleepi/svc/docs/group.sh", "stop"]` |
| `idle.probe` | `{"type": "command", "argv": ["/etc/sleepi/svc/docs/group.sh", "idle"]}` |
| `ready.probe` | `{"type": "command", "argv": ["/etc/sleepi/svc/docs/group.sh", "ready"]}` |
| `ready.absent_probe` | `{"type": "command", "argv": ["/etc/sleepi/svc/docs/group.sh", "absent"]}` |

Your `activity.sh` command must return a fresh snapshot covering all owned members:

```json
{"observed_at": 1730000000.25, "idle_seconds": {"frontend": 90, "worker": 0, "queue": 0}}
```

The minimum `idle_seconds` across owned members controls the group, so a busy worker vetoes sleep even when the frontend is idle. Run `group.sh status` first to validate Docker metadata before registering the service.
