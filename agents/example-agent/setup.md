# Setup: example-agent

> ### Is this your first Hermes agent?
>
> **Every agent in this repo runs on an "agent host"** — a Linux environment (LXC container, Docker container, VM, or bare-metal box) reachable to its operator. Before you start any agent-specific steps below, you need a host ready.
>
> - If you've **never built a Hermes agent host before**, stop here and pick a platform from [`../../infrastructure/README.md`](../../infrastructure/README.md), then follow that platform's guide. Come back when the platform guide's verification step passes.
> - If you've already built a host once and just need another for this agent, return to the same platform guide and skim.
> - If you intend to **share an existing host** with this agent rather than create a new one, see *Host model* below.
>
> ### Which platform style are you on?
>
> The procedure below is written for **Style 1 (SSH-able host)** — Proxmox+LXC, VMs, bare metal. Steps assume you can `ssh root@<host>` and run `apt`, `useradd`, and `systemctl` directly. This is the default and covers most platforms.
>
> If you picked **Style 2 (Docker / application container)**, the procedure here doesn't apply directly. Build-time setup (installing dependencies, creating the service user, installing the agent) happens in a `Dockerfile`, and runtime configuration happens in a compose service stanza. See the [Docker guide §7 — How agents map onto this platform](../../infrastructure/docker/01-docker-engine-setup.md#7-how-agents-map-onto-this-platform) for the template, and adapt the per-agent specifics from this file accordingly.
>
> (A dedicated Style 2 section of this template is outstanding work — when you stand up your first Docker-hosted agent, capture the deltas and consider folding them in.)

---

## Host model for this agent

**Pattern: *(Dedicated host | Shared host — pick one and delete the other when adapting this template)***

