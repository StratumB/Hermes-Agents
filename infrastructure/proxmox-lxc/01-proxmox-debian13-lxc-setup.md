# Setting up a Debian 13 LXC Container on Proxmox VE 9.1.1

> Anyone standing up a fresh LXC container as a host for an agent on a local-network Proxmox 9.1.1 box, reached over SSH.
> **Reading mode:** This is a *prescriptive* walkthrough for the first CT. Defaults are not restated — if a field isn't called out, leave it at whatever the wizard pre-fills. Reasons accompany every change so you can deviate intelligently for the next CT.
> **Proxmox version assumed:** 9.1.1 (Debian 13.2 base, kernel 6.17.2, LXC 6.0.5). The wizard tabs and labels described here are the 9.1 line — if your UI shows different tabs, stop and confirm the version under *Datacenter → Summary*.

---

## Contents

0. [Prerequisites](#0-prerequisites) — gather these before clicking *Create CT*. **Already have everything?** Jump to [§1](#1-download-the-debian-13-template).
   - [0.1 Decide the host-to-agent model](#01-decide-the-host-to-agent-model) — **mandatory pre-step**: pick Pattern A (1 agent per CT) or Pattern B (multi-agent shared CT) *before* you start the wizard. The hostname, sizing, and clone strategy all flex on this.
1. [Download the Debian 13 template](#1-download-the-debian-13-template) — **already have the template on the node?** Jump to [§2](#2-launch-the-wizard).
2. [Launch the wizard](#2-launch-the-wizard)
3. [Tab: General](#3-tab-general)
4. [Tab: Template](#4-tab-template)
5. [Tab: Disks](#5-tab-disks)
6. [Tab: CPU](#6-tab-cpu)
7. [Tab: Memory](#7-tab-memory)
8. [Tab: Network](#8-tab-network)
9. [Tab: DNS](#9-tab-dns)
10. [Tab: Confirm](#10-tab-confirm)
11. [First-contact verification](#11-first-contact-verification) — **CT already created and you just want to SSH in?** Start here.
12. [Post-setup decisions to weigh](#12-post-setup-decisions-to-weigh) — optional; each subsection is independent, read whichever apply.
13. [Reference: where the settings actually live](#13-reference-where-the-settings-actually-live) — config file paths and `pct` CLI equivalents.

---

## 0. Prerequisites

Before you click **Create CT**, have these things lined up. Skipping any of them turns a 5-minute job into a 20-minute one.

### 0.1 Decide the host-to-agent model

**Do this first — it shapes the wizard fields that follow.** This guide builds *one* CT, but how that CT will be used is your choice, and the wizard inputs (hostname above all, but also memory and disk sizing) flex on it.

Two patterns, documented in detail in the [root README's host-to-agent model section](../../README.md#host-to-agent-model--hybrid-when-to-use-which):

| Pattern | What it means | When to pick it |
|---|---|---|
| **A — Dedicated CT per agent** | This CT will host exactly one Hermes agent as a long-running service. | Production-grade agent, distinct runtime needs, needs LXC privileges others don't, or you want to snapshot/clone this agent independently. **Default when in doubt.** |
| **B — Multi-agent shared CT** | This CT will host two or more Hermes agents as separate processes/systemd services on the same Debian userland. | Agents share dependencies, workloads are light, agents legitimately share state (model cache, embeddings index), or you're prototyping. |

**Concrete consequences inside this guide:**

| Wizard field | Pattern A | Pattern B |
|---|---|---|
| **Hostname** (§3) | `hermes-<role>-<nn>` (e.g. `hermes-worker-01`) — the role identifies the single agent the CT hosts. Drop `-<nn>` if there's only one of that role in the fleet. | `hermes-multi-agent` — no role, because no single role describes this CT. Append `-<nn>` (e.g. `hermes-multi-agent-01`) only if you scale to more than one shared CT. |
| **Disk size** (§5) | 64 GiB per the agreed Hermes profile. | Same baseline, but consider sizing up if agents will keep separate per-agent caches inside the shared CT. |
| **Memory** (§7) | 8 GiB per the Hermes profile, sized for one agent's working set. | Sum the per-agent memory estimates and add ~25% headroom — undersizing here causes one agent's spike to OOM-kill its neighbors. |
| **Features** (§12.1) | Set per the single agent's needs (e.g. `nesting=1` only if *this* agent runs Docker). | Union of the features any hosted agent needs. Raises the privilege floor — accept it consciously. |
| **Snapshot/clone** (§12.4) | Cloning produces a new dedicated-agent host. | Cloning produces a new shared host — be deliberate about whether neighbors come along for the ride. |

**Write your choice down somewhere** (the CT description field is a good spot) so the next operator doesn't have to reverse-engineer it from the hostname.

Now continue with the rest of the prerequisites:

1. **A reachable Proxmox 9.1.1 host** on the local network. Web UI at `https://<pve-host>:8006`, logged in as a user with `PVEAdmin` or equivalent on the target node.
2. **An unused CT ID.** Proxmox suggests the next free integer (typically 100, 101…). The ID is permanent — pick something that fits whatever naming/numbering scheme you intend for the fleet (e.g. 100-block for agents, 200-block for shared infra).
3. **A free static IPv4 address** outside your router's DHCP pool. Note the CIDR (e.g. `/24`) and the gateway. Putting the CT on a DHCP-assigned address and "fixing it later" is how you end up SSHing to the wrong box at 11pm.
4. **An SSH public key** (yours, in OpenSSH format — `ssh-ed25519 AAAA… your-comment-here`). The trailing field after the key material is just a freeform comment — it's a human-readable label so you can recognize the key later in an `authorized_keys` file. Convention is `username@workstation` (for example `alice@dev-laptop`), but anything that tells you "this is the key from machine X" works. Generate one with `ssh-keygen -t ed25519 -C "<your-username>@<your-workstation-name>"` if you don't already have a key.
5. **A strong root password** for the fallback path. Generate it now (`openssl rand -base64 24`) and store it in your password manager *before* you paste it into the wizard — the Proxmox field masks input and there's no "show" toggle.
6. **The Debian 13 LXC template downloaded onto the node.** See §1 below.

> **Skip-ahead:** If you've already taken care of all of the above (key generated, IP and password chosen, template downloaded), jump straight to [§2 — Launch the wizard](#2-launch-the-wizard).

---

## 1. Download the Debian 13 template

> **Already have `debian-13-standard_*.tar.zst` listed under your storage's *CT Templates* view?** Skip to [§2 — Launch the wizard](#2-launch-the-wizard).

Templates are per-node. If you have a cluster, do this on the node where the CT will run — or on the storage pool that's shared across nodes.

1. In the left tree, expand the target node and click the storage that holds CT templates (default: `local`).
2. Open the **CT Templates** view.
3. Click **Templates** (the button that opens the catalog), search for `debian-13-standard`, and download. You're looking for a filename like `debian-13-standard_13.2-1_amd64.tar.zst` — the exact patch suffix shifts over time, take the newest.

> **Note on Proxmox 9.1's OCI image support:** The same Template tab in the CT wizard can now consume OCI/Docker images directly. That's powerful for purpose-built application containers, but it's a different deployment model than a full Debian 13 system container. This guide stays on the `.tar.zst` system template — Hermes agents want a stable Debian userland to install Python/Node/whatever into.

---

## 2. Launch the wizard

Top-right of the Proxmox UI → **Create CT**.

The wizard has eight tabs. They are walked in order below. **A tab's section here is omitted entirely if no field on it needs to change** — meaning: accept every default on that tab and click **Next**.

---

## 3. Tab: General

This tab establishes identity, ownership, and the root login.

| Field | Value | Why |
|---|---|---|
| **Hostname** | **Depends on your §0.1 choice — pick the matching row below.** The hostname is written into `/etc/hostname` and broadcast over the network — make it self-describing. Stick to the convention so you can grep across the fleet. | — |
| ↳ Pattern A (1 agent per CT) | `hermes-<role>-<nn>` (e.g. `hermes-worker-01`). Drop `-<nn>` if you have only one of that role (e.g. `hermes-orchestrator`). | The `<role>` identifies the single agent this CT hosts — readable in `ps`, in `ssh` prompts, and in your inventory. |
| ↳ Pattern B (multi-agent CT) | `hermes-multi-agent`. Append `-<nn>` (e.g. `hermes-multi-agent-01`) only if you ever stand up a second shared CT. | No `<role>` because no single role describes this CT — the agents are listed *inside* (e.g. `systemctl list-units hermes-*`), not in the hostname. |
| **Password** | The strong root password from §0 step 5 | Set even though we'll prefer SSH keys. This is the fallback if your key is ever lost or sshd is misconfigured. Without it, console access via the Proxmox UI also fails. |
| **Confirm password** | (same) | — |
| **SSH public key(s)** | Paste your OpenSSH public key | Primary auth path. Proxmox writes this to `/root/.ssh/authorized_keys` inside the CT at first boot. Paste the *entire* single line including the `ssh-ed25519` prefix and trailing comment. Multiple keys: one per line. |

**Leave at default (do not change):**

- **Node** — already correct.
- **CT ID** — accept the suggestion unless you have a numbering scheme.
- **Resource Pool** — leave blank; pools matter once you have many CTs and want role-based access on subsets.
- **Unprivileged container** — **leave checked.** Unprivileged is the safer default: the container's `root` (UID 0) is mapped to an unprivileged UID on the host (typically `100000`). Only flip this if a workload demands privileged operations the unprivileged user mapping prevents — and revisit §10.1 before you do.

Click **Next**.

---

## 4. Tab: Template

| Field | Value | Why |
|---|---|---|
| **Template** | `debian-13-standard_13.x-N_amd64.tar.zst` (the file you downloaded in §1) | — |

**Leave at default:** *Storage* — already points at wherever you placed the template.

Click **Next**.

---

## 5. Tab: Disks

This tab configures the root filesystem volume.

| Field | Value | Why |
|---|---|---|
| **Disk size (GiB)** | `64` | Per the agreed Hermes profile. The default (8 GiB) is too small once you start installing model SDKs, embeddings caches, etc. You can grow the volume later (`pct resize`) but not shrink it cleanly — overshoot deliberately. |

**Leave at default:**

- **Storage** — typically `local-lvm` or `local-zfs` depending on your install.
- **ACLs** — default (inherit from storage).
- **Skip replication** — unchecked, only matters in a ZFS cluster with replication jobs.
- **Mount Options** — leave the four checkboxes (`noatime`, `nodev`, `nosuid`, `noexec`) at their defaults. The Proxmox defaults are already conservative for an unprivileged CT and changing `noexec` in particular breaks expected behavior on `/` (you can't run binaries from the rootfs).

Click **Next**.

---

## 6. Tab: CPU

| Field | Value | Why |
|---|---|---|
| **Cores** | `4` | Per the agreed Hermes profile. This is a hard cap on the number of host cores the CT scheduler can use concurrently — pick based on expected concurrency, not on what's available. Over-allocating across CTs is fine (LXC oversubscribes happily) until they all spike together. |

**Leave at default:**

- **CPU limit** — `0` (unlimited fraction of `cores`). Set this to a non-zero value (e.g. `2.0` = two cores' worth of wall time) only if you need a hard throttle for noisy-neighbor reasons.
- **CPU units** — `100` (relative weight under contention). Touch this only when you're explicitly prioritizing some CTs over others on the same host.

Click **Next**.

---

## 7. Tab: Memory

| Field | Value | Why |
|---|---|---|
| **Memory (MiB)** | `8192` | 8 GiB per Hermes profile. |
| **Swap (MiB)** | `8192` | Match RAM for a server profile. The default (512 MiB) is fine for tiny CTs but causes OOM kills under any real memory pressure. With ZFS on the host, swap-in-CT is configured via tmpfs-backed swapfile semantics — Proxmox handles this transparently, just set the number. |

Click **Next**.

---

## 8. Tab: Network

This is where the "SSH from another machine on the LAN" requirement gets satisfied.

> **Network range in the examples:** The IPs below use `192.168.1.0/24` — the most common default LAN range, but yours may be different. Check your router's LAN settings (or run `ip route` on any working machine on the network) to find your actual subnet and gateway. Substitute throughout this section and §9 (DNS) accordingly. Common alternatives you might see: `192.168.0.0/24`, `10.0.0.0/24`, `10.0.1.0/24`, `172.16.0.0/24`.

| Field | Value | Why |
|---|---|---|
| **IPv4** | Select **Static** | DHCP is fine for a one-off but you said this is going to be a remotely-accessed agent host — pin the address. |
| **IPv4/CIDR** | e.g. `192.168.1.50/24` | Use the address from §0 step 3. The `/24` (or whatever your LAN uses) is mandatory — bare IPs are rejected. |
| **Gateway (IPv4)** | Your LAN gateway, e.g. `192.168.1.1` | Without this the CT can reach LAN hosts but not the internet — `apt update` will hang. |

**Leave at default:**

- **Name** — `eth0`. Keep it; scripts and configs across the Debian ecosystem assume this name.
- **Bridge** — `vmbr0` (the default Proxmox Linux bridge to the host's physical NIC).
- **VLAN Tag** — empty, unless your switch trunks tagged VLANs to the Proxmox host.
- **MAC address** — empty (auto-generated). Pinning a MAC is only useful if you do DHCP reservations elsewhere; we're going static so the MAC is internal.
- **Firewall** — unchecked. The Proxmox firewall is a separate subsystem from `ufw`/`iptables` *inside* the CT. Off here means "Proxmox doesn't filter this CT's traffic at the bridge"; if you want a firewall, do it inside the CT with `ufw` (covered in §10.3). Mixing both layers is a debugging trap.
- **MTU** — empty (inherits 1500 from the bridge). Change only if your LAN runs jumbo frames end-to-end.
- **IPv6** — `Static` with empty fields, or `DHCP`/`SLAAC` — pick what your LAN actually serves. If your LAN is IPv4-only, leave on `Static` with nothing filled and you'll have an IPv4-only CT.

Click **Next**.

---

## 9. Tab: DNS

| Field | Value | Why |
|---|---|---|
| **DNS domain** | (your LAN's domain, e.g. `lan.local`) | Optional but useful — sets the CT's search domain so you can `ssh hermes-worker-02` instead of FQDNs. |
| **DNS servers** | Your local resolver(s), e.g. `192.168.1.1` or `1.1.1.1 9.9.9.9` (space-separated) | The default *("use host settings")* inherits whatever the Proxmox host resolves with, which may or may not be what you want. Being explicit costs nothing and makes the CT portable across hosts. |

Click **Next**.

---

## 10. Tab: Confirm

Read the summary. Specifically confirm:

- Hostname is what you intended.
- IP address and gateway are right.
- Memory and disk numbers look like the Hermes profile (8192 MiB / 64 GiB).
- The SSH public key field is non-empty (the summary won't show the key, but `Features: keyctl=0,nesting=0` etc. should match defaults).

**Check "Start after created"** — saves you a click. Then **Finish**.

The task log streams the creation. It should be done in ~10–30 seconds for a Debian 13 standard template.

---

## 11. First-contact verification

The instant the task completes:

```bash
# from your workstation on the LAN
ssh -i ~/.ssh/id_ed25519 root@192.168.1.50
```

Expect to land at a `root@<your-hostname>:~#` prompt (e.g. `root@hermes-worker-01` for Pattern A, `root@hermes-multi-agent` for Pattern B) without a password prompt. If you get challenged for a password, your key didn't land — most likely cause is a malformed paste (missing the `ssh-ed25519` prefix or extra whitespace). Recover via the Proxmox console (`>_ Console` button on the CT in the UI), log in as `root` with the fallback password from §0 step 5, and inspect `/root/.ssh/authorized_keys`.

Sanity checks once you're in:

```bash
hostnamectl                  # confirms hostname
ip -4 addr show eth0         # confirms static IP took
ip route                     # confirms gateway
cat /etc/resolv.conf         # confirms DNS
apt update                   # confirms outbound + DNS together
```

If `apt update` fails with DNS errors, revisit §9. If it fails with timeouts, revisit the gateway in §8.

---

## 12. Post-setup decisions to weigh

These are the advanced concerns I'd normally fold into the wizard walkthrough — but they're meaningful enough that we should talk through them rather than me just prescribing. Each one has a real tradeoff. Pick deliberately *per CT*, ideally before you mint your golden template.

### 12.1 Features flags (Nesting, Keyctl, FUSE)

Proxmox exposes these post-create at **CT → Options → Features**, or set in `/etc/pve/lxc/<ID>.conf` as `features: nesting=1,keyctl=1`. Defaults are all `0`.

| Flag | Enable when | Cost of enabling |
|---|---|---|
| `nesting=1` | You plan to run Docker, Podman, or another container runtime *inside* the CT — i.e. the Hermes agent itself spawns containers. Also required for systemd-in-CT to manage some unit types cleanly. | Exposes procfs/sysfs into the CT, slightly weaker isolation. Minor — most homelab/internal deployments accept this. |
| `keyctl=1` | You need Docker inside the CT (it's a hard requirement for the Docker daemon on unprivileged CTs). | Allows the `keyctl()` syscall through. Trivial security delta. |
| `fuse=1` | You want to mount FUSE filesystems (e.g. `sshfs`, `rclone mount`, Goofys). | Documented risk: FUSE + freezer cgroup can cause I/O deadlocks on suspend/resume. If you don't snapshot/suspend, this is academic. |

**My recommendation for Hermes agents:** If the agent runs the model client and HTTP server directly inside the CT (most likely case), leave all three at `0`. If the agent's job is to *orchestrate* containers (i.e. it's running Docker), set `nesting=1,keyctl=1` and accept the minor isolation cost. Don't enable `fuse` unless you have a concrete need — it's the most fragile of the three.

### 12.2 Bind mount points

Bind mounts (`mp0`, `mp1`, … in the CT config) inject a host directory into the CT's filesystem. Pattern:

```ini
# /etc/pve/lxc/<ID>.conf
mp0: /tank/shared/models,mp=/opt/models,ro=1
```

**Useful when:**

- **Shared model cache across CTs.** One host-side `/tank/models` mounted RO into N agent CTs — saves disk, saves download time, guarantees they're running identical weights.
- **Shared config injection.** A host-side `/etc/hermes/agents.d/` mounted into each CT at `/etc/hermes/` — change once, all CTs see it.
- **Per-CT log egress.** Mount `/var/log/hermes` into the CT writable, then ship the host directory to your log aggregator. Avoids running a log shipper inside each CT.

**Friction points:**

- Unprivileged CTs map UID 0 → 100000. A file owned by `root:root` on the host appears as `nobody:nogroup` inside the CT. You either chown on the host (`chown 100000:100000 …`) or use the `idmap` feature (more advanced). Plan the UID mapping before you commit a mount pattern across the fleet.
- Bind mounts are *not* moved by `pct migrate`. Cluster migration becomes manual.

**My recommendation for Hermes agents:** Worth designing in if you're going to run >5 CTs. Pick one mount pattern early (e.g. `mp0` always = the shared model cache) and bake it into the golden template (§12.4).

### 12.3 First-boot hardening

Out of the box, Debian 13 in an unprivileged LXC is reasonably tight already — but the defaults assume "I'll harden it myself." A reasonable post-create checklist:

```bash
# inside the CT, as root
apt update && apt upgrade -y
apt install -y ufw fail2ban sudo

# non-root user
adduser hermes && usermod -aG sudo hermes
mkdir -p /home/hermes/.ssh && cp /root/.ssh/authorized_keys /home/hermes/.ssh/
chown -R hermes:hermes /home/hermes/.ssh && chmod 700 /home/hermes/.ssh

# sshd: disable password and root login *after* confirming key auth for hermes works
sed -i 's/^#*PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sed -i 's/^#*PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
systemctl reload ssh

# firewall: deny by default, allow SSH from LAN only
ufw default deny incoming && ufw default allow outgoing
ufw allow from 192.168.1.0/24 to any port 22 proto tcp
ufw enable
```

**Tradeoff to be honest about:** Locking sshd to key-only kills your fallback path from §0 step 5. The fallback is then *the Proxmox host's console*, which is still reachable — but only if you can reach the Proxmox UI. If the Proxmox host is on a flaky VPN, decide whether the convenience of a working password is worth the larger attack surface. For internal-LAN-only CTs I usually keep `PasswordAuthentication no` but leave `PermitRootLogin prohibit-password` (keys-only for root). Your call.

### 12.4 Snapshot + clone (golden template workflow)

This is where running a fleet of Hermes agents actually pays off. Once you have one CT configured exactly the way you want (Debian baseline + features flags + bind-mount conventions + hardening + your agent runtime installed), turn it into a template:

```bash
# on the Proxmox host
pct stop 100
pct template 100        # marks CT 100 as a template — read-only, not bootable
```

Then clone for every new host (substitute the hostname per your §0.1 pattern):

```bash
# Pattern A — each clone is a new dedicated-agent host; vary <role> and/or <nn>
pct clone 100 101 --hostname hermes-worker-02 --full          # full clone, independent disk
pct clone 100 102 --hostname hermes-analyzer-01 --full        # different role, same template baseline

# Pattern B — each clone is a new multi-agent host; usually only useful at >1 shared host
pct clone 100 101 --hostname hermes-multi-agent-02 --full

# Either pattern — linked clone (if storage supports it) for ephemeral / test hosts
pct clone 100 199 --hostname hermes-worker-99                 # linked, fast, parent-dependent
```

**Full vs linked:**

- **Full clone** — independent disk. Slower to create, no parent dependency, safe to delete the template later. Use this for production agents.
- **Linked clone** — copy-on-write off the template's disk. Fast and space-efficient, but the template can't be deleted while clones reference it, and storage backend must support it (ZFS, LVM-thin, BTRFS, qcow2). Fine for ephemeral test agents.

After clone, the new CT inherits the template's IP — **so the wizard's network tab needs to be re-edited per clone**, or you script it with `pct set 101 --net0 name=eth0,bridge=vmbr0,ip=192.168.1.51/24,gw=192.168.1.1`. Same for hostname (the `--hostname` flag above sets the wizard field, but `/etc/hostname` inside the CT needs `hostnamectl set-hostname` on first boot — easiest to drop a one-shot systemd unit into the template).

**My recommendation:** Don't snapshot/template *this* first CT. Use it as your scratchpad to validate the Hermes agent install actually works. Once it does, *then* mint CT 100 as a clean template with no agent state and clone from there.

---

## 13. Reference: where the settings actually live

For when you need to script this or debug what the UI did.

| UI tab/field | On-disk location | Notes |
|---|---|---|
| Everything on General/Disks/CPU/Memory/Network/DNS | `/etc/pve/lxc/<ID>.conf` | The wizard is a thin layer over this file. Editing it directly while the CT is stopped is fully supported. |
| Features (Nesting/Keyctl/FUSE) | Same file, `features:` line | `features: nesting=1,keyctl=1,fuse=0` |
| SSH key | `/var/lib/lxc/<ID>/rootfs/root/.ssh/authorized_keys` from the host, `/root/.ssh/authorized_keys` from inside the CT | Written at first boot from the wizard. |
| Bind mounts | Same file, `mp0:`, `mp1:`, … lines | — |
| Template file | Storage-dependent, usually `/var/lib/vz/template/cache/` | Listed by `pveam list local`. |

CLI equivalents to know:

```bash
pct list                       # all CTs on this node
pct config 100                 # dump CT 100's config
pct enter 100                  # root shell inside the CT (no SSH needed)
pct exec  100 -- <command>     # run one command in the CT
pct start|stop|reboot 100
pct set 100 --memory 16384     # mutate a setting, takes effect on next start
```

---

*Doc version: 1.0 — written against Proxmox VE 9.1.1, Debian 13.2 template, May 2026. If the wizard you see disagrees with this doc, check the version banner first.*
