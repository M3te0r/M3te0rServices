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
| Docker host VM | `m3te0r@192.168.2.6` | Traefik, nebula_sync, transmission/OpenVPN, atelier creation; this repo is cloned at `~/M3te0rServices` |
| LLM VM | `m3te0r@192.168.2.80` | llama-swap (llama.cpp / llama-modchip), API on port `9292`; this repo is cloned at `~/M3te0rServices` |
| LXCs | _TBD_ | Proxmox helper-script services |
| Pi-hole | _TBD_ | DNS + DHCP, runs outside Proxmox on Freebox Delta |

<!-- TODO: fill in SSH aliases/users once documented. -->

Agents should not assume a canonical SSH user; check with the operator when
access to a specific host is needed.

## Traefik operations

- The dynamic config (`traefik/dynamic/dynamic-conf.yml`) is loaded by the
  file provider with `watch: true`: config-only changes reload automatically.
  A `docker restart traefik` is only needed as a fallback.
- The Traefik VM runs its own clone of this repo; changes must be pushed and
  then pulled on the VM (`~/M3te0rServices`) before they take effect.
- Verify a router is loaded on the VM:
  `curl -s http://localhost:8080/api/http/routers | grep <router-name>`.
- End-to-end test of a route: `curl -sk --resolve <host>:443:127.0.0.1
  https://<host>/` from the VM.
- Traefik streams responses by default — SSE/streaming endpoints work as-is;
  no buffering middleware is attached to application routers.

## CrowdSec operations

- The bouncer is a Traefik plugin (labels in `traefik/docker-compose.yml`),
  authenticating to LAPI with one API key: `CROWDSEC_BOUNCER_API_KEY` in
  `traefik/.env` on the VM (baked into the container labels at creation).
- `cscli bouncers list` shows one parent (`boucer-traefik`) plus auto-created
  `boucer-traefik@<IP>` children: per-IP tracking entries that share that same
  key (harmless, NOT separate credentials). They cannot be deleted
  individually and pile up as containers get new Docker IPs — leave them alone
  unless doing a full reset.
- **Never delete the parent `boucer-traefik` casually**: it invalidates the
  only API key and breaks enforcement (401s) until the key is re-injected.
- **Full reset** (to tidy the list; temporary — children re-accumulate on IP
  churn; no-gap ordering so enforcement never stops):
  1. `docker exec crowdsec cscli bouncers add <new-name>` → copy the new key.
  2. Set `CROWDSEC_BOUNCER_API_KEY=<new-key>` in `traefik/.env` on the VM.
  3. `cd traefik && docker compose up -d` (recreate — a plain restart won't
     reload the labels).
  4. Confirm pulls resume (agent log: `200` on `/v1/decisions/stream`, no 401s).
  5. `docker exec crowdsec cscli bouncers delete boucer-traefik` (drops the
     old parent and all its children).

## LLM VM operations

- llama-swap listens on `9292` on the host (container port `8080`); its config
  hot-reloads via `LLAMA_SWAP_WATCH_CONFIG=true`.
- **API-key auth**: every request needs the API key. It lives in
  `~/M3te0rServices/llama-swap/.env` on the host (`chmod 600`, gitignored) and
  is referenced in `llama-swap.yaml` as `${env.LLAMA_SWAP_KEY}`.
- **Key rotation**: update `.env` on the host, then `docker compose up -d` in
  `~/M3te0rServices/llama-swap`. No repo change needed. For zero-downtime
  rotation, list both old and new keys in `apiKeys` (upstream supports it).
- If `LLAMA_SWAP_KEY` is unset, llama-swap refuses to start — intentional,
  so it fails loud instead of running open.

## Remote operations

- Remote commands over WSL→SSH should pass scripts base64-encoded: nested
  quoting gets silently corrupted across the hops, producing bogus results.
- Keep secrets on their host; do not ferry them between machines for testing
  (run the test where the secret lives instead).

## Exposed services

Registry of services served through Traefik. Derived from
`traefik/dynamic/dynamic-conf.yml`, which remains the source of truth —
update both when adding or removing a service.

| Hostname | Service | Backend |
|---|---|---|
| `home.mete0r.fr` | Home Assistant | `192.168.2.220:8123` |
| `lidarr.mete0r.fr` | Lidarr | `192.168.2.44:8686` |
| `radarr.mete0r.fr` | Radarr | `192.168.2.85:7878` |
| `sonarr.mete0r.fr` | Sonarr | `192.168.2.45:8989` |
| `bazarr.mete0r.fr` | Bazarr | `192.168.2.65:6767` |
| `status.mete0r.fr` | Uptime/status | `192.168.2.154:3001/status/m3te0r` |
| `crafty.mete0r.fr` | Crafty Controller | `https://192.168.2.23:8443` |
| `jellyfin.mete0r.fr` | Jellyfin | `192.168.2.108:8096` |
| `jellyseerr.mete0r.fr` | Jellyseerr | `192.168.2.95:5055` |
| `wizarr.mete0r.fr` | Wizarr | `192.168.2.239:5690` |
| `it-tools.mete0r.fr` | IT-Tools | `192.168.2.177:80` |
| `immich.mete0r.fr` | Immich | `192.168.2.185:2283` |
| `proxmox.mete0r.fr` | Proxmox Web UI | `https://192.168.2.231:8006` |
| `openwebui.mete0r.fr` | Open WebUI (LXC) | `192.168.2.20:8080` |
| `llama.mete0r.fr` | llama-swap (LLM VM) | `192.168.2.80:9292` (API-key protected) |
| `traefik.mete0r.fr` | Traefik dashboard | internal (`api@internal`, basic-auth) |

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