# Setting up a Docker Engine Host for Hermes Agents

> Anyone standing up a Linux host (or a developer workstation) to run a fleet of Hermes agents as **Docker containers**, each container hosting one agent (this is "Style 2" in the [infrastructure README](../README.md#two-host-styles-one-repo) — one agent per container, the idiomatic Docker model).
> **Reading mode:** Prescriptive walkthrough for first-time setup of the Docker platform. The result is a single Docker host running an empty `compose.yaml` ready to grow as you add agents. Per-agent install procedures live in each agent's `setup.md` and reference back to this guide for the platform-level conventions.
> **Versions assumed:** Docker Engine 29.x with the Compose v2 plugin (v2.40+), on Debian 13.2 "Trixie" or Ubuntu 24.04 LTS. Docker Desktop track is included for development workstations on macOS or Windows.

---

## A note before you start: how Docker differs from the LXC platform

If you've already read the [Proxmox+LXC guide](../proxmox-lxc/01-proxmox-debian13-lxc-setup.md), the mental model is **different here** — don't expect a one-to-one translation. Important departures:

- **An agent host is a Docker container, not an SSH-able VM.** You do not `ssh root@agent-01`. You `docker exec -it agent-01 bash` from the Docker host. Most operations happen from *the Docker host's shell*, not from inside the container.
- **The container's PID 1 is the agent itself**, not systemd. Docker is the supervisor. If the agent crashes, Docker restarts the container per its restart policy.
- **Agent install happens at image build time (in a Dockerfile)**, not at runtime over SSH. This shifts where the work in an agent's `setup.md` lives: build-time steps become Dockerfile contents, runtime config becomes a compose service stanza.
- **One Docker host hosts many agents.** In the LXC world, the Proxmox host runs many LXC CTs and each CT is an agent host. In the Docker world, the Linux server (or dev workstation) running Docker Engine *is* the platform — the agents are tenants on it.

These are not deficiencies of one or the other; they're the cost of picking Docker. If sshd-able-per-agent hosts are a hard requirement (e.g. for an external operations tool that expects to SSH in), reconsider whether Docker is the right platform — see the [Style 1 vs Style 2 comparison](../README.md#two-host-styles-one-repo) in the infrastructure README for the SSH-able alternatives.

---

## Contents

0. [Prerequisites](#0-prerequisites) — what to have ready before installing Docker.
1. [Pick your installation target](#1-pick-your-installation-target) — Linux server vs developer workstation.
2. [Install Docker Engine on Debian / Ubuntu](#2-install-docker-engine-on-debian--ubuntu) — primary track for server fleets.
3. [Install Docker Desktop](#3-install-docker-desktop) — alternate track for dev workstations. **Already on Linux with Docker Engine?** Skip to [§4](#4-post-install-verification).
4. [Post-install verification](#4-post-install-verification)
5. [Host networking conventions](#5-host-networking-conventions)
6. [Compose project structure](#6-compose-project-structure)
7. [How agents map onto this platform](#7-how-agents-map-onto-this-platform)
8. [First-run verification with the fleet](#8-first-run-verification-with-the-fleet)
9. [Day-2 operations](#9-day-2-operations)
10. [Forward: graduating to Swarm or Kubernetes](#10-forward-graduating-to-swarm-or-kubernetes)
11. [Reference: where things live + CLI cheatsheet](#11-reference-where-things-live--cli-cheatsheet)

---

## 0. Prerequisites

Have these in hand before starting.

1. **A target machine.** Either:
   - A Linux server (Debian 13 / Ubuntu 24.04 / similar Debian-family distro). Sized for your expected fleet — each agent's `README.md` declares a resource profile; add them up plus 1–2 GiB headroom for Docker itself and a generous swap.
   - **Or** a developer workstation (macOS, Windows 11, Linux) for the dev-environment track.
2. **Sudo / root access** on the target.
3. **A stable network identity for the Linux server case** — static IP or DHCP reservation, plus a DNS name if you want one. Workstations don't need this.
4. **Docker Desktop license awareness, if applicable.** Docker Desktop is free for personal use and for organizations with **fewer than 250 employees AND less than US$10M annual revenue**. If you're standing this up inside a larger org, your dev workstation needs a paid Docker subscription — or you can install Docker Engine directly on a Linux dev environment (WSL2 on Windows, Lima on macOS) and skip Docker Desktop entirely.
5. **Outbound HTTPS access** during install (Docker repo, image pulls).
6. **An empty directory** on the host where the compose project will live. The guide uses `/opt/hermes/` as the convention; adapt if your filesystem layout differs.

---

## 1. Pick your installation target

| Use case | Track to follow |
|---|---|
| Production-ish single-server fleet (one Linux box hosts many agents) | §2 (Docker Engine on Debian/Ubuntu) |
| Dev environment on Linux | §2 (Docker Engine on Debian/Ubuntu) — same as production |
| Dev environment on macOS or Windows | §3 (Docker Desktop), with the licensing caveat above |
| Headed for orchestration (Swarm, k8s) eventually | §2 now, see §10 for the graduation path |

The rest of the guide is written against the §2 track. Where the §3 (Docker Desktop) track diverges, callouts note it.

---

## 2. Install Docker Engine on Debian / Ubuntu

> **Already have Docker Engine 29.x or newer installed and `docker compose version` returns v2.x?** Skip to [§4](#4-post-install-verification).

The distro-shipped `docker.io` package is older than Docker's own current release. Use Docker's official APT repository instead — it's well-maintained and the right call for a host that will be the Hermes platform.

### 2.1 Remove any prior Docker installs

```bash
# Remove the distro-shipped packages if present
for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do
    sudo apt-get remove -y "$pkg" 2>/dev/null || true
done
```

### 2.2 Add Docker's official APT repository

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg

sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg \
    -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# For Ubuntu, replace 'debian' with 'ubuntu' in the URL and the lsb_release codename below.
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/debian \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
```

### 2.3 Install Docker Engine + the Compose plugin

```bash
sudo apt-get install -y \
    docker-ce \
    docker-ce-cli \
    containerd.io \
    docker-buildx-plugin \
    docker-compose-plugin
```

This installs five things, in plain English:

- **`docker-ce`** — the Docker daemon (`dockerd`) that actually runs containers.
- **`docker-ce-cli`** — the `docker` command-line client.
- **`containerd.io`** — the lower-level container runtime Docker delegates to.
- **`docker-buildx-plugin`** — the modern image-build tool (needed for multi-arch builds and modern Dockerfile syntax).
- **`docker-compose-plugin`** — the Compose v2 plugin, invoked as `docker compose` (with a space). Do not install the legacy `docker-compose` binary; it's deprecated.

### 2.4 Add your user to the `docker` group

Without this, every `docker` invocation needs `sudo`. With it, your user can run Docker commands directly. Note that this is effectively root-equivalent on the host — anyone in the `docker` group can mount the host filesystem from a container.

```bash
sudo usermod -aG docker "$USER"
# Log out and back in (or run `newgrp docker`) for the group change to take effect
```

If you'd rather not grant docker-group membership, consider **rootless Docker** (covered briefly in §9.4). Rootless is the right call when this Linux host is shared with users who shouldn't have root-equivalent access.

### 2.5 Enable and start the Docker daemon

```bash
sudo systemctl enable --now docker.service
sudo systemctl status docker.service --no-pager
```

Daemon should be `active (running)`.

---

## 3. Install Docker Desktop

> **Track for developer workstations on macOS or Windows.** Linux dev workstations should follow §2 — Docker Engine runs natively on Linux and is lighter than Docker Desktop's VM-backed approach.

Re-read the [licensing note in §0](#0-prerequisites) before installing in a workplace context.

### 3.1 macOS

Download from [docs.docker.com/desktop/install/mac-install](https://docs.docker.com/desktop/install/mac-install/). Apple Silicon (M-series) and Intel Macs both supported; pick the correct DMG. After install, launch Docker Desktop once to complete first-run setup; it'll provision a small Linux VM transparently.

### 3.2 Windows 11

Download from [docs.docker.com/desktop/install/windows-install](https://docs.docker.com/desktop/install/windows-install/). Docker Desktop on Windows uses the **WSL2 backend** by default — make sure WSL2 is installed (`wsl --install` from an admin PowerShell if not). Choose the WSL2 backend during the Docker Desktop installer, not Hyper-V.

### 3.3 Verify

In any terminal:

```bash
docker version
docker compose version
docker run --rm hello-world
```

`hello-world` should pull, run, print its message, and exit. If it doesn't, Docker Desktop isn't fully started yet — wait for the whale icon to stop animating.

---

## 4. Post-install verification

Same on Linux and Desktop. Run from your workstation/server shell:

```bash
docker version
docker compose version          # MUST be v2.x, not v1
docker info | grep -E 'Server Version|Storage Driver|Logging Driver|Cgroup'
docker run --rm hello-world
docker run --rm alpine:3 sh -c 'apk add --no-cache curl >/dev/null && curl -sf https://example.com >/dev/null && echo "Network OK"'
```

Specifically check:

- `docker version` shows Server version 29.x or newer.
- `docker compose version` shows v2.x. If you see `Command 'docker-compose' not found` and try `docker-compose` (with a dash), you've got the legacy v1 binary that's been deprecated. Stop and install the plugin per §2.3.
- The Cgroup driver in `docker info` should be `systemd` on a standard Linux install. Other values work but indicate a non-default setup worth knowing about.
- `hello-world` exits cleanly.
- The Alpine probe confirms outbound network from a container works (some corporate firewalls block egress from container networks by default).

---

## 5. Host networking conventions

Hermes agents communicate with callers (and sometimes each other) over the LAN. Docker's default networking is fine for a single container, but a multi-agent fleet benefits from explicit conventions.

### 5.1 Create a dedicated bridge network for the fleet

```bash
docker network create \
    --driver bridge \
    --subnet 172.30.0.0/16 \
    --opt com.docker.network.bridge.name=hermes-br0 \
    hermes-net
```

What this does, plainly:

- **`--driver bridge`** — standard Docker bridge networking. Each container gets a private IP in the subnet; Docker NATs traffic to the host's interfaces.
- **`--subnet 172.30.0.0/16`** — explicit, predictable subnet. Picking a fixed range prevents Docker from auto-assigning something that conflicts with your LAN (Docker defaults to `172.17.0.0/16` for the default bridge; using a different range for the fleet keeps the namespaces separate).
- **`--opt com.docker.network.bridge.name=hermes-br0`** — names the kernel bridge interface `hermes-br0` so `ip link` and `iptables` output is grep-able instead of opaque `br-deadbeef`.

Every agent in the fleet attaches to `hermes-net`. They reach each other by service name (e.g. `http://log-analyzer:8080` from inside `summarizer`) thanks to Docker's embedded DNS.

### 5.2 Publish ports to the LAN selectively

By default, a container's ports are reachable only from the Docker host itself. To expose a port to the LAN, publish it in the compose service stanza:

```yaml
services:
  log-analyzer:
    ports:
      - "192.168.1.50:8080:8080"   # bind to a specific host IP for LAN visibility
```

The `host-ip:host-port:container-port` form is preferable to bare `"8080:8080"` because the latter binds to `0.0.0.0` and exposes the port on every interface, including a VPN you may not have intended.

For agent-to-agent traffic that stays inside the Docker host, don't publish — let them talk over `hermes-net` by service name. Less attack surface and less firewall headache.

### 5.3 Host firewall awareness

Docker manipulates `iptables` directly. If you run `ufw` or `firewalld` on the host, **be aware** that Docker's port publishing bypasses ufw's rules — published ports are reachable even if `ufw` claims to be denying them. Solutions:

- **Use the `host-ip` binding form** (§5.2) to limit which interface a port is published on.
- **Or** consult Docker's [`/etc/docker/daemon.json` `iptables: false`](https://docs.docker.com/network/packet-filtering-firewalls/) option to disable Docker's iptables manipulation and write your own rules.

This is a well-documented surprise, not a bug. Worth knowing before you assume `ufw deny` does what it implies.

---

## 6. Compose project structure

The Hermes fleet on a Docker host is a single Docker Compose project. One `compose.yaml` per host, one service per agent.

### 6.1 Directory layout

```
/opt/hermes/
├── compose.yaml                 # the fleet definition
├── .env                         # host-level secrets / environment, NOT committed
├── .env.example                 # template for .env, committed
└── agents/
    ├── log-analyzer/
    │   ├── Dockerfile
    │   ├── src/                 # or however the agent's source is laid out
    │   └── config/              # agent-specific config files (mounted into container)
    └── pdf-summarizer/
        ├── Dockerfile
        ├── src/
        └── config/
```

This directory belongs in version control. The agent directories under `/opt/hermes/agents/` mirror what lives in the `agents/<name>/` directory of this repo — clone the repo onto the host, symlink or copy the agent-specific subdirs into `/opt/hermes/agents/`, and you have a reproducible deployment.

### 6.2 Permissions

```bash
sudo mkdir -p /opt/hermes
sudo chown -R "$USER":docker /opt/hermes
sudo chmod 750 /opt/hermes
```

`/opt/hermes/.env` will hold secrets — set `chmod 600 .env` after creating it.

### 6.3 Skeleton compose.yaml

This is the empty starting point. Each agent adds a `services:` entry over time.

```yaml
# /opt/hermes/compose.yaml
# Compose v2 — no `version:` field (deprecated since spec v3+, removed in v2.20+)

networks:
  hermes-net:
    external: true                # created in §5.1, not managed by compose

volumes:
  hermes-models:                  # shared model cache across agents; mount where needed
    driver: local

services:
  # Each agent appends a service entry here. See agents/<name>/setup.md for the per-agent block.
```

`external: true` on the network tells compose "I created this outside compose, just attach services to it." That keeps the network alive across `compose down` and lets you manage it independently.

### 6.4 Convention: one shared volume for model caches, per-agent volumes for state

The `hermes-models` named volume above is the convention for **read-mostly shared data** — model weights, embedding indexes, anything that multiple agents legitimately read from the same location. Per-agent state (databases, logs that need to outlive the container) gets its own named volume per agent, declared in the agent's compose service entry. Don't bind-mount host paths unless you have a specific reason — named volumes are easier to back up and migrate.

---

## 7. How agents map onto this platform

This is the shape every agent's `setup.md` produces when deploying to the Docker platform. Per-agent details live in each agent's directory under `agents/<name>/` in this repo; this section describes the *envelope* that's the same for every agent.

### 7.1 Each agent contributes three things

For each agent, you add:

1. **A directory under `/opt/hermes/agents/<agent-name>/`** containing the agent's Dockerfile and source.
2. **A `services:` entry in `/opt/hermes/compose.yaml`** that builds from that Dockerfile and wires it into `hermes-net`.
3. **Any `.env` entries** for secrets specific to that agent (API keys, credentials).

### 7.2 Dockerfile template

The agent's `Dockerfile` is the moral equivalent of the LXC guide's "install base dependencies / create service user / install agent / configure" sections. Build-time, not runtime.

```dockerfile
# /opt/hermes/agents/<agent-name>/Dockerfile
FROM python:3.13-slim    # pick the base image that fits your agent's runtime

# System packages the agent needs at runtime (NOT build tools — strip those)
RUN apt-get update && apt-get install -y --no-install-recommends \
        ca-certificates \
        curl \
    && rm -rf /var/lib/apt/lists/*

# Non-root user for the agent process
RUN useradd --system --create-home --shell /bin/bash --home-dir /var/lib/hermes hermes

WORKDIR /opt/agent
COPY --chown=hermes:hermes src/ ./src/
COPY --chown=hermes:hermes requirements.txt ./

USER hermes
RUN pip install --user --no-cache-dir -r requirements.txt

ENV PATH="/var/lib/hermes/.local/bin:${PATH}"

EXPOSE 8080

# Healthcheck — Compose uses this to mark the container healthy/unhealthy
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
    CMD curl -sf http://localhost:8080/healthz || exit 1

# PID 1 is the agent itself
CMD ["python", "-m", "src.main", "--config", "/etc/agent/config.yaml"]
```

Notes:

- **Multi-stage builds** are a sensible optimization once you have build tools (compilers, package builders) that shouldn't ship in the runtime image. Out of scope for this template; add when needed.
- **Non-root inside the container** is the standard. Don't run as `root` inside the container even though Docker isolates it — defence in depth, and many corporate scanners flag root-as-PID-1 as a finding.
- **`HEALTHCHECK`** lets Compose's `depends_on: condition: service_healthy` wait for the agent to come up before starting dependents. Worth including unless the agent legitimately has no health endpoint.

### 7.3 Compose service entry template

```yaml
# Append to /opt/hermes/compose.yaml under `services:`

services:
  <agent-name>:
    build:
      context: ./agents/<agent-name>
      dockerfile: Dockerfile
    image: hermes/<agent-name>:local
    container_name: hermes-<agent-name>-01
    hostname: hermes-<agent-name>-01
    restart: unless-stopped
    networks:
      - hermes-net
    volumes:
      - ./agents/<agent-name>/config:/etc/agent:ro
      - hermes-models:/var/cache/hermes/models:ro    # only if this agent uses the shared cache
      - <agent-name>-data:/var/lib/hermes/data       # per-agent persistent state
    environment:
      LOG_LEVEL: info
      AGENT_API_KEY: ${<AGENT_NAME>_API_KEY}         # pulled from .env
    ports:
      - "192.168.1.50:8080:8080"                     # only if LAN-reachable; LAN-only agents omit this
    deploy:
      resources:
        limits:
          cpus: '4.0'                                 # matches the agent's resource profile
          memory: 8G
    healthcheck:
      test: ["CMD", "curl", "-sf", "http://localhost:8080/healthz"]
      interval: 30s
      timeout: 5s
      retries: 3

volumes:
  <agent-name>-data:                                 # declared per-agent at the bottom of compose.yaml
```

A few of these defaults are worth understanding:

- **`restart: unless-stopped`** — Docker restarts the container on failure or daemon restart, but respects an explicit `docker stop`. Sensible default; use `always` only if you want it to restart even after a manual stop (rare).
- **`deploy.resources.limits`** — works under Compose for standalone Docker too (the `deploy` key isn't just for Swarm despite the name). Hard caps prevent one agent from eating the host.
- **`container_name`** and **`hostname`** — explicit names rather than Compose's auto-generated `<project>_<service>_1` pattern. Easier to grep, easier to refer to in logs and ops scripts.

### 7.4 Bring the agent up

```bash
cd /opt/hermes
docker compose up -d --build <agent-name>      # build image + start one service
docker compose ps                              # confirm the service is up and healthy
docker compose logs -f <agent-name>            # tail logs
```

For the whole fleet: `docker compose up -d --build`.

---

## 8. First-run verification with the fleet

After standing up an agent per §7:

```bash
# From the Docker host
docker compose ps
# expect STATUS column to show 'Up <duration> (healthy)' for each service

docker compose exec <agent-name> curl -sf http://localhost:8080/healthz
# expect HTTP 200

# From another machine on the LAN (assuming the agent published a port per §5.2)
curl -sf http://<docker-host-lan-ip>:8080/healthz
```

If health is failing:

```bash
docker compose logs --tail 200 <agent-name>           # startup errors
docker compose exec <agent-name> ps aux               # is the agent process actually running as PID 1?
docker compose exec <agent-name> ss -tlnp             # is it listening on the expected port?
docker inspect hermes-<agent-name>-01 | jq .State     # exit code, restart count, last health probe
```

---

## 9. Day-2 operations

### 9.1 Common lifecycle commands

```bash
cd /opt/hermes

# Status across the fleet
docker compose ps
docker compose top

# Restart one agent
docker compose restart <agent-name>

# Stop and remove one agent (preserves volumes)
docker compose rm -sf <agent-name>

# Stop and remove the entire fleet (preserves volumes)
docker compose down

# Tail logs
docker compose logs -f --tail 100 <agent-name>

# Resource usage live view
docker stats
```

### 9.2 Upgrading an agent's image

When the agent's source changes (new commit, dependency bump):

```bash
cd /opt/hermes

# Take a snapshot of the current working image so we can roll back if needed
docker tag hermes/<agent-name>:local hermes/<agent-name>:pre-upgrade-$(date -I)

# Rebuild and rolling-restart
docker compose build <agent-name>
docker compose up -d --no-deps <agent-name>     # --no-deps avoids restarting the whole stack

# Verify
docker compose ps <agent-name>
docker compose logs --tail 100 <agent-name>
```

To roll back:

```bash
docker tag hermes/<agent-name>:pre-upgrade-<date> hermes/<agent-name>:local
docker compose up -d --no-deps <agent-name>
```

### 9.3 Logging conventions

By default, Docker uses the `json-file` logging driver — logs accumulate on disk under `/var/lib/docker/containers/<container-id>/`. For a long-running fleet, configure log rotation in `/etc/docker/daemon.json`:

```json
{
  "log-driver": "json-file",
  "log-opts": {
    "max-size": "100m",
    "max-file": "5"
  }
}
```

After editing: `sudo systemctl reload docker`. For centralized logging, swap to `journald`, `fluentd`, `loki`, or whatever your aggregator expects — same `daemon.json` knob.

### 9.4 Rootless Docker (optional hardening)

By default the Docker daemon runs as root, and members of the `docker` group are effectively root on the host. For shared hosts or higher-stakes environments, **rootless Docker** runs the daemon as an unprivileged user — significantly reducing the blast radius of a daemon compromise.

Tradeoffs:

- Compose works with rootless Docker, but some networking features differ (port < 1024 needs extra config; some container networking modes unavailable).
- Image build performance is comparable.
- Documented in detail at [docs.docker.com/engine/security/rootless](https://docs.docker.com/engine/security/rootless/).

Worth considering for production single-host fleets. Skip for dev workstations.

### 9.5 Backups

Three things to back up:

1. **The `/opt/hermes/` directory.** Source of truth for the fleet definition; back it up like any source tree (it's in git, but back up the host copy too if it carries `.env` secrets).
2. **Named volumes** with per-agent state (`<agent-name>-data` in the template). Use `docker run --rm -v <agent-name>-data:/data -v $(pwd):/backup alpine tar czf /backup/<agent-name>-data-$(date -I).tar.gz /data` or your backup system's Docker integration.
3. **The `hermes-models` volume** if it took non-trivial time to populate.

The agents themselves are stateless — they can be re-deployed from `compose.yaml` + Dockerfile + source. The data volumes are what you can't lose.

---

## 10. Forward: graduating to Swarm or Kubernetes

This guide produces a **single-host** Docker fleet. When you outgrow it — typically because you need (a) high availability across multiple hosts, (b) horizontal scaling of one agent type, or (c) declarative rollout control — the path forward depends on scope.

### Docker Swarm

Swarm is "Compose, but across multiple hosts." Same `compose.yaml` syntax (with some `deploy:` keys gaining significance), `docker swarm init` on one node, `docker swarm join` on others, `docker stack deploy` instead of `docker compose up`. Low cognitive overhead if you already know Compose. Sensible for fleets of 2–10 hosts.

Forward pointer for a future guide: `infrastructure/docker-swarm/`.

### Kubernetes

A different abstraction altogether — Pods, Deployments, Services, Ingress. Each agent becomes a Deployment + Service. The compose service entries in §7.3 translate (Compose v2 has `docker compose convert` to generate Kubernetes manifests as a starting point, but they need polish). Worth it when you need declarative rollouts, multi-replica HA, autoscaling, or you're already running k8s for other things.

Forward pointer for a future guide: `infrastructure/kubernetes/`.

### Decision rubric

| Situation | Lean toward |
|---|---|
| Fleet outgrowing one host, want minimum new tooling | Swarm |
| Already have k8s in the org, want to use it for Hermes too | Kubernetes |
| Don't yet need multi-host, just larger single host | Stay on this guide, vertical-scale the host |

---

## 11. Reference: where things live + CLI cheatsheet

| Thing | Where |
|---|---|
| Docker daemon config | `/etc/docker/daemon.json` (Linux), Docker Desktop GUI preferences (mac/Win) |
| Docker daemon logs | `journalctl -u docker.service` (Linux) |
| Compose project | `/opt/hermes/` (this guide's convention) |
| Compose file | `/opt/hermes/compose.yaml` |
| Per-agent source + Dockerfile | `/opt/hermes/agents/<agent-name>/` |
| Host-level secrets | `/opt/hermes/.env` (`chmod 600`) |
| Container filesystems (don't edit directly) | `/var/lib/docker/overlay2/...` |
| Volume contents (don't edit directly) | `/var/lib/docker/volumes/<volume-name>/_data/` |
| Container logs (default json-file driver) | `/var/lib/docker/containers/<container-id>/<container-id>-json.log` |

CLI commands to remember:

```bash
# Containers
docker ps                                    # running containers
docker ps -a                                 # all containers including stopped
docker logs -f <container>                   # tail logs
docker exec -it <container> bash             # interactive shell inside

# Compose (run from /opt/hermes/)
docker compose ps                            # services status
docker compose up -d                         # start everything in background
docker compose up -d --build <service>       # rebuild + start one
docker compose down                          # stop and remove (preserves volumes)
docker compose down -v                       # stop, remove, AND wipe volumes (destructive)
docker compose logs -f <service>             # tail logs
docker compose exec <service> <cmd>          # run command in a running service

# Images
docker images                                # local images
docker image prune                           # remove dangling images
docker system prune -af                      # nuke everything not in use (CAREFUL)

# Volumes
docker volume ls
docker volume inspect <volume>

# Networks
docker network ls
docker network inspect hermes-net
```

---

*Doc version: 1.0 — written against Docker Engine 29.x, Compose v2.40+ (spec v5.0.0), Debian 13.2 "Trixie" or Ubuntu 24.04 LTS. Validated May 2026. If your `docker version` or `docker compose version` differs 