# 05 — Decision Log (ADRs)

**Status:** Draft v0.2 · **Date:** 2026-12-18
Format: Context → Options → Decision → Trade-offs → Revisit if. Status is **Proposed** until the owner approves this PR. Changing an accepted ADR requires a new ADR that supersedes it.

---

## ADR-001 — Backend direction: Go, single static binary (provisional)
**Context.** One ARM VM where Java wants most of the RAM; target idle ≤ 50 MB; simple deployment; the brief says the stack must be chosen against measured overhead.
**Options.** Go · Rust · Node.js (TypeScript) · Python (as Crafty) · PHP (Pterodactyl).
**Provisional direction.** Prototype Go with `CGO_ENABLED=0`, cross-compiled for `linux/arm64`; this is not a frozen stack decision until measured on the target ARM environment.
**Trade-offs.**
- (+) Static binary, tiny runtime, mature stdlib HTTP/TLS/crypto, goroutines suit many streams, strong `systemd`/D-Bus libraries, official MCP SDK exists (maturity to confirm), fast iteration.
- (−) Rust could idle slightly lower and has stronger compile-time guarantees; Go's GC adds a few MB and rare pauses (irrelevant here). Node/Python/PHP would cost 100 MB+ and a runtime to patch.
**Validation gate.** Build a minimal static prototype (HTTP endpoint, SQLite access, one live stream) and measure idle/active RSS and CPU on the target ARM host against spec §3. Record toolchain and test conditions. Freeze Go only if the budgets pass or the Owner accepts a documented deviation; otherwise benchmark Rust before choosing.
**Revisit if.** Measurements miss the budget with no cheap fix, or the MCP/OAuth library situation makes Go materially worse.

## ADR-002 — The panel does not own the Minecraft process
**Context.** Some panel designs launch the game as a child process, which can couple the panel lifecycle to the game lifecycle. Whether Crafty does this in the current deployment is unverified and must be checked in the read-only baseline audit.
**Options.** (a) Panel as parent process · (b) tmux/screen · (c) Docker · (d) **systemd unit owned by the OS**.
**Decision.** (d): `minecraft@<instance>.service`; the panel is a client of systemd.
**Trade-offs.**
- (+) Panel failure or update cannot stop the game; systemd gives crash detection, restart policy, cgroup accounting (cheap metrics), sandboxing and clean `journald` logs.
- (−) Console I/O is no longer a trivial stdin pipe — solved by the bridge (ADR-005) plus a validated fallback (ADR-006); a root-installed unit and polkit rule are one-time setup the panel cannot do itself (a feature, not a bug).
**Revisit if.** Spike shows no acceptable fallback console path and the bridge alone is judged too risky as a single dependency.

## ADR-003 — Storage: SQLite (WAL), pure-Go driver
**Context.** Users, settings, audit, jobs, metadata, downsampled metrics; single node.
**Options.** SQLite · PostgreSQL/MariaDB · embedded KV (Bolt/Badger) · flat files.
**Decision.** SQLite in WAL mode via a pure-Go driver (no CGO), single-writer pattern.
**Trade-offs.**
- (+) Zero service, trivial backup (online backup API), ACID, easy migrations, matches PufferPanel's approach.
- (−) Pure-Go driver is slower than the C library (irrelevant at this write rate); one writer; no network access (not needed).
**Revisit if.** Multi-node or heavy concurrent writes become a requirement (explicit non-goal today).

## ADR-004 — Frontend direction: Svelte SPA, embedded static assets (provisional)
**Context.** Fast, light UI; mobile-friendly; no extra runtime; the compressed dashboard-route budget is ≤ 200 KB.
**Options.** Svelte · React/Next · Vue · HTMX + server templates · Preact.
**Provisional direction.** Prototype a Svelte 5 route compiled to static files and embedded via `go:embed`; lazy-load heavy widgets and use no CDN dependencies. Do not freeze the frontend choice until its measured bundle passes spec §3.
**Trade-offs.**
- (+) Small bundles and runtime, simple deployment, strict CSP possible, good fit for live-updating UIs.
- (−) Smaller ecosystem than React; contributor pool and AI-assisted coding familiarity are somewhat lower; an SPA needs care for SEO (irrelevant) and for XSS discipline (mitigated by escape-by-default rules).
- HTMX would be even lighter but makes the console, charts and inventory editor awkward.
**Validation gate.** Measure the compressed initial dashboard route in CI and confirm it is ≤ 200 KB; record the result. Freeze Svelte only if it passes or the Owner accepts a documented deviation. If it fails, compare a leaner Svelte configuration with HTMX/server-rendered alternatives; choose from measured output, not an assumed framework size.
**Revisit if.** The measured bundle misses the budget or usability/accessibility tests fail.

