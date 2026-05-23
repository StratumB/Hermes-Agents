# Infrastructure

Platform-level setup that gives you an **agent host** — a Linux environment where one or more Hermes agents will run. Every agent in `../agents/` assumes an agent host already exists; this directory is how you build one.

The Hermes Army repo is deliberately *platform-agnostic*: agent setup procedures reference "the agent host" rather than any specific hypervisor or container runtime, and this directory holds one subdirectory per supported platform. Pick whichever fits your environment.

---

## What an agent host needs to provide

These are the loose requirements every platform guide aims to satisfy. They're informal today — they'll become a stricter contract once we have a second concrete platform guide written, because two implementations are what reveals where the abstraction actually lives.

- **Debian 13 (Trixie) or compatible Linux userland.** The agent install procedures assume Debian-family tooling (`apt`, systemd). Other distros are possible but require translating each agent's setup.md.
- **Reachable over SSH on the local network (or VPN).** Port 22, key auth as the primary path. Per-agent docs assume `ssh root@<host>` works before they start.
- **Outbound internet access** during initial install (for `apt update`, package downloads, model fetches). May be restricted after install if your security posture demands it.
- **Working systemd.** Agents are deployed as systemd services per the per-agent `setup.md` template.
- **Sized for the agent.** Each agent's `README.md` declares a *Resource profile* (CPU/RAM/swap/disk). The host must meet or exceed that.
- **Stable network identity.** Either a static IP, a DHCP reservation, or a stable DNS name. Agents that other services call by hostname/IP shouldn't have their address change underneath them.

When you write a new platform guide, that guide is correct if a reader can follow it end-to-end and produce a host that satisfies the above.

---

## Available platform guides

| Platform | Directory | Status | When to pick this |
|---|---|---|---|
| **Proxmox VE + LXC** | [`proxmox-lxc/`](proxmox-lxc/) | Validated | You have a local Proxmox VE host on the LAN and want lightweight containers with strong isolation between agents. The default choice for the Hermes Army's on-premise fleet. |
| **Docker / container runtime** | *(planned)* | Not yet written | You want lightweight containers without running a hypervisor — e.g. a developer workstation or a small Linux server. Will require Docker Engine on a Linux host (or Docker Desktop on macOS/Windows for dev). |
| **Cloud VMs** | *(planned)* | Not yet written | You need agents reachable off-LAN, want managed compute, or are running a workload that's a poor fit for local hardware. Will cover AWS EC2 / GCP Compute Engine / Azure VMs / DigitalOcean droplets. |

*(Add a row per new platform guide as it's written. Existing agent docs do not need to be updated when a new platform is added — they reference this index, not specific guides.)*

---

## How a reader uses this directory

1. **Decide which platform fits your environment** — usually obvious from what hardware/accounts you have available.
2. **Open the platform's directory** and follow its setup procedure. Every platform guide produces a host that satisfies the requirements above.
3. **Return to [`../agents/`](../agents/)** and follow your chosen agent's `setup.md`. From the agent's perspective, you now have an agent host — it doesn't care how you built it.

---

## Future shape

As the platform grows, expect this directory to host more than markdown:

- **`*.md`** — step-by-step procedures, the source of truth (today).
- *(future)* **`ansible/`** — Ansible playbooks that automate the manual procedures, one role per platform.
- *(future)* **`terraform/`** — IaC modules for cloud platforms (provisioning the host itself, not configuring agents inside it).
- *(future)* **`scripts/`** — helper scripts for one-off platform tasks (e.g. bulk CT creation on Proxmox).

When automation is added, the matching manual procedure stays — it remains the human-readable spec, and the automation must agree with it.

---

## Numbering convention within a platform directory

Docs inside each `infrastructure/<platform>/` subdir are prefixed `NN-` to imply reading order:

- `01–09` — required for first-time platform setup.
- `10–19` — recommended hardening and reliability layers.
- `20+` — optional and advanced.

If you add a doc and you're not sure where it fits, drop it at `99-` and bring it up for discussion before renumbering.
