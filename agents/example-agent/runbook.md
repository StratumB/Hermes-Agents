# Runbook: example-agent

> Day-2 operations for the `example-agent` template. Replace placeholder text with this agent's actual operational reality. Most commands below assume Debian 13 / systemd inside the agent host — the platform underneath it (Proxmox CT, Docker container, cloud VM) only matters for snapshot/upgrade/rollback procedures, which are explicitly platform-flagged.

---

## Service identity

| Item | Value |
|---|---|
| Service name | `<agent-name>.service` |
| Service user | `<agent-name>` |
| Config file | `/etc/<agent-name>/config.yaml` |
| Log location | `journalctl -u <agent-name>.service` (and/or `/var/log/<agent-name>/`) |
| Listening port | `<port>` |
| Health endpoint | `http://<host-ip>:<port>/healthz` |
| Platform | *(Proxmox+LXC / Docker / cloud VM / bare metal — fill in)* |
| Platform identifier(s) | *(e.g. Proxmox CT IDs, Docker container names, cloud instance IDs — list each running instance)* |

---

## Health checks

### Quick liveness

```bash
systemctl is-active <agent-name>.service
curl -sf http://localhost:<port>/healthz
```

### Deeper readiness

*(Replace with whatever proves the agent's actual skill is working — e.g. round-trip a small test payload, query a downstream dependency, check a queue depth.)*

```bash
# placeholder
curl -sf http://localhost:<port>/readyz | jq .
```

---

## Common operations

### Restart the service

```bash
systemctl restart <agent-name>.service
systemctl status <agent-name>.service
journalctl -u <agent-name>.service -n 50 --no-pager
```

### Reload config without dropping in-flight requests

*(Only document if the agent supports it. Otherwise delete this section and use a full restart.)*

```bash
# placeholder — agent-specific
systemctl reload <agent-name>.service
```

### Tail logs

```bash
journalctl -u <agent-name>.service -f
```

### Rotate logs

If the agent writes its own log files (not just journald), confirm `logrotate` is configured:

```bash
cat /etc/logrotate.d/<agent-name> 2>/dev/null || echo "no logrotate config — investigate"
```

### Upgrade the agent

*(Document the exact upgrade procedure. Pin specific commands.)*

```bash
# 1. Snapshot first — always. Mechanism is platform-specific:
#    Proxmox+LXC:  pct snapshot <ct-id> pre-upgrade-$(date -I) --description "Before upgrading <agent-name> to <version>"  (run on the Proxmox host)
#    Docker:       docker commit <container> hermes/<agent-name>:pre-upgrade-$(date -I)
#    Cloud VMs:    take a provider-native image/AMI (CLI or console)
#    Bare metal:   ZFS/Btrfs snapshot or your config-management backup

# 2. Stop the service
systemctl stop <agent-name>.service

# 3. <agent-specific upgrade steps>

# 4. Start and verify
systemctl start <agent-name>.service
curl -sf http://localhost:<port>/healthz
```

### Roll back

If the upgrade goes wrong, restore from the snapshot you took before starting. Mechanism is platform-specific:

```bash
# Proxmox+LXC (on the Proxmox host):
#   pct stop <ct-id>
#   pct rollback <ct-id> pre-upgrade-<date>
#   pct start <ct-id>

# Docker:
#   docker stop <container> && docker rm <container>
#   docker run ... hermes/<agent-name>:pre-upgrade-<date>

# Cloud VMs:
#   replace the instance with one launched from the pre-upgrade image/AMI

# Bare metal (ZFS example):
#   zfs rollback <pool>/<dataset>@pre-upgrade-<date>
```

Confirm the agent comes up clean. Document the failure in the *Known failure modes* section below so the next operator doesn't repeat it.

---

## Known failure modes

*(One entry per real failure mode that has been seen in this environment. Symptom → diagnosis → fix.)*

### Symptom: *e.g. service flaps every few minutes*

- **Diagnosis steps:** *(grep journald for the OOM line, check resource limits, etc.)*
- **Fix:** *(e.g. raise host memory from 8 GiB to 16 GiB via the platform's sizing mechanism; or cap a runaway worker pool in config.)*

### Symptom: *e.g. healthz returns 503 but service is "active"*

- **Diagnosis steps:** *(check downstream dependency reachability, inspect agent's startup logs for a stuck initialization step.)*
- **Fix:** *(e.g. restart the upstream dep; or restart this agent after the dep comes back.)*

*(Add more as you encounter them. Empty placeholders here are worse than no entry — delete unused sections rather than leaving them.)*

---

## Escalation

| Severity | Who to notify | How |
|---|---|---|
| Agent down, no impact | *(name/role)* | *(channel/email)* |
| Agent down, blocking other agents or workflows | *(name/role)* | *(channel/email)* |
| Suspected security incident (unexpected outbound traffic, unknown processes) | *(name/role)* | *(channel/email — and isolate the agent host immediately. Platform-specific: `pct stop <id>` on Proxmox, `docker stop <container>` on Docker, stop/quarantine the instance via cloud console.)* |

---

## Maintenance windows

*(If this agent has scheduled jobs, deployment freezes, or quiet-hour windows, document them here.)*

- *e.g. nightly retraining job runs 02:00–03:00 — avoid restarts during this window.*
- *e.g. monthly model refresh on the first Sunday — coordinate with `<other-agent>` which depends on this one's output.*

---

## See also

- [`README.md`](README.md) — what this agent is and what it does
- [`setup.md`](setup.md) — how it was installed
- [`../../infrastructure/README.md`](../../infrastructure/README.md) — platform-guide index (start here if you need to consult the underlying platform's docs)