## ADR-005 — Minecraft integration: server-side Fabric "bridge" mod
**Context.** Live players, inventories, TPS and safe edits need access to in-memory game state; editing `.dat` files of online players is unsafe (the server overwrites them, or state diverges).
**Options.** (a) Offline NBT editing · (b) vanilla commands only (`data`, `item`, `give`) · (c) RCON + commands · (d) Spark/other existing mods only · (e) **custom server-side mod**.
**Decision.** (e), minimal and event-driven, communicating over a local Unix socket; (b)/(a) only as constrained fallbacks (offline edits only when server stopped).
**Trade-offs.**
- (+) Typed, permission-checked, atomic operations; CAS inventory edits; accurate TPS/MSPT; no network credentials; log tap for the console.
- (−) We maintain a mod tied to MC 1.20.1/Fabric; any mod bug runs *inside* the game JVM (mitigated: catch-all boundaries, bounded work, read-only mode, kill switch, soak on test instance); upgrades to newer Minecraft need porting.
**Revisit if.** Maintenance burden outweighs value, or an existing mature mod exposes equivalent safe APIs.

## ADR-006 — No RCON, no sudo, no arbitrary shell; systemd + polkit scoped to named units
**Context.** The brief forbids exposing RCON and unrestricted sudo/shell. The panel still needs start/stop/restart.
**Options.** (a) sudoers rules · (b) setuid helper binary · (c) root helper daemon · (d) **systemd D-Bus with a polkit rule restricted to specific units and verbs** · (e) Docker socket.
**Decision.** (d). RCON stays disabled. Console commands go via the bridge; if the mod is unavailable, a fallback uses logs for read and, **only if validated in a spike**, a systemd stdin socket for write.
**Trade-offs.**
- (+) No new privileged code to write or audit; permission is declarative and narrow; panel runs unprivileged.
- (−) Polkit rule syntax is fiddly and version-dependent; D-Bus adds a dependency; fallback write path may not be feasible, meaning commands are unavailable while the mod/server is down (acceptable: nothing to command if the server is down).
- Rejected: sudoers (easy to over-grant, string-based), root helper (new privileged attack surface), Docker socket (root-equivalent).
**Revisit if.** Polkit scoping proves impossible on Ubuntu 24.04; then a minimal helper with a fixed verb set and no arguments beyond unit name is the fallback design.

## ADR-007 — Streaming: SSE for server→client, POST for commands; no WebSocket in v1
**Context.** Live logs, metrics, job progress; must work behind the existing Nginx; minimize idle cost.
**Options.** Polling · WebSocket · SSE.
**Decision.** SSE with `Last-Event-ID` resume; commands as normal authenticated POSTs; SPA pauses streams when the tab is hidden.
**Trade-offs.**
- (+) Plain HTTP, proxies cleanly, auto-reconnect, easy auth/CSRF reuse, cheaper than polling.
- (−) Unidirectional; per-command POST overhead (negligible); browsers cap concurrent HTTP/1.1 connections per origin (HTTP/2 via Nginx resolves).
**Revisit if.** We need low-latency bidirectional terminals (e.g. an interactive PTY) — not planned.

## ADR-008 — Backups: restic as the engine behind an interface; consistency via the bridge
**Context.** World files are large, change partially, storage and bandwidth are constrained, and backups must be consistent, encrypted, verifiable, and ideally off-box.
**Options.** (a) tar+zstd fulls · (b) rsync `--link-dest` snapshots · (c) restic (or borg) · (d) build our own chunk-dedup store · (e) filesystem snapshots (LVM/btrfs).
**Decision.** (c) restic, pinned and checksum-verified, invoked with fixed argv under a transient resource-limited systemd scope. The panel owns scheduling, consistency (`save-off`/flush/`save-on` with mod-side watchdog), retention policy, verification and the UI. A tar.zst export exists only for portability.
**Trade-offs.**
- (+) Mature dedup, encryption, integrity checks, many remote backends including S3-compatible and SFTP; far less storage than full archives; no custom crypto.
- (−) External binary to track; memory use can be notable on big repos and needs tuning on ARM; restore is slower than untarring one file; we depend on its repository format.
- (a) is simplest but storage-heavy; (b) dedups at file level only (region files rarely identical); (d) is a large, risky build; (e) not available on a typical ext4 volume.
**Revisit if.** Measured CPU/RAM impact on TPS is unacceptable (then fall back to zstd fulls on a quieter schedule), or restic's licensing/format changes.

