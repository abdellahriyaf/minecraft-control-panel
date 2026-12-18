# 04 — Security Model

**Status:** Draft v0.2 · **Date:** 2026-12-18
Scope: the panel, the bridge mod, host integration, backups and the MCP/AI interface. Hostnames, tokens and paths are placeholders; nothing here was verified against the live host.

## 1. Security goals

1. A compromise of any single component (browser session, API token, MCP token, panel process) must not give root, must not exfiltrate secrets, and must not silently destroy worlds or player data.
2. Every state change is attributable, reviewable and, where possible, reversible.
3. The AI agent can never perform an impactful action without a human approving it out of band.
4. Defaults are closed: nothing is public except the authenticated HTTPS endpoints.

## 2. Assets

| Asset | Why it matters |
|---|---|
| Worlds, `playerdata`, stats | Irreplaceable; integrity > confidentiality |
| Backups and repository key | Last line of defense; key loss = data loss, key theft = data exposure |
| Panel credentials, sessions, TOTP seeds, passkeys | Gate to everything |
| API/MCP tokens | Remote control; the existing bearer token is long-lived and static |
| Host root / SSH keys | Full takeover |
| Player PII (IPs, UUID↔name history) | Privacy |
| Server availability | Players depend on it |
| Audit log | Forensics; must be trustworthy |

## 3. Actors and trust boundaries

| Actor | Trust | Notes |
|---|---|---|
| Owner | High | Still protected by step-up for destructive actions (mistakes, stolen session) |
| Co-admins / moderators | Medium/limited | Least privilege; scoped paths and commands |
| Players | **Untrusted** | Their chat, names, signs, books and item NBT are attacker-controlled input to logs, UI and the AI |
| Internet attacker | Untrusted | Scans, brute force, exploits |
| AI agent | Semi-trusted, **manipulable** | Susceptible to prompt injection from logs/chat/mod descriptions |
| Mod/plugin authors, download hosts | Untrusted supply chain | Jars are code running inside the JVM |
| Crafty and the old MCP bridge | Legacy, treated as untrusted until audited | Co-resident during migration |

Trust boundaries: Internet↔Nginx · Nginx↔panel (loopback) · panel↔bridge (Unix socket) · panel↔systemd/polkit · panel↔restic/off-box storage · panel↔Modrinth (outbound) · MCP client↔panel.

## 4. Authentication

- **Passwords:** Argon2id with tuned parameters (calibrated on the ARM host), minimum length and breach-list check, no composition theatre. No default credentials; first Owner is created with a one-time bootstrap token printed on the server console at install.
- **Second factor:** WebAuthn passkeys (preferred) and TOTP, with single-use recovery codes. Owner and any role with T3+ permissions *must* enrol a second factor; enforced by policy.
- **Sessions:** server-side session records; cookie named `__Host-…`, `Secure`, `HttpOnly`, `SameSite=Strict`; idle timeout (e.g. 30 min) and absolute timeout (e.g. 12 h); rotation on privilege change; revoke-all; device list.
- **CSRF:** state-changing requests require a custom header plus per-session token and `Origin`/`Fetch-Metadata` validation. No state change via GET.
- **Brute force:** per-account and per-IP exponential back-off, uniform error messages, alerts on repeated failures. Nginx rate-limits `/auth/*`.
- **Step-up:** for T3+ actions, re-verify a second factor within the last N minutes; the UI shows what is about to change.
- **API/MCP tokens:** random 256-bit, shown once, stored only as a hash; bound to a role and tool-group scope; expiry (default ≤ 90 days), rotation, last-used tracking, optional source-IP allowlist, instant revocation. Never accepted in a query string. Tokens never grant step-up; they cannot approve their own proposals.
- **OAuth 2.1 for MCP (M5):** panel acts as an OAuth resource server per the MCP authorization spec: Protected Resource Metadata (RFC 9728), PKCE, resource indicators (RFC 8707) with **audience validation**, no token passthrough, short-lived access tokens, rotated refresh tokens. A consent screen maps the connector to a user; effective rights = user's role ∩ granted scopes.

