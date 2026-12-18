# 01 — Product Specification

**Status:** Draft v0.2 · **Date:** 2026-12-18

## 1. Purpose

A self-hosted control panel for one Fabric 1.20.1 Minecraft server on an Oracle Cloud ARM (Ampere A1) Ubuntu 24.04 VM, designed to **replace Crafty Controller** without risking the world, player data or availability. It must be lighter than Crafty, safer than a generic panel, and Minecraft-aware in ways generic panels are not (live inventories, Fabric mods, Spark/Chunky, AI access via MCP).

### Goals
- Match or exceed Crafty's day-to-day functionality for this server (console, files, backups, schedules, roles, monitoring).
- Add what generic panels lack: live player/inventory management, mod lifecycle management, world tools, first-class and *safe* MCP/AI.
- Be cheap to run: tiny idle footprint, no polling when nobody is watching, small bandwidth, small storage growth.
- Be safe by construction: least privilege, RBAC, audit, no public RCON, no shell-as-a-feature.

### Non-goals (explicit)
- Multi-tenant hosting, billing, reselling, multi-node fleets.
- Other games, Bedrock, Forge/NeoForge, proxies. (The model is "instance = one Fabric server directory + one systemd unit", so a second *test* instance is supported; other loaders are not.)
- Managing Docker, Oracle Cloud resources, DNS, TLS issuance or the firewall.
- Being a general remote-shell or SFTP replacement.

## 2. Personas

| Persona | Needs | Trust level |
|---|---|---|
| **Owner** (project owner) | Everything, including users, tokens, security settings | Full |
| **Admin** (co-admin, future) | Run the server; not manage users/security | High |
| **Operator** | Start/stop/restart, console, backups | Medium |
| **Moderator** (friends, future) | Kick/ban/whitelist, view inventories, safe commands | Limited |
| **Viewer** | Status, online players, map | Minimal |
| **AI agent** (Claude via MCP) | Inspect status/logs/mods/players/performance; *propose* changes | Service account, least privilege, human approval for mutations |

## 3. Non-functional requirements and resource budgets

These are **targets to be validated**, not measurements. Phase 0 records the Crafty baseline; the final acceptance test compares against it.

| Dimension | Target | How it is achieved |
|---|---|---|
| Panel idle RAM (RSS) | ≤ 50 MB | Single Go binary, SQLite, no runtimes, bounded buffers |
| Panel idle CPU | ≤ 0.3 % of one core (5-min average) | Event-driven; sampling drops to 30 s with no UI/MCP subscribers |
| Panel CPU with one live dashboard | ≤ 2 % of one core | 2 s metric ticks, delta payloads |
| Bridge mod overhead on server | ≤ 0.5 ms mean added MSPT; ≤ 10 MB heap; ~0 when disconnected | Event hooks only, on-demand snapshots, bounded queues |
| Initial UI load | ≤ 200 KB compressed on the dashboard route | Svelte compiled output; terminal, editor, charts, map are lazy chunks |
| Steady-state bandwidth per open tab | ≤ ~1 KB per 2 s metrics + log lines | SSE deltas, brotli/gzip, no polling |
| Panel DB growth | ≤ 100 MB after 12 months at defaults | Tiered metric downsampling and retention; audit rows compact |
| Backup storage | Substantially below daily full archives | Chunk-level dedup (restic engine, ADR-008); *hypothesis: ≥ 5× over 30 daily fulls — measure on real data* |
| Backup impact on gameplay | No sustained MSPT regression; no TPS < 20 caused by backup | `nice`/`ionice`, CPU quota via transient systemd scope, paced `save-all` |
| Availability | Panel failure never stops or corrupts the game server | Process separation (ADR-002) |
| Recoverability | Any mutating operation has a tested rollback path | Pre-change backups/snapshots; staged swaps |
| Supported platform | `linux/arm64`, Ubuntu 24.04, Java 17 for MC 1.20.1 | Static arm64 builds; no CGO |