**Justification:** *(One sentence. Why this pattern for this agent? Reminder: this decision is independent of which platform you use — see the root README's host-to-agent model section for the framework.)*

See the [root README — Host-to-agent model](../../README.md#host-to-agent-model--hybrid-when-to-use-which) for the decision framework if you're unsure which pattern this agent should use.

---

## 0. Confirm prerequisites

Before installing the agent itself:

1. [ ] Agent host exists and is reachable: `ssh root@<host-ip>` succeeds.
2. [ ] Host sized per the *Resource profile* in this agent's [`README.md`](README.md). Sizing is applied via your platform's mechanism (Proxmox CT memory limits, Docker `--memory`, cloud instance type, etc.).
3. [ ] Outbound network works: inside the host, `apt update` completes without errors.
4. [ ] *(Agent-specific prereqs from `README.md` — credentials, mounts, upstream services — are in place.)*

---

## 1. Connect to the host

```bash
# from your workstation
ssh root@<your-host-ip>
```

All steps below run *inside* the agent host unless explicitly noted as "(on the underlying platform)" — e.g. snapshot commands that run on the Proxmox host, `docker exec` from a Docker host, or cloud CLI calls from your workstation.

---

## 2. Install base dependencies

The steps below assume **Debian 13 (Trixie) or compatible** Debian-family userland — which every platform guide produces. If your platform guide produced a different OS, translate `apt` accordingly.

*(Replace this block with whatever the agent actually needs. Common shape:)*

```bash
apt update
apt install -y \
    <package-1> \
    <package-2> \
    <package-3>
```

*(If the agent has a Python runtime, document the exact version and install method here. If it pulls a binary release, document the URL and checksum. If it builds from source, document the build steps.)*

---

## 3. Create a service user

Running the agent as `root` is not acceptable. Create a dedicated user:

```bash
useradd --system --create-home --shell /bin/bash --home-dir /var/lib/<agent-name> <agent-name>
```

*(Adjust the home directory and shell to whatever the agent expects.)*

---

## 4. Install the agent

*(Step-by-step install. Replace with the actual procedure for this agent. Examples that commonly appear here: `pip install`, `npm install`, `git clone + cargo build`, downloading a release tarball.)*

```bash
# placeholder — replace with the real install
sudo -u <agent-name> bash -c 'cd /var/lib/<agent-name> && <install command>'
```

---

## 5. Configure the agent

*(Where does config live? `/etc/<agent-name>/config.yaml`? Environment file? Document the path, the schema, and the minimum required values.)*

Example configuration shape:

```yaml
# /etc/<agent-name>/config.yaml
listen:
  host: 0.0.0.0
  port: 8080
log_level: info
# ... agent-specific keys
```

Set tight permissions on any config that holds secrets:

```bash
chown root:<agent-name> /etc/<agent-name>/config.yaml
chmod 640 /etc/<agent-name>/config.yaml
```

---

## 6. Register the service with systemd

Assumes the agent host has systemd (every platform guide produces a host with systemd). If you're on a stripped-down container where systemd isn't available — e.g. a minimal Docker image — your platform guide should document the equivalent (supervisor, s6, the container's `CMD`).

```ini
# /etc/systemd/system/<agent-name>.service
[Unit]
Description=Hermes <agent-name> agent
After=network-online.target
Wants=network-online.target

[Service]
Type=simple
User=<agent-name>
Group=<agent-name>
ExecStart=/usr/local/bin/<agent-name> --config /etc/<agent-name>/config.yaml
Restart=on-failure
RestartSec=5s

# Hardening — keep these unless the agent requires otherwise
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
PrivateTmp=true
ReadWritePaths=/var/lib/<agent-name> /var/log/<agent-name>

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
systemctl daemon-reload
systemctl enable --now <agent-name>.service
systemctl status <agent-name>.service
```

---

## 7. First-run verification

Sanity checks that the agent is actually up and serving its intended skill:

```bash
# service is active and running
systemctl is-active <agent-name>.service

# port is listening (if HTTP-based)
ss -tlnp | grep <port>

# smoke test the actual skill — replace with whatever calls a real entry point
curl -sf http://localhost:<port>/healthz && echo " OK"
```

If any of the above fails, jump to [`runbook.md`](runbook.md) — the *Troubleshooting* section there should cover the most common first-run failures.

---

## 8. Expose to the network (if needed)

If the agent is intended to be reached from other machines (not just from inside the host itself):

1. **Confirm `ufw` (if enabled) allows the port from the appropriate source range:**
   ```bash
   ufw allow from 192.168.1.0/24 to any port <port> proto tcp
   ```
   *(Replace `192.168.1.0/24` with your actual LAN range, or use your VPN's range for off-LAN access.)*
2. **Confirm the agent binds to `0.0.0.0`** (or the host's LAN IP), not `127.0.0.1` only.
3. **Confirm the platform allows ingress** to the port. This is the most platform-specific step:
   - **Proxmox+LXC:** firewall is typically off at the bridge; UFW inside the CT is the control point. See the Proxmox guide §8.
   - **Docker:** publish the port at `docker run` time (`-p <host>:<container>`) or via Compose.
   - **Cloud VMs:** open the port in the provider's security group / firewall rule.
4. **Test from another machine:**
   ```bash
   # from your workstation, not from inside the host
   curl -sf http://<host-ip>:<port>/healthz
   ```

---

## 9. Snapshot the working state

Once the agent is verified working end-to-end, take a platform-appropriate snapshot so you have a known-good restore point. The mechanism depends on the platform:

- **Proxmox+LXC:** `pct snapshot <ct-id> initial-install --description "Clean install of <agent-name>"` (on the Proxmox host, not inside the CT). For replicating to many instances, see the [Proxmox guide §12.4 Snapshot + clone](../../infrastructure/proxmox-lxc/01-proxmox-debian13-lxc-setup.md#124-snapshot--clone-golden-template-workflow).
- **Docker:** `docker commit <container> hermes/<agent-name>:initial` (creates a tagged image you can re-instantiate).
- **Cloud VMs:** take a provider-native image / AMI / snapshot.
- **Bare metal:** filesystem-level snapshot if you're on ZFS/Btrfs; otherwise a config-management backup is the practical equivalent.

If this agent is one you expect to deploy multiple instances of, the platform guide for your environment documents the clone-from-snapshot workflow.

---

## What's next

- **Day-2 operations** — [`runbook.md`](runbook.md)
- **Cloning this agent for additional instances** — see the snapshot/clone section in your platform guide.
- **Promoting this to a shared concern** — if multiple agents end up duplicating any of the steps above, consider moving them into [`../../infrastructure/`](../../infrastructure/) (if platform-level) or into a shared helper script.