## 5. Authorization (RBAC)

### 5.1 Model
`permission = resource.action`, granted to **roles**; users hold roles globally or per instance. Effective rights = union of the user's roles, then intersected with the credential's scope (token/session). Deny by default. Every endpoint declares its required permission and **risk tier**; a CI check fails the build if one is missing.

### 5.2 Risk tiers

| Tier | Meaning | Examples | Controls |
|---|---|---|---|
| T0 | Read, non-sensitive | status, metrics, mod list | Authenticated |
| T1 | Read, sensitive | logs, files, inventories, player IPs | Specific permission, redaction, audit |
| T2 | Low/medium-impact write | kick, whitelist, schedule edit, safe commands, config edit | Permission + audit + confirmation dialog |
| T3 | High-impact / destructive | `whitelist off`, `give`, `gamemode`, `tp`, restore, delete files/worlds, inventory edit, mod install | Permission + **step-up** + forced backup where relevant + audit; via MCP always needs human approval |
| T4 | Trust-root / internal-control commands | `op`/`deop`, `save-off`/`save-on`, manage users/roles/tokens, security settings, change polkit/helper config | **Owner only** for trust-root actions; use dedicated typed services, never the generic console route; step-up; never available through MCP as an executable action. A typed server-power operation is separately authorized at T2/T3 by online-player state. |

### 5.3 Permission matrix (default roles; ✓ allowed, ◐ conditional, — denied)

| Permission | Owner | Admin | Operator | Moderator | Viewer | AI read-only | AI operator* |
|---|---|---|---|---|---|---|---|
| `server.view` (T0) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `metrics.view` (T0) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `console.read` (T1) | ✓ | ✓ | ✓ | ✓ | — | ◐ redacted | ◐ redacted |
| `console.exec.safe` (T2) | ✓ | ✓ | ✓ | ◐ allowlist | — | — | propose |
| `console.exec.advanced` (T3 only; excludes T4) | ✓ | ✓ | ◐ explicit T3 allowlist | — | — | — | propose T3 only |
| `server.power` start (T2) | ✓ | ✓ | ✓ | — | — | — | propose |
| `server.power` stop/restart (T3 if players online) | ✓ | ✓ | ✓ | — | — | — | propose |
| `files.read` (T1) | ✓ | ✓ | ◐ scoped | ◐ logs | — | ◐ scoped, redacted | ◐ scoped |
| `files.write` (T2/T3) | ✓ | ✓ | ◐ configs | — | — | — | propose |
| `files.delete` (T3) | ✓ | ✓ | — | — | — | — | propose |
| `backups.view` | ✓ | ✓ | ✓ | — | — | ✓ | ✓ |
| `backups.create` (T2) | ✓ | ✓ | ✓ | — | — | — | propose |
| `backups.restore` (T3) | ✓ | ✓ | — | — | — | — | propose |
| `mods.read` (T0) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `mods.manage` (T3) | ✓ | ✓ | — | — | — | — | propose |
| `players.view` (T0/T1) | ✓ | ✓ | ✓ | ✓ | ◐ names only | ◐ no PII | ◐ no PII |
| `players.pii` (T1) | ✓ | ✓ | — | ◐ | — | — | — |
| `players.moderate` (T2) | ✓ | ✓ | ✓ | ✓ | — | — | propose |
| `players.inventory.view` (T1) | ✓ | ✓ | ✓ | ✓ | — | ✓ | ✓ |
| `players.inventory.edit` (T3) | ✓ | ✓ | — | — | — | — | propose |
| `players.op` (T4) | ✓ | — | — | — | — | — | — |
| `world.read` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| `world.manage` (T3) | ✓ | ✓ | — | — | — | — | propose |
| `settings.write` (T2/T3) | ✓ | ✓ | ◐ | — | — | — | propose |
| `audit.read` (T1) | ✓ | ✓ | — | — | — | ◐ own actions | ◐ own actions |
| `users.manage`, `tokens.manage`, `security.manage` (T4) | ✓ | — | — | — | — | — | — |