## 4. Functional requirements

Requirement maturity labels are **M1–M5**; they are deliberately distinct from delivery **phases 0–5** in §7. M1 = Read-only MVP (delivery phase 1), M2 = Safe server operations (phase 2), M3 = Fabric player integration (phase 3), M4 = Advanced features (phase 4), and M5 = MCP and migration (phase 5). Delivery phase 0 is discovery and baseline. MCP *read-only* tools ship in M1 so the AI can help us build and verify the rest.

### 4.1 Core server operations (`SRV`)
| ID | Requirement | Maturity |
|---|---|---|
| SRV-1 | Dashboard: service state, uptime, version, player count, TPS/MSPT, CPU/RAM/disk/network | M1 |
| SRV-2 | Start, stop, restart, graceful shutdown with in-game countdown broadcast | M2 |
| SRV-3 | **Players-online guard:** restart/stop warns with the online list and requires explicit confirmation or a scheduled countdown (brief: "ask before restarting when players may be online") | M2 |
| SRV-4 | Crash detection from systemd result + crash-report discovery; optional auto-restart with backoff and a restart-loop breaker | M2 |
| SRV-5 | Schedules: cron/interval for restart, backup, command, mod-update check; warning ladder before restarts | M2 |
| SRV-6 | `server.properties` editor with schema (typed fields, validation, descriptions); raw editor as escape hatch; "applies after restart" flags | M2 |
| SRV-7 | JVM flags/memory settings editor with validation (start script/unit drop-in is regenerated, never hand-edited in place) | M4 |
| SRV-8 | Multiple instances (prod + test) with independent units, ports and data dirs | M2 |

### 4.2 Console and logs (`CON`)
| ID | Requirement | Maturity |
|---|---|---|
| CON-1 | Live log stream with backlog, search, level filters, colour; **zero cost when no viewer** | M1 |
| CON-2 | Command execution via the bridge mod (no RCON), with parsed command classes: safe allowlist vs advanced T3; T4 commands are never exposed through the generic console route | M2 |
| CON-3 | Command history, per-user, audited; command tier is assigned from the fully resolved command tree; generic console blocks `op`, `deop`, `stop`, `save-off` and `save-on`; `op`/`deop` use Owner-only typed player operations, while LuckPerms `/lp` and other plugin permission-management commands remain unsupported and blocked; save control stays internal to the backup service, and server power uses the typed service with its online-player guard | M2 |
| CON-4 | Fallback console path when the mod/server is down (systemd-journal/log tail; stdin socket if validated, ADR-006) | M2 |
| CON-5 | Crash reports and `latest.log`/archived logs browser with download | M1 |

