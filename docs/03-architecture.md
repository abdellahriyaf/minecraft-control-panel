# 03 — Proposed Architecture

**Status:** Draft v0.2 · **Date:** 2026-12-18
Rationale and alternatives for each choice are in [05-decisions.md](05-decisions.md) (ADR numbers in parentheses). Names, paths and ports below are **illustrative placeholders**; final values come from the baseline audit.

## 1. Context

```mermaid
flowchart LR
  subgraph Internet
    B[Browser]
    C[Claude / MCP client]
  end
  subgraph Oracle ARM VM - Ubuntu 24.04
    N[Nginx + TLS<br/>existing]
    subgraph panel_user [user: mcpanel]
      P[panel<br/>Go binary + SQLite + embedded SPA]
    end
    subgraph mc_user [user: minecraft]
      M[Fabric 1.20.1 server<br/>systemd unit]
      BR[bridge mod<br/>in-JVM]
    end
    SD[systemd + polkit]
    R[restic]
    CR[Crafty<br/>kept as fallback]
  end
  OFF[(Off-box backup storage)]
  B -->|HTTPS| N
  C -->|HTTPS /mcp| N
  N -->|127.0.0.1| P
  P <-->|Unix socket| BR
  BR --- M
  P -->|D-Bus, polkit-scoped| SD
  SD --> M
  P -->|exec, limited scope| R
  R --> OFF
  P -. read-only until cutover .-> CR
```

