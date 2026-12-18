# 02 — Feature Comparison and Research Findings

**Status:** Draft v0.1 · **Date:** 2026-12-18

## 1. Method and limits

Desk research on 2026-12-18 from project documentation, repositories, changelogs and third-party comparisons. **No panel was installed or benchmarked.** Where I could not confirm a capability I mark it `?` rather than guess. Resource figures come from third-party write-ups and are indicative; our own baseline measurement of Crafty is a Phase 0 task.

Legend: ✅ built in · ◐ partial / via add-on or workaround · ❌ not offered (as far as found) · ? not verified · 🎯 planned in this design (phase in parentheses).

## 2. The panels, and what each does best

### Crafty Controller 4 (the incumbent)
Python (Tornado) monolith, free/open source (GPL-3.0), Minecraft Java and Bedrock, native processes, no Docker. Reported idle footprint roughly 250–400 MB for the panel itself in a third-party comparison.
- **Strengths to match:** per-server live console with searchable history; built-in file manager; scheduled tasks (backups, restarts, commands); one-click backups including a *run-command-before-backup* option (added in 4.0.20); granular, per-server role permissions so moderators can help "without root or sensitive credentials"; importing existing servers; one-compose-file install.
- **Weaknesses:** heavy relative to a Go/Rust binary; generic (no live inventory/player editing, no mod lifecycle); console works through process stdin owned by the panel, so a panel restart is coupled to the game process lifecycle; no AI interface.

### Pterodactyl (and its fork Pelican)
Panel (PHP/Laravel + MySQL/MariaDB + Redis) plus **Wings** (Go) per node, every server in a Docker container. Reported 1.5–2 GB RAM for panel + Wings idle; Docker mandatory on each node. Pelican (AGPL-3.0, Laravel/Filament, still beta as of the sources found) adds OAuth login, webhooks and a first-party plugin system.
- **Strengths to learn from:** container isolation and hard resource limits; **subuser** model with fine-grained permissions; API keys; S3-compatible backup targets via Wings; startup-variable templating ("eggs"); multi-node.
- **Weaknesses:** very heavy for one small server; large attack surface. A 2025 unauthenticated remote-code-execution vulnerability in the panel (CVE-2025-49132, fixed in 1.11.11) is a reminder of what a big PHP surface costs. Overkill and **wrong trade-off** for a single ARM VM where Java already wants the RAM.

### MCSManager 10
Node.js: Web + Daemon, optional Docker, multi-node. Third-party comparison reports ~100–200 MB for Web+Daemon.
- **Strengths:** lightweight feel, modern UI, distributed daemon, instance model.
- **Weaknesses:** Node runtime residency; generic; limited Minecraft-specific depth in what I found.

### PufferPanel
Go, Apache-2.0, **SQLite by default**, installed from a single package; Docker optional.
- **Strengths to learn from:** small, easy to deploy, sensible defaults — validates our "Go + SQLite" direction.
- **Weaknesses:** smaller feature set; generic.

### AMP (CubeCoders)
Proprietary, paid license, 300+ games, no Docker (managed processes with resource limits).
- **Strengths to learn from:** polished UX, crash detection with auto-restart, update management, resource limits.
- **Weaknesses:** proprietary, heavier panel, closed plugin system; irrelevant breadth for us.

### Ecosystem components worth integrating rather than rebuilding
| Component | Role | Our approach |
|---|---|---|
| **spark** | Profiler (CPU/memory/tick) | Drive via commands; save reports to file; serve in panel (WLD-4) |
| **Chunky** | World pre-generation | Status/control through command path (WLD-3) |
| **BlueMap** (or similar) | 3D web map | Offline scheduled render + static serving, not a resident service (WLD-5); verify 1.20.1 Fabric support |
| **LuckPerms** + fabric-permissions-api | In-game permissions | Detect and display; do not replace. Panel RBAC ≠ in-game permissions |
| **Modrinth API** | Mod metadata, hash lookup | Update discovery (MOD-3) |

## 3. Feature matrix