### 4.3 Files (`FIL`)
| ID | Requirement | Maturity |
|---|---|---|
| FIL-1 | Browse/download within a configured jail (instance dir) with a deny-list (e.g. `.env`, secrets, panel's own state) | M1 (read) |
| FIL-2 | Edit text/config files (CodeMirror, lazy-loaded), with automatic versioned copy before save and a one-click revert | M2 |
| FIL-3 | Upload with size limits and checksum; delete/rename/move with confirmation and trash (quarantine dir with TTL) | M2 |
| FIL-4 | Archive extract with zip-slip/symlink protection; never overwrite worlds implicitly | M2 |
| FIL-5 | Per-role path scopes (e.g. Moderators: logs only; Operators: config but not `world/`) | M2 |

### 4.4 Backups (`BAK`)
| ID | Requirement | Maturity |
|---|---|---|
| BAK-1 | Back up the vanilla world consistently using bridge-coordinated `save-off` → `save-all flush` → snapshot → `save-on`, with a mod-side watchdog; inventory mod-owned files and external databases separately, and label unsupported mutable stores best-effort or exclude them from any 'consistent full backup' claim | M2 |
| BAK-2 | Scopes: world only, world+config, full instance, mods/config only | M2 |
| BAK-3 | Retention policy (daily/weekly/monthly + minimum count); never prune the last *N* verified backups | M2 |
| BAK-4 | Integrity: automatic repository check on a schedule; periodic **test restore** into a scratch dir with a loadability check | M2 |
| BAK-5 | Restore workflow: dry-run diff, automatic pre-restore backup, server stopped, staged restore and atomic swap, post-restore verification | M2 |
| BAK-6 | Off-box destinations (SFTP / S3-compatible, incl. Oracle Object Storage) with client-side encryption | M2 (local) / M4 (remote) |
| BAK-7 | Pre/post-backup hooks (Crafty has a pre-backup command; keep parity) | M2 |
| BAK-8 | One-click downloadable export (tar.zst) for portability | M4 |

### 4.5 Mods (`MOD`)
| ID | Requirement | Maturity |
|---|---|---|
| MOD-1 | Inventory from `fabric.mod.json` in each jar: id, version, deps, environment (server/client), jar hash | M1 |
| MOD-2 | Dependency/compatibility analysis against MC 1.20.1, Fabric Loader and Fabric API; conflict/missing-dep warnings *before* restart | M4 |
| MOD-3 | Update discovery via Modrinth (lookup by file hash; batched, cached, ETag) — notify only, never auto-apply | M4 |
| MOD-4 | Controlled install/remove/update: download → hash verify → quarantine/stage → apply **only at next restart**; previous jar retained for rollback | M4 |
| MOD-5 | Optional "boot test" of a staged mod set on the test instance before touching production | M4 |
| MOD-6 | Mod-config editor (reuses FIL-2 with per-mod schemas where known) | M4 |
| MOD-7 | Mod list export/import (manifest) for reproducible rebuilds | M4 |

### 4.6 Players (`PLY`) — requires the bridge mod
| ID | Requirement | Maturity |
|---|---|---|
| PLY-1 | Online list with UUID, name, ping, dimension/coords, health, hunger, XP, gamemode, effects | M1 (basic via logs/query) → M3 (full) |
| PLY-2 | Session history (join/leave, playtime), deaths, advancements; searchable | M3 |
| PLY-3 | Statistics from `stats/*.json` (offline-readable, read-only) | M3 |
| PLY-4 | **Inventory, armor, offhand, ender chest viewer** with item icons, counts, enchantments, custom NBT shown safely | M3 |
| PLY-5 | **Live inventory edit** (online players): give/remove/move/set slot via compare-and-swap (ADR-005), validated against item registry, NBT size limits, reason field, full before/after audit, one-click undo within a window | M3 |
| PLY-6 | **Offline inventory edit** only through the same bridge when server runs (mod loads player data via server APIs), or via panel NBT edit when the server is **stopped**, always preceded by a per-file backup | M3 |
| PLY-7 | Teleport, kick, ban (with reason/expiry), whitelist add/remove, op/deop (Owner only), gamemode, heal/feed | M3 (basic moderation in M2 via commands) |
| PLY-8 | Player notes and moderation history per UUID | M3 |
| PLY-9 | Privacy: player IPs hidden unless `players.pii` permission | M3 |

### 4.7 Monitoring (`MON`)
| ID | Requirement | Maturity |
|---|---|---|
| MON-1 | Host and per-unit metrics from `/proc` and cgroup v2 files (CPU, memory, I/O, net, disk free) | M1 |
| MON-2 | TPS/MSPT (mean/p95), loaded chunks, entities, per dimension, from the bridge | M3 |
| MON-3 | History charts with tiered retention; alerts (disk > X %, TPS < Y, crash, backup failed, restart loop) | M2 |
| MON-4 | Notifications: Discord/Slack/webhook/email (opt-in), rate-limited, secrets never in payloads | M2 |
| MON-5 | Optional Prometheus-format `/metrics` (off by default, bound to localhost) | M4 |

### 4.8 World tools (`WLD`)
| ID | Requirement | Maturity |
|---|---|---|
| WLD-1 | World list: size, seed, dimensions, datapacks, `level.dat` summary (read-only NBT) | M1 |
| WLD-2 | Datapack enable/disable/import with backup and explicit confirmation | M4 |
| WLD-3 | Chunky: task status/progress and start/pause/cancel through a typed, task-scoped wrapper; no raw generic-console pass-through; enforce argument validation and resource guards | M4 |
| WLD-4 | Spark: start/stop profiler and save reports to file (not public upload) through a typed, task-scoped wrapper; no raw generic-console pass-through; serve reports inside the panel | M4 |
| WLD-5 | Map: scheduled **offline** render by an external mapper (BlueMap CLI or equivalent, compatibility to be verified for 1.20.1), served as static files behind panel auth; player markers from the bridge | M4 |
| WLD-6 | Region/entity diagnostics: region-file stats read offline; hot-chunk/entity hot-spot views from Spark/bridge | M4 |
| WLD-7 | Destructive world ops (reset dimension, delete chunks, replace world) behind step-up auth, forced backup, stopped server | M4 |

### 4.9 Accounts, roles, audit (`ACL`)
| ID | Requirement | Maturity |
|---|---|---|
| ACL-1 | Local accounts, Argon2id, forced strong passwords, TOTP and WebAuthn passkeys, recovery codes | M1 (single Owner) |
| ACL-2 | RBAC with built-in roles + custom roles; global and per-instance scopes; see security model §5 | data model M1, UI M2 |
| ACL-3 | Step-up authentication for high-risk actions | M2 |
| ACL-4 | Tamper-evident audit log (hash chain) with actor, source (UI/API/MCP), target, before/after, outcome | M1 |
| ACL-5 | Invite/disable/delete users; "last owner" cannot be removed or demoted by any path | M2 |
| ACL-6 | Active session list and revoke | M2 |

### 4.10 AI / MCP (`MCP`)
| ID | Requirement | Maturity |
|---|---|---|
| MCP-1 | Streamable-HTTP MCP endpoint backed by the **same permission-checked services** as the UI/API | M1 (read-only) |
| MCP-2 | Read-only tool group: status, metrics, logs (redacted, size-capped), mods, players, performance, backups list | M1 |
| MCP-3 | Mutating tools are **propose-only**: they create a pending action; a human approves it in the panel (ADR-009) | M5 |
| MCP-4 | Scoped credentials: per-token role, tool-group allowlist, expiry and rotation; separate `/mcp` ingress for remote connectors using current Anthropic outbound CIDRs or a supported tunnel, with independent token/IP rate limits; source-IP filtering is defense-in-depth, never sole authentication | M1 |
| MCP-5 | OAuth 2.1 resource-server mode (RFC 9728 metadata, audience-bound tokens, PKCE) so Claude connectors can authorize as a *user* with intersected permissions | M5 |
| MCP-6 | Outputs are redacted (no secrets/IPs without permission) and wrapped as **untrusted data** (chat and logs can carry prompt injection) | M1 |
| MCP-7 | Retire the existing bridge's arbitrary SSH command tool; replace with typed tools (migration plan in architecture §11) | M5 |
| MCP-8 | Every call logged with `source=MCP`, token id, tool, args hash, outcome | M1 |

## 5. Key screens

Dashboard · Console · Players (list → profile → inventory/ender chest) · Files · Backups · Mods · Worlds & Performance (Chunky, Spark, map) · Schedules · Settings (server.properties, JVM, notifications) · Users & Roles · Tokens & MCP · Audit log · Pending approvals.

UX rules: destructive buttons never sit next to common ones; every destructive dialog states *what will change, what is backed up, how to undo*; a persistent banner shows "N players online" on any power action; dark/light via CSS variables; keyboard-friendly; usable on a phone (the owner will likely administer from mobile).

## 6. Permissions summary

Authoritative matrix and risk tiers: [04-security-model.md §5](04-security-model.md#5-authorization-rbac).

## 7. Delivery phases and gates

| Phase | Scope | Exit gate |
|---|---|---|
| 0 Discovery | Read-only host/Crafty inventory, resource baseline, test instance created | Baseline report committed (no secrets); spec §9 assumptions resolved |
| 1 Read-only MVP (M1) | Dashboard, logs, metrics, mods list, worlds, online players (basic), audit, auth, MCP read-only | Runs beside Crafty within budget; security review of auth/session/MCP |
| 2 Safe operations (M2) | Lifecycle, console, files, backups, schedules, RBAC UI | **Tested** backup→restore on test instance; rollback drills; players-online guard verified |
| 3 Player integration (M3) | Bridge mod, profiles, inventory view/edit | Soak on test world; edit-conflict tests; undo verified; mod overhead within budget |
| 4 Advanced (M4) | Mods mgmt, map, Chunky, Spark, diagnostics, remote backups | Per-feature rollback and failure tests |
| 5 MCP and migration (M5) | Propose/approve, OAuth, retire SSH tool, cut over | Acceptance criteria below |

## 8. Answers to the brief's open decisions (recommendations)

1. **Admin-only or friends' accounts first?** Ship **Owner-only** UX in the first release, but build RBAC into the data model and every API check from day one. Retrofitting permissions later is the classic source of privilege bugs. Friends' accounts come with M2's roles UI.
2. **Keep Crafty as fallback?** **Yes.** Crafty remains installed but *stopped for the production server* once the panel takes over lifecycle (two supervisors must never manage the same server). Until cutover, the panel manages only the **test instance**; on the production instance it is read-only (ADR-010).
3. **MVP vs later features?** Above table. MVP = M1 only; it contains nothing destructive.
4. **Repository privacy:** **Make the repo private now**, before any hostnames, paths, token formats or configuration land in git. Even with a private repo: never commit secrets; add secret-scanning and a pre-commit hook in the first implementation PR.

## 9. Assumptions to verify in the baseline audit (read-only)

Everything here is from the brief and unverified.

- [ ] VM shape/OS: Ampere A1, Ubuntu 24.04; actual CPU/RAM; swap; kernel and **cgroup v2** in use; `systemd` version (needed for D-Bus/polkit design).
- [ ] How Crafty launches Minecraft (Crafty as parent process?), under which user, with which Java (17, arm64) and flags; server directory layout and size; where Crafty keeps backups and how large they are.
- [ ] Whether Minecraft already has a systemd unit; whether RCON is enabled and its binding/firewall exposure (the brief says it must never be exposed).
- [ ] Nginx vhosts, TLS provenance and renewal, rate limits; which ports are open in the Oracle security list and host firewall.
- [ ] Existing MCP bridge: language, process user, token storage, what its SSH tool can reach (effectively a root-equivalent if the SSH key is privileged).
- [ ] Installed mods and whether **Spark, Chunky, LuckPerms** or a map mod are present; Fabric Loader and Fabric API versions.
- [ ] Baseline metrics: panel/Crafty idle and peak CPU/RAM, server TPS/MSPT at idle and at peak player count, disk free, backup duration and size.
- [ ] Players typically online; acceptable maintenance windows.
- [ ] Free ports for the panel and the test instance (do not assume).

## 10. Acceptance criteria to retire Crafty

All must be demonstrated, with evidence recorded in the repo:

1. Feature parity checklist (§4 M1–M3) passed on production.
2. Resource budgets (§3) met or the deviation explicitly accepted.
3. Three consecutive scheduled backups verified, plus one **successful test restore** and one successful full-disaster-recovery drill (rebuild server from backup on a scratch instance).
4. Rollback drill: switch production back to Crafty management in under 15 minutes (procedure documented and rehearsed).
5. Security checklist in [04-security-model.md §11](04-security-model.md#11-pre-production-security-checklist) complete, including an external-style review of auth and MCP.
6. Two weeks of production operation with no panel-caused server incident.