\*"AI operator" can create pending actions only; execution requires human approval. "Propose" is never auto-approved. `◐` means the role is limited by an explicit action/command allowlist and cannot inherit broader access from another permission. The Operator's advanced-console entry permits only explicitly granted T3 commands; it never includes T4. Moderators can view inventories but cannot edit them in this release.

### 5.4 Console command classes

Generic console execution is not a blanket shell. The parser resolves the command tree and assigns the highest applicable tier before authorization. The command's tier is independent of the role's permission name.

| Tier | Examples | Generic console policy |
|---|---|---|
| T2 | `list`, `say`, `kick`, `ban`, `pardon`, `whitelist add/remove`, and other individually reviewed moderation/safe commands | Requires `console.exec.safe` or a role-scoped allowlist; audit every invocation |
| T3 | `whitelist off`, `give`, `gamemode`, `tp`, and other world/player-mutating commands | Requires `console.exec.advanced`, T3 step-up, and an explicit command allowlist; MCP may only propose |
| T4 | `op`, `deop`, LuckPerms `/lp` and other permission-management commands, `save-off`, `save-on`, and commands that alter privilege or bypass typed server/backup workflows; raw `/stop` is also blocked on this route | Never accepted by the generic console endpoint, even for Owner/Admin. `op`/`deop` use the Owner-only player operation; LuckPerms `/lp` and other plugin permission-management commands are not exposed through the panel; save control is internal to the backup service. Server shutdown/restart must use the typed server-power service, which applies the separate T2/T3 online-player guard. |

Generic console execution is **deny by default**. Only commands that have been explicitly classified, reviewed and allowlisted may run. Unknown, unclassified, aliased, indirect, or mod-provided commands are denied, even if they are not named in the tier table. This includes vanilla `/data`, `/item`, `/clear` and `/summon`; they must not bypass typed, compare-and-swap inventory operations or other dedicated services. A command may be added only after its resolved command tree, arguments, permissions and side effects have been reviewed and tested.

Chunky and Spark must not be exposed by passing raw commands through the generic console. WLD-3 and WLD-4 use dedicated typed, task-scoped wrappers with strict argument validation, explicit operation allowlists, resource guards and audit records.

The parser must resolve nested execution paths (`execute run`, functions and equivalent indirection) and authorize the resolved command tree, not a string prefix or user-supplied alias. If an indirect command cannot be fully resolved before execution, reject it on the generic console route. `console.exec.advanced` is therefore not an alias for unrestricted console access.

### 5.5 Console execution safeguards

- The last Owner cannot be deleted, disabled or demoted through any path (UI, API, DB-level constraint, MCP).
- Role changes, token creation and approvals are T4/T3 and audited with before/after.
- Moderator command allowlist is configuration, validated against the parser; no argument smuggling or `execute run <denied>` bypass is permitted.
- Per-role file scopes are evaluated after path canonicalization.

## 6. Threat model (STRIDE-oriented)