| Capability | Crafty 4 | Pterodactyl / Pelican | MCSManager | PufferPanel | AMP | **This design** |
|---|---|---|---|---|---|---|
| Idle footprint | ◐ ~250–400 MB (3rd-party) | ❌ ~1.5–2 GB+ (3rd-party) | ✅ ~100–200 MB (3rd-party) | ✅ small | ◐ heavier | 🎯 ≤ 50 MB (P0) |
| Runtime dependencies | Python | PHP, DB, Redis, Docker | Node.js | none (Go) | .NET/proprietary stack | 🎯 none beyond the binary + restic + Java |
| Single static ARM binary | ❌ | ❌ | ❌ | ✅ | ❌ | 🎯 |
| Web console | ✅ | ✅ | ✅ | ✅ | ✅ | 🎯 (P1) |
| Console independent of panel lifecycle | ? | ✅ (container) | ? | ? | ? | 🎯 systemd-owned process (P1) |
| File manager + editor | ✅ | ✅ | ✅ | ✅ | ✅ | 🎯 with versioned saves & path jail (P1) |
| Schedules | ✅ | ✅ | ✅ | ✅ | ✅ | 🎯 with warning ladder (P1) |
| Backups | ✅ | ✅ (local, S3) | ✅ | ✅ | ✅ | 🎯 consistent, dedup, verified, test-restore (P1) |
| Backup integrity checks + test restore | ? | ? | ? | ? | ? | 🎯 (P1) |
| Off-box encrypted backups | ◐ | ✅ S3 | ? | ? | ◐ | 🎯 (P3) |
| Per-server RBAC | ✅ | ✅ subusers | ✅ | ✅ | ✅ | 🎯 + path scopes + risk tiers (P1) |
| 2FA / passkeys | ? | ✅ TOTP | ? | ◐ | ✅ | 🎯 TOTP + WebAuthn (P0) |
| Tamper-evident audit log | ? | ◐ activity log | ? | ? | ◐ | 🎯 hash-chained (P0) |
| Players-online guard on restart | ❌ | ❌ | ❌ | ❌ | ◐ | 🎯 (P1) |
| Mod inventory (Fabric-aware) | ◐ file list | ❌ | ❌ | ❌ | ❌ | 🎯 (P0) |
| Mod dependency/compat analysis | ❌ | ❌ | ❌ | ❌ | ❌ | 🎯 (P3) |
| Mod update discovery/staged install | ❌ | ◐ egg scripts | ❌ | ❌ | ◐ | 🎯 (P3) |
| Live player stats (pos/health/XP) | ◐ | ❌ | ◐ | ❌ | ◐ | 🎯 bridge (P2) |
| **Inventory/ender-chest view** | ❌ | ❌ | ❌ | ❌ | ❌ | 🎯 (P2) |
| **Safe live inventory editing** | ❌ | ❌ | ❌ | ❌ | ❌ | 🎯 CAS + undo (P2) |
| TPS/MSPT from inside the server | ◐ via commands | ❌ | ❌ | ❌ | ◐ | 🎯 (P2) |
| Spark / Chunky integration | ❌ | ❌ | ❌ | ❌ | ❌ | 🎯 (P3) |
| Map | ❌ | ❌ | ❌ | ❌ | ❌ | 🎯 offline-rendered (P3) |
| MCP / AI interface | ❌ | ❌ | ❌ | ❌ | ❌ | 🎯 read-only P0, propose/approve P4 |
| Out-of-band approval for AI actions | n/a | n/a | n/a | n/a | n/a | 🎯 (P4) |
| Multi-node / multi-game | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ **non-goal** |
| Container isolation | ❌ | ✅ | ◐ | ◐ | ❌ | ◐ systemd sandboxing instead (ADR-006) |

"❌/?" for other panels reflects what I could not find in the sources reviewed; several may exist as plugins or newer releases. The point is the *direction*: generic panels optimize for breadth of games, which is exactly what we deliberately trade away for Minecraft depth.

## 4. Where we deliberately differ

| Choice | Industry norm | Ours | Why |
|---|---|---|---|
| Who owns the game process | The panel/daemon | **systemd** | Panel upgrades, crashes and compromises cannot kill the server (ADR-002) |
| How commands reach the game | stdin pipe or RCON | **Fabric bridge over a Unix socket** (+ validated stdin fallback) | No network-exposed credentials; richer, typed, permission-checked operations (ADR-005/006) |
| Player data edits | Edit `.dat` files or give commands | **Server-side mod, CAS, undo** | Editing NBT for an online player is overwritten or corrupts state |
| Isolation | Docker | **systemd sandboxing + separate users + polkit scoped to units** | Docker adds RAM, a root daemon and complexity for one server |
| AI safety | Not applicable | **Propose → human approves in UI** | A model can set `confirm: true` itself, so in-band flags are not a control (ADR-009) |
| Backups | Full archives | **Chunk-dedup + verified + test-restore** | Region files change partially; storage and bandwidth are constrained |

## 5. Gaps and risks in the research

- Feature claims for AMP and Pelican beyond what their pages state were not verified hands-on.
- Fabric 1.20.1 is an older target; some tools (map, newer Spark features) may need pinned older releases. Compatibility spike required per tool.
- "Nobody offers X" statements are bounded by my search depth; before marketing any claim as unique, re-verify.

## 6. Sources consulted (2026-12-18)

- Crafty Controller 4 changelog (GitLab, v4.0.20) and Crafty hosting/feature pages.
- "Pterodactyl vs Crafty vs MCSManager: Minecraft panel comparison 2026" (mineguard.pro) — resource figures, stacks.
- "Best self-hosted game server panels in 2026" (dev.to) and "Game server panels compared" (supercraft.host wiki, updated 2026-10-04) — Pterodactyl/Pelican/PufferPanel architecture, licensing, CVE-2025-49132.
- Awesome Fabric server mods list; Modrinth server-mods collection (spark, Chunky, LuckPerms, BlueMap, Essential Commands).
- Model Context Protocol specification: Authorization (2025-06-18, latest and draft) — OAuth 2.1, RFC 9728 metadata, RFC 8707 resource indicators, token audience binding.
