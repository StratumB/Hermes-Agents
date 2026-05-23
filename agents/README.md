# Agents

This directory holds the per-agent setup and operations material. One subdirectory per agent type.

If you're standing up your **first** agent, pick a platform and complete its setup guide first — see [`../infrastructure/README.md`](../infrastructure/README.md) for the available platform guides. Every agent's `setup.md` references that index at the top, but a single read-through up front is cleaner.

---

## Agent index

| Agent | Skills | Host model | Status |
|---|---|---|---|
| [`example-agent/`](example-agent/) | Template only — placeholder demonstrating the required structure | Dedicated host (configurable) | Template |

*(Add a row per agent as you build it.)*

---

## Required structure per agent

Every `agents/<name>/` directory MUST contain these three files. The names are fixed so tooling and cross-references can rely on them.

| File | Purpose | Audience |
|---|---|---|
| `README.md` | What the agent does, what skills it provides, who calls it, what makes this agent distinct from the others. The 30-second elevator pitch for the agent. | New reader trying to decide if this is the right agent for their need. |
| `setup.md` | The install + configure walkthrough. Begins with a reference back to the platform-guide index for first-time readers, then declares dedicated vs. shared host model with justification, then walks the procedure. | Operator standing the agent up. |
| `runbook.md` | Day-2 operations — health checks, restart procedures, log locations, known failure modes, escalation paths. | On-call / operator dealing with the agent in production. |

Optional additions (add only if needed):

- `config/` — example config files, systemd units, environment templates.
- `scripts/` — agent-specific helper scripts (not platform-level — those go in `infrastructure/`).
- `images/` — diagrams or screenshots referenced from the docs.

---

## Naming conventions

- **Directory name:** lowercase, hyphenated, descriptive. The directory name *is* the agent type. Examples: `log-analyzer`, `pdf-summarizer`, `code-reviewer`, `home-automation`. Avoid generic names like `worker` or `service`.
- **Hostname inside the agent host:** depends on the [host-to-agent model](../README.md#host-to-agent-model--hybrid-when-to-use-which) you picked for this agent — decide *before* you create the host:
    - **Pattern A — Dedicated host per agent:** `hermes-<agent-type>-<NN>` where `<agent-type>` is the agent directory name and `<NN>` is the instance number. Examples: `hermes-log-analyzer-01`, `hermes-pdf-summarizer-02`. Drop `-<NN>` if you have only one of that type (`hermes-orchestrator`).
    - **Pattern B — Shared multi-agent host:** `hermes-multi-agent` (append `-<NN>` only if you scale to more than one shared host). The agents are listed *inside* the host (`systemctl list-units 'hermes-*'`), not encoded in the hostname.
    - The convention is platform-independent — the same hostname pattern applies whether the host is a Proxmox CT, a Docker container, a cloud VM, or a bare-metal box.
- **Platform-specific identifiers** (Proxmox CT IDs, Docker container names, cloud instance tags, etc.) follow the conventions in the platform guide you're using. Decide on a block per agent type and document it in the agent's `README.md`.

---

## Adding a new agent

1. **Copy the template directory:**
   ```bash
   cp -r agents/example-agent agents/<your-agent-name>
   ```
2. **Edit all three files** to describe your agent — purpose, skills, the actual install steps, the actual operational concerns. Don't leave template placeholder language in.
3. **Pick a host model** (dedicated host or shared host) and put the justification at the top of `setup.md`. See the root [README §Host-to-agent model](../README.md#host-to-agent-model--hybrid-when-to-use-which) for the decision framework. Note that host model is *independent* of platform — the same agent can be dedicated on Proxmox or dedicated on a cloud VM; the decision is about isolation, not infrastructure.
4. **Add a row to the agent index** at the top of this file.
5. **If the agent introduces a shared concern** (e.g. a model cache directory every agent could benefit from), open a discussion about promoting that concern into `infrastructure/` rather than duplicating it in every agent's setup.

---

## Removing or deprecating an agent

When you retire an agent type:

1. Stop and destroy any running instances on whichever platform hosts them. The platform guide documents the exact command (e.g. on Proxmox: `pct stop <id> && pct destroy <id>`; on Docker: `docker rm -f <container>`; on cloud VMs: `terraform destroy` or your provider's console).
2. Move the agent's directory to `agents/_archive/<name>/` rather than deleting it — historical context for "why did we kill this" is valuable.
3. Strike its row from the agent index, or move the row to an "Archived" section below the active table.
4. Note the reason for deprecation in the agent's now-archived `README.md` (one line: *"Deprecated 2026-MM-DD — superseded by `<other-agent>`"*).