## ADR-009 — MCP mutations are propose → human-approve, out of band
**Context.** The brief requires "confirmation gates"; the existing bridge exposes SSH command execution.
**Options.** (a) in-band `confirm: true` parameter · (b) model asks the user in chat · (c) allowlist of "safe" mutations auto-executed · (d) **pending action approved by a human in the panel**.
**Decision.** (d), with T4 operations unavailable via MCP at all, and no arbitrary-command tools.
**Trade-offs.**
- (+) The agent cannot approve itself even if prompt-injected; the human sees the concrete action, diff and undo plan; approvals are audited with the approver.
- (−) Friction: Claude cannot complete an operation autonomously; latency while waiting; needs notifications and a polished approvals UI. (b) is weaker because chat is exactly the channel an injected prompt can influence; (a) is a switch the model flips.
**Revisit if.** The owner wants limited autonomy for specific low-risk actions; add per-tool "auto-approve" only for T2, with explicit opt-in, spend/rate caps and audit.

## ADR-010 — Run beside Crafty; read-only on production until cutover; one supervisor per server
**Context.** The brief demands incremental migration and Crafty as fallback; two supervisors managing one server would conflict (double start, port clashes, file races).
**Decision.** Until cutover the panel manages only a **test instance**; on production it reads logs/mods/worlds/metrics. Cutover is a rehearsed maintenance-window procedure; rollback returns control to Crafty without moving data.
**Trade-offs.**
- (+) No risk to production data during development; mutating features tested for real.
- (−) Production lifecycle/backup features cannot be exercised on production until late; the test instance may drift from production (mitigate by refreshing from a verified backup, which doubles as a restore test).
**Revisit if.** Never relax the "one supervisor" rule; the schedule can change.

## ADR-011 — Authentication: local accounts with passkeys/TOTP; OAuth 2.1 only as an MCP resource server
**Context.** Small user base; strong security; MCP spec expects OAuth 2.1 for HTTP transports.
**Options.** Local only · external IdP (OIDC) · panel as OAuth server for MCP.
**Decision.** Local accounts + WebAuthn/TOTP; static scoped tokens for MCP first (M1), OAuth 2.1 resource-server mode in M5. OIDC login for humans is deferred.
**Trade-offs.**
- (+) No external dependency; tight control; scoped tokens are quick to ship.
- (−) We own account recovery and password storage; implementing an OAuth authorization server is real work (use a vetted library rather than hand-rolling).
**Revisit if.** More than a handful of users appear, or the owner already runs an IdP.

## ADR-012 — Metrics: in-process sampling, tiered retention, demand-driven cadence
**Decision.** Read `/proc` and cgroup v2 files directly; keep raw samples in RAM rings; persist 1-minute (7 d) and 1-hour (12 mo) aggregates; sample at 30 s with no viewers, 2 s with viewers.
**Trade-offs.** (+) No Prometheus/Grafana stack (hundreds of MB), near-zero idle cost. (−) Less flexible than a TSDB; optional `/metrics` endpoint lets the owner add Prometheus later.

## ADR-013 — Map and heavy world tools are offline, scheduled and external
**Decision.** Render maps in short-lived low-priority runs and serve static output; don't keep a resident map service; Spark reports saved locally.
**Trade-offs.** (+) No continuous CPU/RAM/storage cost; (−) map freshness lags (e.g. hourly/daily); tile storage still non-trivial (configurable limits, pruning); live player markers come from the bridge via a lightweight overlay.
**Revisit if.** Owner wants real-time map more than resource savings.

## ADR-014 — Mod management is staged, hash-verified and applied only at restart
**Decision.** Never hot-swap jars; stage + verify + apply at restart; keep previous jars; optional boot test on the test instance; notification-only update checks.
**Trade-offs.** (+) Safe, reversible. (−) Slower than one-click auto-update; boot test costs RAM/CPU on demand (run only when requested).

## ADR-015 — Single instance model with multiple instances allowed; multi-node and multi-game are non-goals
**Trade-offs.** (+) Keeps the data model simple while supporting a test instance. (−) Anyone wanting a fleet should use Pterodactyl/Pelican; adopting another loader or game later needs new ADRs.

## ADR-016 — Repo and documentation hygiene
**Decision.** Make the repo private; docs-first changes via PR; each implementation PR cites requirement IDs and ADRs; secret scanning and pre-commit hooks from the first code PR; no live hostnames, IPs, paths, or tokens in git.
**Trade-offs.** (+) Reduces accidental disclosure of the production topology. (−) A private repo limits community review; a sanitized public mirror can come later.

---

## Cross-cutting trade-offs, in one place

| Tension | We chose | Cost we accept |
|---|---|---|
| Lightweight vs. isolated | systemd sandboxing + users, not containers | Weaker isolation than Docker; mitigated by hardening, backups |
| Autonomy for AI vs. safety | Human approval for every mutation | Slower AI-driven operations |
| Rich player editing vs. risk | Mod + CAS + undo, T3 step-up | A custom mod to maintain |
| Dedup/offsite backups vs. simplicity | restic engine | Extra dependency and tuning |
| Fast delivery vs. safe migration | Read-only on prod, test instance first | Late production validation |
| Single-purpose vs. extensibility | Fabric 1.20.1 only | Rework for other loaders/versions |
