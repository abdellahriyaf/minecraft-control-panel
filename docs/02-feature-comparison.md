# 02 — Feature Comparison and Research Findings

**Status:** Draft v0.2 · **Date:** 2026-12-18

## 1. Method and limits

Desk research on 2026-12-18 from project documentation, repositories, changelogs and third-party comparisons. **No panel was installed or benchmarked.** Where I could not confirm a capability I mark it `?` rather than guess. Resource figures come from third-party write-ups and are indicative; our own baseline measurement of Crafty is a Phase 0 task.

Legend: ✅ built in · ◐ partial / via add-on or workaround · ❌ not offered (as far as found) · ? not verified · 🎯 planned in this design (maturity tier in parentheses).

## 2. The panels, and what each does best

### Crafty Controller 4 (the incumbent)
Python (Tornado) monolith, free/open source (GPL-3.0), Minecraft Java and Bedrock, native processes, no Docker. Reported idle footprint roughly 250–400 MB for the panel itself in a third-party comparison.
- **Strengths to match:** per-server live console with searchable history; built-in file manager; scheduled tasks (backups, restarts, commands); one-click backups including a *run-command-before-backup* option (added in 4.0.20); granular, per-server role permissions so moderators can help "without root or sensitive credentials"; importing existing servers; one-compose-file install.
- **Potential limitations to verify:** heavy relative to a small Go/Rust binary; generic rather than Fabric-aware. Whether console/process supervision couples a Crafty restart to the game process is **not verified** here and must be checked during the baseline audit; it is not stated as an established weakness. Live inventory editing, Fabric mod lifecycle depth, and an AI interface were not confirmed in the reviewed Crafty materials.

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
| Idle footprint | ◐ ~250–400 MB (3rd-party) | ❌ ~1.5–2 GB+ (3rd-party) | ✅ ~100–200 MB (3rd-party) | ✅ small | ◐ heavier | 🎯 ≤ 50 MB (M1) |
| Runtime dependencies | Python | PHP, DB, Redis, Docker | Node.js | none (Go) | .NET/proprietary stack | 🎯 none beyond the binary + restic + Java |
| Single static ARM binary | ❌ | ❌ | ❌ | ✅ | ❌ | 🎯 |
| Web console | ✅ | ✅ | ✅ | ✅ | ✅ | 🎯 (M2) |
| Console independent of panel lifecycle | ? | ? | ? | ? | ? | 🎯 systemd-owned process (M2) |
| File manager + editor | ✅ | ✅ | ✅ | ✅ | ✅ | 🎯 with versioned saves & path jail (M2) |
| Schedules | ✅ | ? | ? | ? | ? | 🎯 with warning ladder (M2) |
| Backups | ✅ | ? | ? | ? | ? | 🎯 consistent, dedup, verified, test-restore (M2) |
| Backup integrity checks + test restore | ? | ? | ? | ? | ? | 🎯 (M2) |
| Off-box encrypted backups | ? | ? | ? | ? | ? | 🎯 (M4) |
| Per-server RBAC | ✅ | ✅ subusers | ? | ? | ? | 🎯 + path scopes + risk tiers (M2) |
| 2FA / passkeys | ? | ? | ? | ? | ? | 🎯 TOTP + WebAuthn (M1) |
| Tamper-evident audit log | ? | ? | ? | ? | ? | 🎯 hash-chained (M1) |
| Players-online guard on restart | ? | ? | ? | ? | ? | 🎯 (M2) |
| Mod inventory (Fabric-aware) | ◐ file list | ? | ? | ? | ? | 🎯 (M1) |
| Mod dependency/compat analysis | ? | ? | ? | ? | ? | 🎯 (M4) |
| Mod update discovery/staged install | ? | ? | ? | ? | ? | 🎯 (M4) |
| Live player stats (pos/health/XP) | ? | ? | ? | ? | ? | 🎯 bridge (M3) |
| **Inventory/ender-chest view** | ? | ? | ? | ? | ? | 🎯 (M3) |
| **Safe live inventory editing** | ? | ? | ? | ? | ? | 🎯 CAS + undo (M3) |
| TPS/MSPT from inside the server | ? | ? | ? | ? | ? | 🎯 (M3) |
| Spark / Chunky integration | ? | ? | ? | ? | ? | 🎯 (M4) |
| Map | ? | ? | ? | ? | ? | 🎯 offline-rendered (M4) |
| MCP / AI interface | ? | ? | ? | ? | ? | 🎯 read-only M1, propose/approve M5 |
| Out-of-band approval for AI actions | ? | ? | ? | ? | ? | 🎯 (M5) |
| Multi-node / multi-game | ❌ | ✅ | ✅ | ✅ | ✅ | ❌ **non-goal** |
| Container isolation | ❌ | ✅ | ◐ | ◐ | ❌ | ◐ systemd sandboxing instead (ADR-006) |

A `?` means the capability was not verified in the sources reviewed; it does **not** mean the product lacks it. Use `❌` only where the reviewed primary documentation explicitly establishes absence or a documented scope boundary. This matrix is intentionally conservative and should be revisited with source links before making comparative product claims.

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