| # | Threat | Vector | Mitigations |
|---|---|---|---|
| T-01 | Credential stuffing / brute force | Public login | Argon2id, back-off, MFA, rate limits, alerts, optional IP allowlist or private-network access at Nginx |
| T-02 | Session theft / CSRF | XSS, malware, cross-site requests | Strict CSP (no inline script), `__Host-` cookies, SameSite=Strict, CSRF tokens, short lifetimes, step-up for T3+ |
| T-03 | **Stored XSS from player-controlled text** | Names, chat, signs, books, item names/lore, mod metadata rendered in UI | Treat all game text as data: escape by default, no `{@html}`, render item NBT through a safe formatter, sanitize Minecraft formatting codes, CSP |
| T-04 | Path traversal / symlink / zip-slip | File manager, uploads, extraction, backups restore | Use Go `os.Root` or an equivalent dirfd-based boundary to block `..` and symlink escapes; explicitly account for documented limits (bind mounts, `/proc`, Unix device files, and operation-specific races); validate archive entries, file types, size/count limits and deny-listed secrets; prove behavior in the Linux file-jail spike before enabling writes |
| T-05 | Arbitrary command execution on host | Any "run command" feature | **None exists.** Only fixed argv invocations (restic, polkit-scoped systemctl via D-Bus). No shell interpolation, no sudo, no SSH tool |
| T-06 | Privilege escalation via polkit/systemd | Over-broad rules | Rule matches exact unit names and verbs only; reviewed and installed by root out of band; panel cannot edit it |
| T-07 | RCON abuse | Exposed port + weak password | RCON disabled (or loopback-only with random secret if ever needed); bridge socket permissions instead; firewall verified in audit |
| T-08 | Malicious/compromised mod | Supply chain; jar runs inside JVM | Hash verification from Modrinth metadata, quarantine + staged install, display of requested environment and deps, diff of manifest, no auto-update, boot test on test instance, rollback; **a mod is code execution — only install from trusted authors** |
| T-09 | Bridge mod as attack surface | Local socket, malformed requests | Unix socket mode 0660 with dedicated group, per-session token file (0600), strict message schema/size limits, rate limits, no network listener, all handlers catch exceptions, kill-switch |
| T-10 | Inventory-edit abuse or corruption | Compromised moderator or bug | T3, step-up, CAS transactions, registry validation, NBT size limits, banned items, rate limit, audit before/after, undo window |
| T-11 | **Prompt injection into the AI agent** | Player chat, signs, log lines, mod descriptions, file contents returned by tools | Tool outputs wrapped and labelled as untrusted data; default MCP log output excludes raw chat/player-message payloads; structured field redaction and size caps; **no mutating tool executes without out-of-band human approval**; approval screen shows concrete action, current live state and diff; preconditions are re-evaluated at execution; per-token rate limits; unusual-sequence alerts |
| T-12 | Token leakage (bearer in logs, URLs, chat) | Misconfiguration, screenshots | Header-only, hashed at rest, redaction in logs, short expiry, rotation, secret-scanning in CI, scoped tokens limit blast radius |
| T-13 | Confused deputy / token passthrough | MCP server calling other services with client tokens | Audience-bound tokens; panel never forwards client tokens; outbound calls (Modrinth) carry no user credentials |
| T-14 | Backup theft or tampering | Repo access, ransomware | Client-side encryption (restic), key stored separately (not in the instance dir or repo), off-box destination with **write-only/append-only or versioned** credentials, periodic integrity checks, tested restores |
| T-15 | Audit log tampering | Attacker with panel access | Hash-chained rows; export the chain head to off-box immutable storage every 5 minutes and immediately after every T3/T4 event; queue exports during outages and alert if the latest successful export is more than 15 minutes old; panel has no "delete audit" permission; DB file readable only by `mcpanel` |
| T-16 | Denial of service | Request floods, huge uploads, log spam, expensive operations | Nginx limits, request size caps, per-user concurrency limits on heavy jobs (backup, map render), bounded buffers, `MemoryMax`/`CPUQuota` on panel |
| T-17 | Panel dependency CVEs | Third-party libraries | Minimal dependencies, pinned versions, `govulncheck` and SBOM in CI, quick patch path, no runtime package managers |
| T-18 | Legacy bridge / Crafty exposure during migration | Old bearer token, SSH tool, Crafty UI | Inventory in the baseline audit; rotate old token; keep Crafty and the human-facing panel UI behind the private-network or source-IP gate; expose only a separately configured `/mcp` ingress to Anthropic's published remote-connector egress ranges (or a supported MCP tunnel), with scoped token auth and independent rate limits; decommission SSH tool |
| T-19 | Privacy leakage | IPs in logs/AI output | `players.pii` permission, default redaction in UI/MCP, retention limits on session history |
| T-20 | Time-of-check/time-of-use on files | Concurrent writes during restore/edit | Instance-level job lock, exclusive locks, staged swaps, optimistic concurrency (`If-Match` hashes) on file saves |