Key properties: only Nginx faces the internet; the browser UI and Crafty remain behind the management network gate; `/mcp` is a separate Nginx ingress with its own connector-source allowlist, scoped-token authentication and rate limits; the panel listens on loopback; **no RCON**; the panel cannot run arbitrary commands or sudo; the game process is owned by systemd, not the panel. Anthropic's current published outbound ranges (or a supported MCP tunnel) are used only for the remote connector route, never as the sole authentication control. See the security model's network launch gate and [Anthropic's official IP address documentation](https://platform.claude.com/docs/en/api/ip-addresses).

## 2. Components

| Component | Tech | Runs as | Responsibility |
|---|---|---|---|
| **panel** | Go, single static `linux/arm64` binary; SQLite (pure-Go driver, WAL); embedded Svelte SPA (ADR-001/003/004) | `mcpanel` (no login shell, no sudo) | HTTP/JSON API, SSE streams, auth/RBAC, audit, scheduler, metrics sampler, backup orchestration, mod manager, MCP endpoint |
| **bridge mod** | Fabric 1.20.1, Java 17, server-side only (ADR-005) | inside the Minecraft JVM | Live player/inventory/world data, command execution, log tap, TPS/MSPT, save control |
| **Minecraft** | Fabric Loader + Fabric API, Java 17 arm64 | `minecraft` via `minecraft@<instance>.service` | The game |
| **systemd + polkit** | existing OS facilities (ADR-006) | root (OS) | Lifecycle control; polkit rule lets `mcpanel` manage *only* named units |
| **restic** | external Go binary, pinned + checksum-verified (ADR-008) | `mcpanel` (read access to instance dir via group) | Dedup, encryption, retention, integrity checks |
| **Nginx** | existing | `www-data` | TLS, HSTS, security headers, SSE-friendly proxy settings, rate limits |
| **Crafty** | existing | existing | Fallback until acceptance; never co-manages a server with the panel (ADR-010) |

No Redis, no MySQL/Postgres, no message broker, no Docker, no Node/Python/PHP at runtime. Build tooling (Node for the SPA, Gradle for the mod) is CI-only.

## 3. Process and permission layout

| Identity | Can do | Cannot do |
|---|---|---|
| `mcpanel` | Read/write panel state dir; read instance data through `mcdata`; write only approved instance subpaths through explicit per-path ACLs; control *named* systemd units through polkit; connect to the bridge socket | sudo, shell, bind <1024, write outside its dirs/ACLs, read other users' homes, read Crafty secrets |
| `minecraft` | Run the game; write instance dir | Read panel DB, secrets, or backup repo keys |
| root | Owns units and polkit rules (installed once by the admin, not by the panel) | — |

Systemd hardening for the panel unit (no code here, just the intent): `NoNewPrivileges`, `ProtectSystem=strict`, `ProtectHome`, `PrivateTmp`, `ReadWritePaths` limited to panel state + instance dir, empty `CapabilityBoundingSet`, `RestrictAddressFamilies` to unix/inet, `SystemCallFilter=@system-service`, `MemoryMax` and `CPUQuota` safety caps. Hardening for the game unit is **tested separately** (JVM tolerates less than a typical service); stricter settings are added only after soak tests.

Honest limitation: a file manager needs write access to the instance dir, so a compromised panel could damage worlds. Candidate path boundary: Go's `os.Root` (or an equivalent dirfd-based API) to prevent `..` and symlink escapes. Go documents that `os.Root` does **not** block bind-mount traversal, `/proc` special files, or Unix device files; additional mount/layout controls and explicit file-type checks are therefore required. Do not describe this as `openat2(RESOLVE_BENEATH)` equivalence. Validate the exact Go version, kernel, operation set, symlink behavior, concurrent-rename behavior, bind mounts, special files and archive extraction in a dedicated spike. See [Go's os.Root design notes](https://go.dev/blog/osroot) and [the os package contract](https://pkg.go.dev/os#Root). Other mitigations: deny-lists, role-scoped paths, mandatory versioned copies and immutable off-box backups (security model §7).

## 4. Key data flows

### 4.1 Console and logs
```mermaid
sequenceDiagram
  participant UI as Browser
  participant P as panel
  participant BR as bridge (in JVM)
  UI->>P: GET /api/v1/instances/x/console (SSE)
  P->>BR: subscribe(log) over Unix socket
  BR-->>P: log lines (batched ≤ 250 ms)
  P-->>UI: SSE events (+ backlog from ring buffer)
  UI->>P: POST /console/exec {cmd}
  P->>P: RBAC + command class + audit
  P->>BR: exec(cmd) → runs on server thread
  BR-->>P: result lines
```
- Log tap: a log4j appender in the mod. When the mod is absent (server down, crash loop), the panel tails `latest.log` and reads the journal.
- Backlog: bounded ring buffer in memory (e.g. last 2 000 lines); history from files on demand. **Nothing is sampled, parsed or sent when no subscriber exists.**

### 4.2 Live inventory edit (the dangerous one)
1. UI loads the player's inventory snapshot; each slot carries a **version hash** (item id + count + NBT hash).
2. User edits; UI sends `{player uuid, ops:[{slot, expected_hash, new_item|remove|move}], reason}`.
3. Panel checks `players.inventory.edit`, tier (T3) → **step-up auth**, writes an audit "intent" row.
4. Bridge executes **on the server thread** in one tick: for each op verify `expected_hash` matches *right now*; if any mismatch → abort the whole transaction (nothing applied) and return the fresh snapshot.
5. Item validity: registry lookup (including modded items), NBT size ceiling, stack-size rule (override requires explicit flag and permission), enchantment/attribute sanity checks, banned-item list.
6. On success the bridge returns before/after; panel stores both in audit and offers **Undo** for a bounded time (undo is itself a CAS transaction; fails safely if the player changed the slots since).
7. Offline player + server running: same path; bridge loads/saves the player through the server's own player-data APIs. Offline player + server stopped: panel edits the `.dat` using an NBT library after a per-file backup and an exclusive lock (refuses if the server unit is active).

Never: write `playerdata/*.dat` for an online player; edit while the server is mid-save without the save-off protocol; apply partial transactions.

### 4.3 Backup
1. Panel acquires an instance-level job lock; checks free disk and players-online policy.
2. Before the backup, maintain an inventory of persistent state owned by installed mods: world-region data, files under the instance, and any external stores (for example, a separate permissions database).
3. `bridge.save_off()` → `save-all flush` (bounded wait) → **watchdog armed in the mod**: if the panel does not confirm within *T* seconds the mod runs `save-on` by itself. This quiesces vanilla world saves; it does **not** automatically quiesce external mod databases or arbitrary mod-owned files.
4. Panel runs restic under a transient systemd scope with `Nice`, `IOWeight`, `CPUQuota`; backs up the selected scope. For each external store, use a documented mod-specific quiesce hook or database-native consistent dump. Otherwise mark that store best-effort/inconsistent or exclude it from the consistent set; never label the entire instance consistent by implication.
5. `bridge.save_on()` always runs in a `finally` path; failure to re-enable saves raises a critical alert.
6. Record snapshot id, size, duration, file counts and a per-store consistency result; schedule an integrity check (`restic check`, with a rotating `--read-data-subset`) and a periodic **test restore** into a scratch dir with a lightweight sanity check (`level.dat` parses, region files readable, mod-specific checks where available).
7. Retention (`forget --prune`) runs separately, never in the same window as a restore, and keeps the last *N verified* snapshots.

If the server is stopped, the bridge save-control steps (3 and 5) are skipped because the files are quiescent; the mod-state inventory and backup consistency checks still apply.

### 4.4 Restore
Dry-run listing → automatic pre-restore snapshot of current state → server stopped (with players-online guard) → restore into a **staging dir on the same filesystem** → verify → atomic rename swap, old dir kept until the operator confirms the server boots and a retention timer elapses → rollback = swap back.

### 4.5 MCP proposal/approval
```mermaid
sequenceDiagram
  participant AI as Claude (MCP)
  participant P as panel
  participant H as Human (UI)
  AI->>P: tool restart_server {reason}
  P->>P: token scope + RBAC + risk tier
  P-->>AI: {status: pending_approval, id, expires}
  P-->>H: notification + Pending approvals screen (diff, players online, undo plan)
  H->>P: Approve (session + step-up if T3+)
  P->>P: execute via same service layer, audit source=MCP, approver=H
  P-->>AI: (poll/notification) result
```
The agent can neither approve nor skip approval; approval requires a browser session of a human with sufficient permission. The approval screen displays the current online-player list and relevant live server state, not only the proposal-time snapshot. At approval and again immediately before execution, the service re-checks the action's preconditions (including players-online policy, server state, token/session validity, required backup and target version). If any safety-relevant state changed, reject the stale proposal and require a fresh proposal; parameter-hash equality alone is not enough. Read-only tools execute immediately.

## 5. Data model (SQLite, WAL)

Core tables: `users`, `credentials` (password hash, TOTP secret *encrypted*, WebAuthn keys), `sessions`, `roles`, `role_permissions`, `user_roles` (with optional instance scope), `api_tokens` (hash only; scopes; expiry; last-used), `instances`, `schedules`, `jobs` (state machine: queued/running/succeeded/failed/cancelled), `backups` (snapshot metadata, verification status), `mods` (cached manifest + hashes), `players` (uuid, last-known name, first/last seen), `sessions_play` (join/leave), `player_notes`, `metrics_1m`/`metrics_1h` (downsampled), `alerts`, `pending_actions` (MCP proposals), `audit_log` (hash-chained), `settings`, `schema_migrations`.

Rules: UTC timestamps; UUIDs for ids; forward-only migrations with automatic pre-migration DB backup; DB file mode 0600; secrets at rest encrypted with a key from systemd credentials (`LoadCredential`), never in the DB or repo; foreign keys on; single writer goroutine (SQLite) to avoid lock contention.

High-rate data (raw 2 s metrics, log lines) stays in memory ring buffers; only downsampled aggregates are persisted (1 min for 7 days, 1 h for 12 months).

## 6. API surface

- `/api/v1/*` JSON REST; `OpenAPI` spec generated and checked into the repo.
- `/api/v1/events` SSE for dashboard, console, jobs, alerts (ADR-007). Commands are plain POSTs.
- `/mcp` Streamable HTTP MCP server, **thin adapter over the same service layer** — no business logic of its own, so RBAC, audit and redaction cannot diverge.
- `/healthz` (unauthenticated, minimal), `/metrics` (optional, loopback-only).
- Every handler: authenticate → authorize (permission + scope + tier) → validate → service call → audit. A lint/test fails the build if a route lacks an explicit permission declaration.

## 7. Frontend

Svelte SPA compiled to static assets embedded in the binary (`go:embed`), served with long-cache hashed filenames. Bundle budget enforced in CI. Heavy parts are lazy chunks: terminal (xterm.js), editor (CodeMirror 6), charts (uPlot-class lightweight lib), map viewer. No third-party scripts/fonts/CDNs (strict CSP, no inline scripts). Accessible, responsive, dark/light.

## 8. Monitoring pipeline

- Sources: `/proc/stat`, `/proc/meminfo`, `/proc/net/dev`, `statfs`, and the minecraft unit's cgroup v2 files (`cpu.stat`, `memory.current`, `io.stat`) — no external agents.
- Sampler cadence: **30 s** with no subscribers (history only), **2 s** when ≥ 1 live viewer, back-off when the tab is hidden (the SPA pauses its stream on `visibilitychange`).
- TPS/MSPT/entities/chunks pushed by the bridge on the same cadence, only if subscribed or sampling is due.
- Alert evaluation runs on the 30 s history tick; notifications rate-limited and de-duplicated.

## 9. Mod management design

Read jars as ZIPs (no execution), parse `fabric.mod.json`, compute SHA-1/512, build the dependency graph (including `breaks`/`conflicts`, `depends` on `fabricloader`, `minecraft`, `java`). Update lookup by hash via Modrinth (batched, cached, ETag, daily). Install flow: download to quarantine → verify hash and size → static checks → *stage* in `mods.pending/` → apply **only during the next restart**, keeping the previous jar and a manifest for one-click rollback. Optional boot test of the staged set on the test instance. Fabric cannot hot-swap jars; the UI never implies otherwise.

## 10. World, map and performance tools

- World/datapack info read-only from files (`level.dat` NBT, directory scans) — no server needed.
- Chunky and Spark are exposed only through typed, task-scoped wrappers with strict argument validation, explicit operation allowlists and resource guards; neither is passed through raw generic-console execution. Spark reports are saved to file and rendered in-panel (avoids uploading world performance data to a public service).
- Map: external renderer run on a schedule as a transient low-priority unit, output served as static files behind panel auth; **no resident map process** (a resident renderer would cost RAM/CPU continuously). Whether BlueMap's CLI supports our exact 1.20.1 Fabric setup is a spike item.

## 11. Deployment, migration and rollback

### Layout (illustrative)
`/opt/mcpanel/` binary (root-owned, read-only) · `/var/lib/mcpanel/` DB, keys, job state (0700) · `/srv/minecraft/<instance>/` game dirs (group `mcdata`, setgid) · `/etc/systemd/system/minecraft@.service` and `mcpanel.service` · `/etc/polkit-1/rules.d/` one rule for named units · Nginx vhost for the panel on its own hostname/path and ports. Both service identities use the intended `mcdata` group for shared read access. Use `UMask=0027` (or equivalent) so newly created files are group-readable but not group-writable by default; grant the `mcpanel` user explicit access only through per-directory ACLs on approved writable paths, including default ACLs for descendants where needed. Verify files created by both services, restic reads, and panel writes during the test-instance audit; never use group-wide write access as a shortcut or world-writable permissions.

### Staged migration (never a big bang)
1. **Parallel, read-only on production.** Panel runs beside Crafty with its own user and loopback port. It reads logs, mods, worlds and metrics; it does *not* start/stop the production server. Everything mutating is exercised on a **test instance** (copy of the world, different port, own unit).
2. **Bridge soak on test instance.** Then on production only after sign-off; installing the mod is a normal, backed-up mod change with a rehearsed removal.
3. **Backups first.** Panel backups run in parallel with Crafty's for at least three verified cycles, including a test restore.
4. **Cutover (maintenance window, players informed).** Verified backup → stop server in Crafty → start via `minecraft@prod.service` → verify (TPS, players can join, backups run) → Crafty's server definition left **stopped** (two supervisors must not manage one server).
5. **Rollback** (rehearsed, < 15 min): stop systemd unit → start the same server from Crafty → panel returns to read-only. Data layout is unchanged between the two, which is why the game directory is not moved or restructured at cutover.
6. **Retire Crafty** only after the acceptance criteria and a cool-down period; keep its data dir archived.

### MCP bridge migration
Run the new `/mcp` read-only tools beside the existing bridge. Compare tool-by-tool (status, mods, logs, health, file list/read → retained as typed, redacted, path-jailed tools). **Do not carry over the SSH command tool.** Cut Claude's connector to the new endpoint, then decommission the old bridge and rotate its bearer token (assume the old token is compromised by history).

## 12. Failure modes

| Failure | Effect | Handling |
|---|---|---|
| Panel crashes/upgrades | None on game | systemd restarts panel; bridge reconnects; jobs resume or fail cleanly |
| Bridge mod crashes/throws | Must not crash server | All entry points catch/log; kill-switch config; server-thread work bounded per tick |
| Panel disappears mid-backup | Saving left off | Mod watchdog restores `save-on`; critical alert |
| Disk full | Server/world risk | Pre-flight space checks; alert at thresholds; backups refuse to start below reserve |
| Restore fails midway | Production data safe | Staging + atomic swap; old dir retained |
| SQLite corruption | Panel state loss | WAL + nightly DB snapshot; game unaffected; rebuild from snapshot |
| Clock skew | TOTP/cert/token issues | Alert if NTP unsynced |
| Mod update breaks boot | Server down after restart | Previous jars kept; automatic rollback prompt; test-instance boot test |
| Panel compromise | Possible file damage | Scoped permissions, path jail, off-box immutable backups, audit, token revocation |

## 13. Observability of the panel itself

Structured JSON logs to journald; no PII beyond usernames; log levels dynamic; internal counters (`/metrics`, optional); self-check page showing socket/bridge status, schema version, last backup verification, clock sync, disk reserve.

## 14. Spikes required before freezing designs

1. systemd: `StandardInput` options for the fallback console vs. relying on the bridge only (ADR-006).
2. Bridge: tick-time accessors and Log4j appender on 1.20.1 mappings; per-tick budget measurements; player-data load/save for offline players via server APIs.
3. Item NBT validation rules and a corpus of real modded items from this server's mod set.
4. restic memory/CPU on ARM against the real world size; `GOGC`/`GOMAXPROCS` tuning; compare with zstd tar baseline.
5. BlueMap (or alternative) offline render on 1.20.1 Fabric with this mod set.
6. Polkit rule syntax for unit-name scoping on Ubuntu 24.04's polkit version.
7. Nginx SSE and long-lived stream settings with the existing config.
8. File-jail spike: test Go `os.Root` on the target Linux/Go versions for `..`, symlink escape, concurrent rename/race cases, bind mounts, `/proc`, device files, chmod/chown/chtimes, and archive extraction; document residual limits and mount restrictions before enabling file writes.
