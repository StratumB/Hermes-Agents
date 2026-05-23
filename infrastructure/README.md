# Infrastructure

Platform-level setup that gives you an environment where one or more Hermes agents will run. Every agent in `../agents/` assumes that environment already exists; this directory is how you build it.

This repo is deliberately *platform-agnostic*: agent setup procedures reference "the agent host" (or more loosely, "the environment where the agent runs") rather than any specific hypervisor or container runtime. This directory holds one subdirectory per supported platform — pick whichever fits.

---

## Two host styles, one repo

Now that we have two concrete platform guides, the abstraction has clarified: there are **two distinct host styles**, and an agent's `setup.md` flexes depending on which one you picked. Both satisfy the same operational goals (agents run, can be reached, can be operated, can be replaced); the mechanisms differ.

### Style 1 — SSH-able host (system container / VM / bare metal)

The unit of deployment is a small Linux box you can SSH into. It runs systemd, has a stable IP, and holds the agent as a long-running service. Multiple agents on one host or one agent per host — your choice (see the [root README's host-to-agent model](../README.md#host-to-agent-model--hybrid-when-to-use-which)).

**Fits:** Proxmox+LXC, KVM/libvirt VMs, cloud VMs, bare-metal Linux servers.

**Agent setup style:** SSH in, `apt install`, `useradd`, install agent, register systemd unit, `systemctl enable --now`. Per-agent `setup.md` template's §§ 1–9 walk this directly.

### Style 2 — Application container (Docker, idiomatic)

The unit of deployment is a Docker container whose PID 1 is the agent process. There's no sshd, no systemd, no Debian login inside the container. The **Docker host** (the Linux machine running Docker Engine) provides the platform; each agent is a tenant.

**Fits:** Docker Engine on Linux, Docker Desktop on dev workstations, and (eventually) Docker Swarm or Kubernetes for orchestrated graduation.

**Agent setup style:** A `Dockerfile` does what the SSH-able style does at runtime — `apt install`, `useradd`, install agent — but at *build time*. A compose service stanza configures the runtime. The per-agent `setup.md` template needs a Style 2 section (not yet written — flagged as outstanding work); for now, follow the patterns shown in [`docker/01-docker-engine-setup.md`](docker/01-docker-engine-setup.md) §7.

### Picking a style

| You want… | Style |
|---|---|
| To SSH into each agent host for operational consistency with other Linux services | Style 1 |
| The smallest, most idiomatic container per agent — Docker's grain | Style 2 |
| Strong per-agent isolation on a hypervisor you already run | Style 1 (Proxmox+LXC) |
| A dev environment on your laptop | Style 2 (Docker Desktop) |
| To eventually graduate to Kubernetes or Docker Swarm | Style 2 |
| Operational simplicity with familiar Linux tooling | Style 1 |

The choice is per-fleet, not per-agent. Within one fleet, all agents on one Docker host follow Style 2; all agents on one Proxmox cluster follow Style 1. Don't mix styles inside a single platform deployment — the operational tooling assumes one style at a time.

---

## What an agent host needs to provide

The contract — phrased so both styles satisfy it.

| Requirement | Style 1 (SSH-able host) | Style 2 (application container) |
|---|---|---|
| **Linux userland the agent expects** | Debian 13 (Trixie) inside the host | Base image (`debian:13-slim`, `python:3.13-slim`, etc.) inside the container |
| **Operator access** | SSH on port 22 with key auth | `docker exec -it <container>` from the Docker host |
| **Outbound internet** (during install / at runtime as needed) | Direct from the host | From the container, via Docker bridge → host |
| **Process supervision** | `systemd` inside the host | Docker daemon (restart policies, healthchecks) |
| **Reachable by callers** | Static IP or stable DNS for the host | Compose service name on the fleet network; published host port for LAN access |
| **Sized to the agent's resource profile** | CPU/RAM/disk limits on the host (CT memory, VM size, hardware) | `deploy.resources.limits` in the compose service |
| **Replaceable** | Snapshot/clone the host | Rebuild the image / `docker compose up -d` |

When you write a new platform guide, the guide is correct if a reader can follow it end-to-end and produce something that satisfies each row — whichever style applies.

---

## Available platform guides

| Platform | Directory | Style | Status | When to pick this |
|---|---|---|---|---|
| **Proxmox VE + LXC** | [`proxmox-lxc/`](proxmox-lxc/) | Style 1 | Validated | You have a local Proxmox VE host on the LAN and want lightweight containers with strong isolation between agents. The default choice for an on-premise fleet. |
| **Docker Engine + Compose** | [`docker/`](docker/) | Style 2 | Validated | You want idiomatic single-process containers, either on a Linux server hosting a multi-agent fleet or on a developer workstation. Forward path to Swarm/k8s when you outgrow one host. |
| **Cloud VMs** | *(planned)* | Style 1 | Not yet written | You need agents reachable off-LAN, want managed compute, or are running a workload that's a poor fit for local hardware. Will cover AWS EC2 / GCP Compute Engine / Azure VMs / DigitalOcean droplets. |
| **Docker Swarm** | *(future)* | Style 2 | Not yet written | Multi-host Docker fleet. Same compose syntax, extended across nodes. The graduation path from the single-host Docker guide. |
| **Kubernetes** | *(future)* | Style 2 | Not yet written | Declarative multi-host orchestration with autoscaling, HA, and rolling deploys. Significant complexity step up from Compose/Swarm. |

*(Add a row per new platform guide as it's written. Existing agent docs do not need to be updated when a new platform is added — they reference this index, not specific guides.)*

---

## How a reader uses this directory

1. **Decide which platform fits your environment** — usually obvious from what hardware/accounts you have available, or from the style table above.
2. **Open the platform's directory** and follow its setup procedure end-to-end. Every platform guide produces an environment that satisfies the host-requirements contract above.
3. **Return to [`../agents/`](../agents/)** and follow your chosen agent's `setup.md`. The agent's setup doc detects which style you're on (Style 1 default; Style 2 if the agent declares a Dockerfile) and walks the right procedure.

---

## Future shape

As the platform grows, expect this directory to host more than markdown:

- **`*.md`** — step-by-step procedures, the source of truth (today).
- *(future)* **`ansible/`** — Ansible playbooks that automate the manual procedures. One role per Style 1 platform (Proxmox CT provisioning, cloud VM provisioning); Style 2 platforms are largely "build a Dockerfile + compose file" which is already declarative.
- *(future)* **`terraform/`** — IaC modules for cloud platforms (provisioning the host itself, not configuring agents inside it).
- *(future)* **`scripts/`** — helper scripts for one-off platform tasks (bulk CT creation on Proxmox, fleet-wide compose redeploys on Docker, etc.).

When automation is added, the matching manual procedure stays — it remains the human-readable spec, and the automation must agree with it.

---

## Numbering convention within a platform directory

Docs inside each `infrastructure/<platform>/` subdir are prefixed `NN-` to imply reading order:

- `01–09` — required for first-time platform setup.
- `10–19` — recommended hardening and reliability layers.
- `20+` — optional and advanced.

If you add a doc and you're not sure where it fits, drop it at `99-` and bring it up for discussion before renu