## 7. Host and data protection

- **Management UI network launch gate:** before the first release with mutating features, the Owner must explicitly choose and the baseline audit must verify an access gate for **the browser panel UI and Crafty**: preferably a private overlay network, or an explicit source-IP allowlist at Nginx/firewall. Until that decision is recorded and verified, keep both management UIs unavailable from the public internet. Only Nginx may accept public traffic; the panel itself remains on `127.0.0.1`; the Minecraft game port remains as today; RCON stays closed. Verify the Oracle security list, host firewall, reverse-proxy routes and direct app listeners in the audit.
- **Separate remote MCP ingress:** Claude's remote connector calls the MCP server from Anthropic's cloud, not from the user's workstation; it therefore needs a connector-reachable HTTPS endpoint on port 443, or a supported MCP tunnel. Do not put `/mcp` behind the browser UI's private-network gate. Route `/mcp` through a dedicated Nginx location and allow only Anthropic's **current published outbound IP ranges** (or the selected tunnel), while keeping every browser/UI/API route and Crafty behind the management gate. Require scoped token authentication, independent per-token and per-source-IP rate limits, audit and redaction. Anthropic's ranges are shared across customers, so IP filtering is defense-in-depth and must never be the sole authentication control. Verify and maintain the ranges from [Anthropic's official IP address documentation](https://platform.claude.com/docs/en/api/ip-addresses); confirm the connector path at deployment. If a compatible ingress cannot be verified, keep remote `/mcp` disabled. When enabled for M1, `/mcp` is read-only; no mutating MCP action is available before M5, and M5 actions remain propose-only pending out-of-band human approval. See [Claude's remote MCP network requirements](https://support.claude.com/en/articles/11175166-get-started-with-custom-connectors-using-remote-mcp).
- **TLS:** keep existing TLS; HSTS, modern ciphers, `Referrer-Policy`, `X-Content-Type-Options`, `frame-ancestors 'none'`, strict CSP.
- **Secrets:** systemd credentials or root-owned 0600 files; never in env dumps, DB plaintext, logs, MCP output or git. `server.properties` secrets (e.g. RCON password) are masked in UI/MCP and writeable but not readable.
- **Filesystem:** use `mcdata` for shared read access; set `UMask=0027` (or equivalent) on both units so new files are group-readable but not group-writable by default. Grant `mcpanel` write access only through explicit per-directory ACLs on approved paths, with default ACLs for descendants where needed. Keep panel state 0700, avoid world-writable paths, and keep the panel binary root-owned/read-only. Verify files created by both services and restic access during the test-instance audit.
- **Backups:** restic repo password in a separate secret; at least one copy of the key stored by the Owner offline; off-box target with credentials that cannot delete (or with versioning/object lock); restore drills are part of the acceptance criteria.
- **Updates:** signed/verified release artifacts, checksum verification of restic and any downloaded binary, staged panel upgrades with automatic DB backup and rollback.

## 8. Audit

Fields: timestamp (UTC), actor (user/token), **source** (`ui`/`api`/`mcp`/`scheduler`/`system`), approver (if any), action, target (instance/player/file), parameters (redacted), before/after hashes or diffs, outcome, request id, client IP/UA. Hash chain: `hash_n = H(hash_{n-1} ∥ canonical_row)`. Export the chain head to off-box immutable storage every 5 minutes and immediately after every T3/T4 event; queue exports during outages and alert if the latest successful export is more than 15 minutes old. A verifier command reports breaks. Retention ≥ 12 months. Audit read is itself a permission; secrets never enter audit rows.

## 9. MCP / AI controls (summary)

1. **Read-only by default.** Token groups: `read` (status/metrics/logs/mods/players/backups list) and `propose`.
2. **Propose → approve** out of band (architecture §4.5). The tool result tells the agent it is pending; it cannot self-approve; approval requires a human session and step-up for T3+; proposals expire (e.g. 15 min); the executed action must match the approved parameters hash exactly.
3. **No arbitrary shell, SSH or free-form file write tools.** The old SSH tool is retired.
4. **Redaction and framing:** apply a documented server-side ruleset before data reaches MCP: remove bearer/API tokens and authorization headers; redact values of known secret-bearing config keys and credential fields; redact IPv4/IPv6 addresses in join/leave log records unless a separately authorized `players.pii` use case explicitly requires them; never return raw chat/player-message lines through the default MCP log tool. Do not claim arbitrary secrets typed into free-form chat can be reliably detected. Cap output, label all returned game/file/log content as untrusted, and never return raw credentials. Test join-line IPs, bearer tokens, known config secrets, and chat text containing credential-like strings before MCP read tools ship.
5. **Rate limits and budgets** per token and source IP (calls/min, bytes/hour); automatic suspension and alert on anomalies.
6. **Scoped OAuth** (M5) so Claude acts as a *user* with intersected permissions; tokens are audience-bound.
7. **Everything logged** with `source=mcp`, token id and tool name; "what has the AI done" is a first-class audit view.
8. **Kill switch:** one toggle disables all MCP access immediately (Owner, T4).

## 10. Bridge mod security specifics

- Server-side only; no client networking; no new network ports.
- Socket path inside a directory owned by `minecraft` with group `mcpanel` access; peer credentials (`SO_PEERCRED`) checked where available in addition to the token file.
- Versioned handshake; unknown messages rejected; max message size; max in-flight requests.
- All world/player mutations scheduled onto the server thread; per-tick time budget; no blocking I/O on the server thread.
- Configuration file lists enabled capabilities (e.g. inventory edit can be disabled entirely) and a **read-only mode** for production soak.
- Build reproducibility: pinned Loom/Fabric/Gradle versions, checksummed release artifacts, jar hash recorded in the panel's mod inventory.

## 11. Pre-production security checklist

- [ ] Repo private; secret scanning and pre-commit hooks enabled; no hostnames/tokens in git history.
- [ ] Baseline audit complete: ports, firewall, RCON, Crafty exposure, old bridge token and SSH key scope documented.
- [ ] Owner has selected and the audit has verified the required private-overlay or source-IP access gate for both panel and Crafty before any mutating release.
- [ ] Old MCP bearer token rotated; SSH tool disabled in the new endpoint (and scheduled for removal in the old).
- [ ] Panel runs as unprivileged user with systemd hardening; polkit rule limited to named units; verified by attempting forbidden operations.
- [ ] Auth review: Argon2id params, session/cookie flags, CSRF, rate limits, MFA enforced for Owner.
- [ ] Authorization tests: every route has a declared permission; negative tests per role; last-owner protection tested.
- [ ] File-jail fuzzing: traversal, symlinks, race conditions, zip-slip, bind mounts and special files; documented `os.Root` limitations tested on the target platform.
- [ ] XSS test corpus using hostile player names, chat, signs, books, item NBT.
- [ ] MCP red-team: prompt-injection strings in chat/logs; redaction tests for join-line IPs, bearer tokens, known config secrets and chat payloads; stale-proposal tests that change player/server state between proposal, approval and execution; confirm no mutating action executes without human approval; token scope bypass attempts.
- [ ] Backup: encrypted, off-box, immutable/versioned credentials, test restore and disaster-recovery drill passed.
- [ ] Audit chain verification works; head export configured.
- [ ] Dependency scan, SBOM, pinned versions; release checksums verified.
- [ ] Rollback to Crafty rehearsed.

## 12. Residual risks (accepted, documented)

- The file manager's write access means a fully compromised panel process can damage instance files; mitigated, not eliminated.
- A malicious mod runs with the game's privileges; panel can only reduce, not remove, this risk.
- A phished Owner with a stolen passkey/session and device could approve harmful actions; mitigated by MFA, step-up, short sessions, off-box immutable backups.
- Prompt injection is not fully preventable at the model level; the design assumes it will sometimes succeed and limits what a successful injection can do.
