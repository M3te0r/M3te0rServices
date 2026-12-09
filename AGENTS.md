# AGENTS.md — HomelabOps

Guidance for AI coding agents (and humans) working in this repository.

## What this repo is

`M3te0rServices` is the catch-all repository for my homelab operations: Docker
Compose stacks, Proxmox scripts, operational guides, and configuration files
for services exposed through Traefik.

## Infrastructure overview

### Proxmox host

- Proxmox VE 9 running on a Minisforum MS-A2 mini PC.
- Reachable at `192.168.2.231` or `proxmox.me3te0r.fr` (resolved via local
  split DNS), through SSH or the Web UI.
- Updated regularly (roughly weekly) from the Web UI.

### Workloads

The homelab runs a mix of LXCs and Docker containers on dedicated VMs:

- **Docker host VM** — Traefik + CrowdSec bouncer, `nebula_sync`,
  transmission + OpenVPN, and atelier creation stacks.
- **LLM VM** — dedicated VM running `llama-swap` with llama.cpp and
  llama-modchip.
- **LXC containers** — services available through the
  [Proxmox helper scripts](https://community-scripts.github.io/ProxmoxVE/scripts)
  project. There is no strict rule for what goes in an LXC vs. a Docker VM;
  helper-script services tend to live in LXCs.

### Networking

- Everything currently sits on the same home network: `192.168.2.0/24`.
- DNS and DHCP are handled by a **Pi-hole** running on a dedicated VM outside
  of Proxmox, hosted on a Freebox Delta.
- Split DNS is **per-domain** in Pi-hole (not wildcard). Domains not covered
  locally use public DNS through a Cloudflare tunnel with DNS proxying.
- Publicly routed services are fronted by **Traefik**; Traefik-served services
  attach to the dedicated `traefik-public` Docker bridge network so they are
  reachable and served by Traefik.
- The `traefik/` directory in this repo is the **source of truth** for what is
  served through Traefik (static config, dynamic config, and compose stacks).
  Changes to exposed services should be made here.

## SSH access

Access differs per LXC/VM/host — keys and/or passwords depending on the
target. Documented aliases:

| Host | Address | Alias / notes |
|---|---|---|
| Proxmox host | `192.168.2.231` / `proxmox.me3te0r.fr` | SSH or Web UI; user varies |
| Docker host VM | _TBD_ | Traefik, nebula_sync, transmission/OpenVPN, atelier creation |
| LLM VM | _TBD_ | llama-swap (llama.cpp / llama-modchip) |
| LXCs | _TBD_ | Proxmox helper-script services |
| Pi-hole | _TBD_ | DNS + DHCP, runs outside Proxmox on Freebox Delta |

<!-- TODO: fill in SSH aliases/users once documented. -->

Agents should not assume a canonical SSH user; check with the operator when
access to a specific host is needed.

## Hard rules

These rules are non-negotiable:

1. **Never push to git.** Commit locally when asked; pushing requires explicit
   human action or approval.
2. **Ask for explicit approval before any action on the Proxmox host**
   (VM/LXC create, start, stop, delete, config changes, updates).
3. **Ask before any action on live containers** (restart, stop, remove,
   image pulls that would disrupt running services).
4. **Back up before touching a live LXC.** Before doing anything on a live
   LXC, start an LXC backup (PBS/snapshot) stored on the "synology" NFS
   shared storage mounted on the Proxmox host.
5. **Never touch `acme.json`** (or any certificate/secret material) under
   any circumstances.
6. **Never commit secrets.** Use `.env` files (gitignored) for real values and
   provide `.env.example` templates with placeholder values. Prefer env-based
   configuration over hardcoding values in compose files or configs.
7. **Never expose ports to all interfaces unnecessarily.** Do not bind to
   `0.0.0.0` or omit the bind address (which implies `*`) unless the operator
   explicitly requests it. Default to `127.0.0.1:` bindings when local-only
   access is intended.

## Docker Compose conventions

New stacks must follow the patterns already used in this repo:

- Named networks per concern (e.g. `traefik-public` for Traefik-served
  services).
- `restart: unless-stopped` on all services.
- `security_opt: [no-new-privileges:true]` on every container.
- Avoid publishing ports to `0.0.0.0` (see Hard rules); use `expose` plus
  Traefik, or bind to loopback when host-local access is enough.
- Mount host config read-only (`:ro`) wherever the container only reads it.
- Secrets via environment variables sourced from `.env`, referenced as
  `${VAR}` in the compose file.
- When stopping or starting a stack with `docker compose down` or
  `docker compose up`, always pass `--remove-orphans` so containers left
  over from removed services don't keep running.

## Scripts

- Mostly Bash and Python.
- Place scripts under `scripts/<area>/` (e.g. `scripts/proxmox/`).

## Documentation

- Guides live under `docs/`.
- **When you change infrastructure or configuration in a way that affects how
  the lab works, update the relevant guide** so the docs stay accurate.

## Git workflow

- The repo is managed with git and hosted on GitHub.
- **Only add files that were changed during the session to a commit.** Never
  stage unrelated or pre-existing modifications (avoid blind `git add -A`/
  `git add .`); add each file you touched explicitly.
- Commit messages follow [Chris Beams' guide](http://chris.beams.io/posts/git-commit/):
  - Separate subject line (≤ 50 chars) from body with a blank line.
  - Subject in the imperative mood ("Add stack", not "Added stack").
  - Body explains *what* and *why*, wrapped at ~72 columns.
- Every pull request must answer:
  - **What changed?**
  - **Why?**
  - **Breaking changes?**
- Code review comments should be complete sentences and end with a period.