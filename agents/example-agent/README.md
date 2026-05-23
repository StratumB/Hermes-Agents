# example-agent

> **This is a template.** Copy this directory to `agents/<your-agent-name>/` and replace the placeholder content with your agent's specifics. The structure (README + setup + runbook) and the platform-guide reference callout at the top of `setup.md` should stay — everything else is yours to rewrite.

---

## What this agent does

*(One paragraph. What problem does this agent solve? What's the unique skill that makes it worth being its own agent type rather than rolled into a more general one?)*

Example wording to adapt:

> The `example-agent` is a stand-in template demonstrating the required shape of an agent directory in this repository. A real agent here would describe its purpose in one or two sentences — e.g. *"The `log-analyzer` ingests application logs from a configured set of sources, classifies them by severity using a local LLM, and exposes a queryable summary over an HTTP API."*

---

## Skills

*(Bullet list of what this agent can do. Be specific — "summarizes PDFs" is more useful than "handles documents".)*

- *Skill 1 — short verb-led description.*
- *Skill 2 — short verb-led description.*
- *Skill 3 — short verb-led description.*

---

## Who calls this agent

*(How is the agent invoked? CLI? HTTP API? Slack? Scheduled cron inside the agent host? List the entry points.)*

- *Entry point 1 — e.g. HTTP POST to `:8080/analyze`*
- *Entry point 2 — e.g. systemd timer firing nightly at 02:00*

---

## Prerequisites

This agent assumes:

1. **An agent host exists and is reachable over SSH.** Build one using whichever platform guide fits your environment — see [`../../infrastructure/README.md`](../../infrastructure/README.md) for the available guides (Proxmox+LXC is currently validated; Docker and cloud VMs are planned).
2. *(Agent-specific prereqs go here. Examples: an API key for an upstream service, a TLS cert, a host-side directory mount, a specific Python version, a GPU available to the host.)*
3. *(Any cross-agent dependencies — e.g. "This agent assumes `hermes-vector-store-01` is reachable on the LAN.")*

---

## Host model

*(Pick one and write a single-sentence justification. See [root README — Host-to-agent model](../../README.md#host-to-agent-model--hybrid-when-to-use-which) for the decision framework. Host model is independent of platform — the same agent can be dedicated or shared regardless of whether the host is a CT, a container, or a VM.)*

- **Dedicated host** — *Justification placeholder, e.g. "This agent runs Docker internally and needs container-runtime privileges, so it gets its own host."*
- *or* **Shared host** — *Justification placeholder, e.g. "Pure-Python, low traffic, shares a model cache with three other agents — colocated on `hermes-multi-agent`."*

---

## Resource profile

*(Numbers, not adjectives. These become the host sizing values in `setup.md` — applied via the platform's sizing mechanism, e.g. LXC CT memory limits on Proxmox, `--memory` flags on Docker, instance types on cloud VMs.)*

| Resource | Suggested | Justification |
|---|---|---|
| CPU cores | *e.g. 4* | *e.g. matches expected peak concurrency* |
| RAM | *e.g. 8 GiB* | *e.g. holds the in-memory index plus 2 GiB headroom* |
| Swap | *e.g. 8 GiB* | *e.g. matches RAM, conventional for a server profile* |
| Disk | *e.g. 64 GiB* | *e.g. logs + model cache + room to grow* |

---

## Next steps

- **Install + configure:** [`setup.md`](setup.md)
- **Operate in production:** [`runbook.md`](runbook.md)
