# Hermes Agents

A documentation and operations repository for designing, deploying, and operating a fleet of **Hermes agents** — purpose-built AI agents, each with a specialized skill set — running on whatever platform fits your environment.

This repo is the source of truth for *how* to stand the platform up, *how* to add new agent types, and *how* to operate them day-to-day. It is deliberately documentation-first: the manual procedures here are the contract that any future automation (Terraform, Ansible, platform-specific API scripts) will encode.

**Platform-agnostic by design.** Agent setup procedures reference "the agent host" rather than a specific hypervisor or container runtime. Choose whichever platform fits — see [`infrastructure/`](infrastructure/) for the available platform guides.

---

## Why this exists

Hermes agents are small, focused services — each one carries a specific skill set (e.g. document analysis, system monitoring, code review, research) and is reachable over SSH on the local network (or VPN, if you've gone cloud). Running them as a fleet — whatever the underlying platform — gives us:

- **Isolation per agent** (or per agent group), without dragging a workstation OS into every dependency conflict.
- **Cheap experimentation** — spin up a new agent host, install a new skill, throw it away if it doesn't pan out.
- **Local-only or controlled-egress execution** for workloads where data needs to stay on-premise.
- **Replicable, snapshottable deployments** so a battle-tested agent can be cloned identically — the mechanism is platform-specific (Proxmox snapshots, Docker images, cloud AMIs) but the pattern is universal.

This repo captures the patterns we've converged on so a new agent can be stood up in minutes instead of re-derived each time, regardless of where it ends up running.

---

## Architecture at a glance

The diagram below shows the **default reference deployment**: a local-network Proxmox VE 9.1.1 host with multiple LXC containers, each one an agent host. Other deployment shapes (Docker on a Linux server, cloud VMs, bare-metal Linux) are supported via alternative platform guides under [`infrastructure/`](infrastructure/) — the agent-side patterns are the same.

```mermaid
flowchart TB
    subgraph host["Example: Proxmox VE 9.1.1 Host (Debian 13.2, kernel 6.17.2, LXC 6.0.5)"]
        direction LR
        ct1["Agent host<br/>(LXC CT)<br/>agent-01 / skill A"]
        ct2["Agent host<br/>(LXC CT)<br/>agent-02 / skill B"]
        ct3["Agent host<br/>(LXC CT)<br/>shared / skills C + D"]
    end
    lan(("LAN<br/>SSH :22"))
    workstation["Workstation<br/>/ caller"]

    ct1 --- lan
    ct2 --- lan
    ct3 --- lan
    lan --- workstation
```

Regardless of platform, the contract is the same: every agent lives on an **agent host** (a container, VM, or bare-metal box — pick your poison) reachable over SSH. The host satisfies a small set of requirements documented in [`infrastructure/README.md`](infrastructure/README.md); the platform-specific guide shows you one way to build a host that meets those requirements.

---

## Repository structure

```
Hermes-Agents/
├── README.md                                       # this file
├── infrastructure/                                 # how to build an agent host (per platform)
│   ├── README.md                                   # platform-guide index + host requirements
│   ├── proxmox-lxc/                                # validated platform guide (Style 1)
│   │   └── 01-proxmox-debian13-lxc-setup.md
│   ├── docker/                                     # validated platform guide (Style 2)
│   │   └── 01-docker-engine-setup.md
│   └── cloud-vm/                                   # planned (Style 1)
└── agents/                                         # one directory per agent type
    ├── README.md                                   # agent conventions + index
    └── example-agent/                              # template for new agents
        ├── README.md                               # what this agent does, its skills, prereqs
        ├── setup.md                                # install + configure walkthrough
        └── runbook.md                              # day-2 operations
```

**Where to start as a reader:**

1. **First time on this repo?** Read this file end-to-end, then [`infrastructure/README.md`](infrastructure/README.md) to pick a platform and stand up your first agent host.
2. **Standing up a specific agent?** Go to [`agents/<agent-name>/`](agents/) and follow that directory's `setup.md`. It will point first-timers to the platform-guide index so you don't get stuck.
3. **Operating an existing agent?** Same directory, but read `runbook.md`.

---

## Quick start

1. **Pick a platform** for your agent host. See [`infrastructure/README.md`](infrastructure/README.md) for the available guides and a short decision rubric. Currently validated: **Proxmox VE + LXC** (Style 1 — SSH-able host) and **Docker Engine + Compose** (Style 2 — one agent per container). Planned: cloud VMs, Docker Swarm, Kubernetes.
2. **Build one agent host** by following the platform guide end-to-end. When you finish, `ssh root@<host-ip>` should land you inside.
3. **Pick an agent.** Browse [`agents/`](agents/), pick or create one, and follow its `setup.md`. The agent setup doc starts with a first-time-reader callout that points back to step 1 if you skipped it.
4. **Verify.** Run the smoke test at the end of the agent's `setup.md`.
5. **Iterate.** Snapshot/clone the working host (mechanism is platform-specific — see the platform guide) for the next agent.

---

## Host-to-agent model — hybrid (when to use which)

Independent of which platform you pick, you face the same question per agent: does this agent get its **own** host, or does it **share** one with other agents? This repo supports both patterns, and each agent declares which it uses at the top of its `setup.md`. Neither is universally correct — pick deliberately per agent.

### Pattern A — Dedicated host per agent

One agent host (LXC CT, Docker container, VM, bare-metal box) runs exactly one Hermes agent.

**Use this when:**

- The agent is **production-grade** or part of a critical workflow — you want maximum blast-radius isolation.
- The agent has **distinct runtime needs** from other agents (Python 3.13 vs. Node 22 vs. a JVM; or different OS package versions).
- The agent needs **platform-specific privileges** the others don't (e.g. on Proxmox+LXC: `nesting=1` because the agent runs Docker internally — see §12.1 of the Proxmox+LXC guide).
- You want to **snapshot, clone, migrate, or back up** this agent independently of the others.
- Security/compliance posture requires per-agent process/UID isolation.

**Tradeoffs:**

- Higher resource floor — every host carries an OS baseline even before the agent runs (a few hundred MiB RAM idle for a Linux container; more for a VM).
- More IPs/hostnames to track in your inventory.
- N times the `apt upgrade` work unless you script it.

### Pattern B — Shared host for multiple agents

One agent host runs many Hermes agents as separate processes or systemd services.

**Use this when:**

- The agents have **identical or near-identical dependencies** (same interpreter, same libraries, same OS packages).
- Workloads are **light** — each agent's footprint is tiny and the overhead of N hosts is wasteful.
- Agents **legitimately share state** — a common model cache, a local SQLite store, a shared embeddings index — and bind-mounting that into N hosts is more friction than colocating.
- You're in a **development or experimentation** phase where iteration speed matters more than isolation.
- Your platform is **resource-constrained** (a single Proxmox host with little RAM, a small cloud VM, etc.) and you can't afford N host baselines.

**Tradeoffs:**

- Weaker isolation: one agent's memory leak, CPU spike, or crash can affect its neighbors.
- Shared OS state — upgrading a dependency for one agent upgrades it for all. Can be a feature or a footgun.
- Cannot snapshot or migrate one agent without taking its neighbors with it.
- Per-agent resource limits require cgroup/systemd-slice configuration *inside* the host instead of just sizing the host itself.

### Decision shortcut

| Question | If yes, lean toward |
|---|---|
| Is this agent in production or customer-facing? | Dedicated (A) |
| Do I need to snapshot/clone/migrate this agent alone? | Dedicated (A) |
| Does this agent need platform privileges (e.g. nesting, GPU access) the others don't? | Dedicated (A) |
| Are all my agents Python-only, sharing the same model cache? | Shared (B) |
| Am I prototyping and will redo this in a week? | Shared (B) |
| Is the underlying platform already resource-constrained? | Shared (B), at least initially |

When in doubt, **start with Dedicated (A)**. Collapsing two hosts into one later is easier than splitting one host's tangled service tree into two.

---

## How to add a new agent type

1. **Copy the template.** Duplicate [`agents/example-agent/`](agents/example-agent/) to `agents/<your-agent-name>/`. Naming convention: lowercase, hyphenated, descriptive (e.g. `log-analyzer`, `pdf-summarizer`, `home-automation`).
2. **Edit `README.md`** in the new directory — agent purpose, skills it provides, who calls it, prereqs beyond the agent-host baseline.
3. **Edit `setup.md`** — replace the template steps with the agent-specific install and configuration walkthrough. Keep the platform-guide reference callout at the top (first-time readers need it).
4. **Declare the host model** at the top of `setup.md` — dedicated host or shared host — and justify it in one sentence.
5. **Edit `runbook.md`** — known failure modes, health checks, restart procedures, log locations.
6. **Update [`agents/README.md`](agents/README.md)** — add an entry to the agent index.

If you find yourself doing repetitive work across agents (e.g. every agent installs the same base Python toolchain), consider factoring it out — into [`infrastructure/`](infrastructure/) if the concern is platform-level, or into a shared helper if it's agent-level.

---

## Adding a new platform guide

If you want to deploy Hermes agents on a platform that doesn't yet have a guide:

1. **Create `infrastructure/<platform-name>/`** following the existing convention. Use lowercase-hyphenated naming (e.g. `docker`, `cloud-vm`, `bare-metal`, `aws-ec2`).
2. **Write the platform's `setup.md`** so that a reader who follows it end-to-end produces an agent host satisfying the requirements in [`infrastructure/README.md`](infrastructure/README.md).
3. **Add a row** to the *Available platform guides* table in `infrastructure/README.md`.
4. **No agent docs need to change** — they reference the platform index, not specific guides. That's the point of the abstraction.
5. **Update the host-requirements section** in `infrastructure/README.md` if the new guide exposes any portability constraint the first guide didn't surface. (Two concrete platforms are what reveals where the abstraction actually lives.)

---

## Versioning assumptions

This repo aims to stay platform-agnostic, so version pins live in the **per-platform guide** rather than here. The Proxmox+LXC guide is currently validated against Proxmox VE 9.1.1 / Debian 13.2 / LXC 6.0.5 — see [`infrastructure/proxmox-lxc/01-proxmox-debian13-lxc-setup.md`](infrastructure/proxmox-lxc/01-proxmox-debian13-lxc-setup.md) for the full version footer. Future platform guides will pin their own versions the same way.

If your environment differs significantly from a platform guide's validated versions, expect to translate some UI/CLI specifics. The high-level architecture and per-agent patterns still apply.

---

## Conventions

- **Hostnames** follow one of two patterns, chosen per host based on the [host-to-agent model](#host-to-agent-model--hybrid-when-to-use-which) decision — pick before you create the host, not after:
    - **Pattern A — Dedicated host per agent:** `hermes-<role>-<nn>` (e.g. `hermes-worker-01`). The `<role>` names the single agent the host carries; `-<nn>` enumerates instances of that role and may be dropped when there's only one (`hermes-orchestrator`).
    - **Pattern B — Shared multi-agent host:** `hermes-multi-agent` (e.g. `hermes-multi-agent-01` if you ever stand up more than one). No `<role>` — the agents on this host are listed *inside* (e.g. `systemctl list-units 'hermes-*'`), not encoded in the hostname.
    - The convention is the same regardless of underlying platform; only the *type* of thing being named differs (a container ID, a VM name, a DNS A record).
- **Stable network identity** for every agent — static IP, DHCP reservation, or stable DNS. DHCP-on-the-fly is for one-off testing only.
- **SSH key auth** primary, **strong root password** as fallback. Never disable password auth without confirming you have an alternate recovery path (the Proxmox host console, the cloud provider's serial console, a physical keyboard, etc.).
- **Markdown** for every doc. No proprietary formats. ASCII tables and code fences only.
- **Per-platform specifics** (CT ID blocks on Proxmox, AMI naming on AWS, tags on cloud VMs) live in the platform guide, not in the root README.

---

## Contributing

This repo is the operational record for the fleet. When you make a change to a procedure:

1. Update the doc in the same commit as the procedural change.
2. Note the platform and runtime versions the doc was last validated against (see the footer of the Proxmox+LXC guide as a model).
3. If a step is genuinely platform-specific, put it in the platform guide, not in an agent doc.
4. If a step in the doc would only work in this specific environment and would mislead someone forking the repo, mark it `> **Local note:** …` so it's clearly identifiable as non-portable.
