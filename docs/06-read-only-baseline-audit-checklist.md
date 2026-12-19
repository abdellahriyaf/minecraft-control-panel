# Read-only host and Crafty baseline audit checklist

**Status:** Checklist only. No live audit has been performed.  
**Tracking issue:** [#2 — Read-only host and Crafty baseline audit](https://github.com/abdellahriyaf/minecraft-control-panel/issues/2)  
**Scope:** Existing Oracle host, Minecraft Fabric server, Crafty Controller and current MCP bridge.  
**Rule:** This checklist authorizes no production changes. It is an inspection plan only.

## 1. Purpose and evidence rules

Establish a dated, evidence-based picture of the existing environment before implementation. Separate:

- **Verified:** directly observed through a permitted read-only source.
- **Reported:** supplied by the owner or an earlier conversation, not independently observed.
- **Inferred:** suggested by evidence but not proven.
- **Unknown:** not safely observable with current access.

Every measurement must state its observation time, timezone, source, workload/conditions and method. Never turn an estimate into a verified fact.

Do not put real hostnames, public/private IP addresses, player identifiers, secret-bearing paths, tokens, passwords, private keys or cookies in committed material. Use stable aliases such as `HOST-A`, `SERVICE-MC`, `PATH-WORLD` and `MCP-IDENTITY`. Do not copy raw command output into the report.

## 2. Non-negotiable safety boundary

This is a read-only audit.

**Forbidden during this audit:**

- Installing, removing, upgrading or downloading software, packages, mods, plugins or tools.
- Starting, stopping, restarting, reloading or signalling any service or process.
- Editing, creating, deleting, renaming, moving, truncating, touching or replacing files.
- Changing ownership, mode bits, ACLs, umask, systemd units, environment files or application settings.
- Changing Nginx, TLS, DNS, host firewall, Oracle security lists, routes, ports, authentication or access-control rules.
- Creating, pruning, repairing, checking or restoring backups if the operation writes, locks, loads the server or changes repository state.
- Generating load, running benchmarks, deliberately triggering errors or testing a failure on production.
- Using the existing MCP bridge SSH command tool or any AI-driven or delegated command tool, sudo shells, write-capable commands or unknown MCP tools. The approved path is the human operator's own interactive session running only the individually reviewed read-only commands in this checklist (§3).

**Secret handling:**

- Apply §2.1 before every configuration-file content read. A file that triggers S-2 is not eligible for a later filtered read, even if a later section requests only a non-secret key.

- Never print or export environment variables, raw service environments, credentials, tokens, passwords, private-key contents, cookies or complete secret-bearing configuration.
- Avoid commands that dump complete process arguments or full configuration files.
- Record only the secret's presence, type, storage mechanism/location alias, owner and permissions. Never record its value, fingerprint or reusable fragment.
- If a command unexpectedly emits sensitive material, stop capturing, do not paste it into chat or GitHub, and report only that the output was redacted.

Use only the already-authorized access path and permissions. Do not request broader access or escalate privileges to complete a checklist item. A missing permission means **unknown**, not permission to work around it.

### 2.1 Mandatory configuration-read gate (S-2 takes precedence)

**No configuration file may be read, parsed, searched, opened in a UI, or queried for individual keys until its filesystem metadata has been checked first.** This applies to every configuration source, including `server.properties`, Crafty configuration, Nginx virtual-host files, systemd unit/drop-in files, environment files, MCP bridge configuration, backup configuration and SSH authorization metadata files.

Required order for each file:

1. Identify the exact path locally. Do not open or preview its contents.
2. Use `stat` to inspect owner, group, mode and file type. For a symlink, inspect the link and its resolved target and path components without reading file contents. If metadata cannot be safely established, record **UNKNOWN (metadata unavailable)** and do not read.
3. Compare the metadata with S-2. A secret-bearing file triggers S-2 if group/other can read it or anyone other than its owner can write it. Treat an uncertain classification as **UNKNOWN** and do not read until the owner resolves it.
4. If S-2 triggers for a file, that file is permanently off-limits for the remainder of this audit. **No later step, section, command, UI view or key-specific probe may read it.** Do not retry through another tool or account. Record only the alias, metadata finding and **STOP S-2** status; notify the owner out of band.
5. Only if the metadata check clears S-2 may the minimum necessary non-secret fields be read, using an anchored/filtered read. Never read unrelated secrets from the same file.

**Scope.** The gate covers application, service and credential-bearing configuration: anything that can contain a password, token, key, webhook URL or auth header. It does not apply to OS/kernel informational files read for inventory (`/etc/os-release`, `/proc/**`, `/sys/**`), nor to `stat`/`namei`/`getfacl` output. The exclusion does not permit reading `/proc/PID/environ`, `/proc/PID/cmdline` or any process argument or environment source.

**Default classification** (a file not listed is treated as secret-bearing):

| File class | Default | Content read allowed once the gate clears |
|---|---|---|
| `server.properties` | secret-bearing (RCON password) | anchored read of `enable-rcon` and `rcon.port` only |
| Crafty config/DB/credentials, MCP bridge config/env, backup config/keys | secret-bearing | none by default; use an owner-supplied redacted summary |
| systemd units, drop-ins, environment files | may contain `Environment=` secrets | Do not read unit files, drop-ins or environment files. Query only with `systemctl show -p ActiveState,SubState,User,Group,MainPID,FragmentPath,Restart UNIT`. Record `FragmentPath` only as a path alias; never publish its value. Never request `Environment`, `EnvironmentFile`, `ExecStart`, `ExecStartPre`, `ExecStartPost`, or any property not on this list, and never run `systemctl show` without `-p`. If output contains a prohibited property, discard it, do not repeat the query, and record only "redacted". |
| Nginx vhost/include files | may contain auth headers or tokens | route and rate-limit facts only, read locally and recorded redacted, or an owner-supplied route table |
| `authorized_keys` | sensitive, not secret | view only in the operator's terminal; record option names only, never key text |
| Logs | not configuration | counts only (§11.5, §11.8) |

**Expect S-2 on `server.properties`.** A file created by the Minecraft server under a typical default umask is world-readable, so S-2 may trigger on the first metadata check. The owner should be ready to supply the RCON status from an approved source before the audit starts.

For `server.properties`, check metadata before any content access. If S-2 triggers, RCON enabled/bind/exposure status is **UNKNOWN (S-2 triggered)** unless the owner supplies that status separately from an approved source. Do not perform the `enable-rcon` or `rcon.port` read. The S-1 check never overrides or bypasses S-2.

This gate applies equally to locally supplied summaries: the operator must establish that the source was safely inspected without bypassing S-2. A prior read, a known path, or a file's expected contents does not waive the gate.

`stat` is a metadata check, not permission to read the file. Do not use `cat`, `grep`, `sed`, `awk`, `nginx -T`, a panel preview or any other content-reading method before the gate passes.

## 3. Access path, operator and audit session record

The audit is run by a **human operator in their own SSH session**, preferably as an unprivileged account. Do not run it through the existing MCP bridge SSH command tool or any AI-driven command tool: that identity's reach is itself under audit. An AI assistant may help prepare commands and review redacted summaries, but never receives raw output and never holds a host session.

If an item requires privileges the operator lacks (for example firewall rules, Nginx configuration, sudoers, or some process/journal metadata), record **UNKNOWN (insufficient read permission)**. Do not escalate. The owner may provide a redacted summary from an approved source.

Fill this before inspection:

| Field | Value |
|---|---|
| Audit date/time (UTC) | |
| Audit date/time (Africa/Casablanca) | |
| Operator | |
| Approved access path | Human operator's own SSH session; record method without credentials |
| Operator account type | Unprivileged / privileged |
| Items UNKNOWN due to insufficient permission | |
| Host alias | HOST-A |
| Minecraft service alias | SERVICE-MC |
| Crafty service alias | SERVICE-CRAFTY |
| MCP bridge alias | MCP-BRIDGE |
| Audit issue | #2 |
| Production changes made | **None** |

Record the tool/source used for each observation. Stream command output to the operator's terminal. Never redirect output to a file on the production host. Raw output remains in the operator's terminal/session only; the assistant receives redacted summaries, never raw output.

## 4. Host and runtime inventory

### 4.1 Operating system and hardware

Observe, where available:

- OS distribution and release.
- Kernel version and architecture.
- CPU model, logical CPU count and available memory.
- Swap configuration and current use.
- cgroup version and systemd version.
- Filesystem types, mount options, capacity and free space.
- Relevant virtualization or cloud-instance shape as shown by the provider.

Example read-only commands (run individually; do not paste unredacted output):

- `date -Is`
- `uname -srmo`
- `cat /etc/os-release`
- `lscpu`
- `free -h`
- `swapon --show`
- `df -hT`
- `findmnt -rno TARGET,FSTYPE,OPTIONS`
- `systemctl --version`
- `stat -fc %T /sys/fs/cgroup`
- `timedatectl` (record NTP synchronization state only)
- `df -i` (inode capacity/use)
- Read `/proc/pressure/{cpu,memory,io}` when present
- Check the standard pending-reboot marker by existence only
- Record unattended-upgrades enabled/disabled state from service metadata
- Distinguish installed Java versions from the Java runtime actually used by Minecraft

Redact hostnames, device identifiers and sensitive mount paths in the report.

### 4.2 Services and processes

- List relevant active/inactive service units without dumping their complete definitions.
- Identify the service identities (user/group), active state, restart policy, main PID and cgroup.
- Record process names, PIDs, parent PIDs, users and groups. Do not collect full command lines or environment blocks.
- Identify listeners by protocol and purpose. Redact bound addresses and any sensitive port mapping from the report unless a sanitized port summary is sufficient.
- Record whether systemd is the Minecraft process supervisor, Crafty is the supervisor, or another mechanism is used.

Example read-only commands:

- `systemctl list-units --type=service --all --no-pager`
- `systemctl show -p ActiveState,SubState,User,Group,MainPID,FragmentPath,Restart SERVICE-ALIAS`
- `ps -eo pid,ppid,user,group,comm --sort=pid`
- `pstree -p CRAFTY-PID` (never use `pstree -a`)
- `systemd-cgls --no-pager`
- `ss -lntu` (TCP and UDP listeners; add `-p` only if permitted)

Replace aliases with the actual unit/PID locally. Unit-file, drop-in and environment-file inspection is prohibited under §2.1; do not inspect those files locally or manually extract fields from them. Only the §2.1 allowlisted `systemctl show -p ActiveState,SubState,User,Group,MainPID,FragmentPath,Restart SERVICE-ALIAS` query is permitted, with `FragmentPath` recorded only as a path alias. Do not use `systemctl cat`, full `ps aux`, `ps` with full arguments, `pstree -a`, `printenv`, `env` or commands that reveal secrets.

## 5. Crafty and Minecraft supervision relationship

This is a specific unresolved question from ADR-002.

Record:

- Crafty version and installation method, where visible.
- Crafty service identity, unit, restart policy, working directory and cgroup.
- Minecraft process identity, parent PID, cgroup and service/unit association.
- Whether Crafty starts Minecraft as a child process, invokes a systemd unit, uses a container or delegates to another supervisor.
- Whether Crafty and Minecraft share a service lifecycle or can be independently supervised.
- Existing evidence from read-only process metadata, unit metadata, cgroups and existing logs. Redact log content that might contain player chat, IP addresses, credentials or tokens.

**Do not restart Crafty or Minecraft to test coupling.** A read-only audit cannot prove what a restart would do if static evidence is inconclusive. Mark it **UNVERIFIED** and create a separate test-instance experiment. Never perform that experiment on production.

### 5a. Crafty feature and configuration parity inventory

Record what the current Crafty installation is actually configured to do, including:

- Scheduled tasks (restart, backup, scheduled command), with schedule and enabled state.
- Backup configuration: frequency, retention, destination alias and any pre-backup command (record command category/purpose, not secret arguments).
- Number of Crafty accounts and role names only; no usernames or credentials.
- API-key existence/count only; never values.
- Notification webhook existence/type only; never URLs or tokens.
- Number and type of server definitions, including stopped definitions.

Do not change or trigger any task. This inventory supports the Crafty parity acceptance criterion.

## 6. Minecraft, Java and Fabric inventory

Record only observed facts:

- Java runtime version and architecture.
- Minecraft version.
- Fabric Loader and Fabric API versions.
- Server service user/group and working directory alias.
- JVM heap limits and non-secret resource flags, where safely inspectable.
- World/instance directory size and filesystem.
- Server uptime and current state from existing status sources.

Avoid capturing complete Java command lines because they may contain credentials or other sensitive arguments. Never copy world/player data into the report.

## 7. Server data, file ownership and permissions

For relevant directories and representative files, record:

- Owner and group.
- Permission mode.
- ACL entries and default ACL presence.
- setgid inheritance where relevant.
- Effective service umask as configured for each service, where safely observable.
- Which identity needs read, create, replace, rename or delete access.

Inspect only the minimum set of known paths. Use path aliases in the report.

Example read-only commands:

- `stat -c '%U:%G %a %F' PATH-ALIAS`
- `getfacl -p PATH-ALIAS`
- `namei -l PATH-ALIAS`

Do not run chmod, chown, setfacl, touch, mkdir, rm, mv, cp or any write-capable test. Do not use a test file on production. Avoid `du` here; it can cause substantial disk I/O and is covered by the restricted exception in §11.7. The actual panel/game file replacement behavior belongs in the isolated permissions spike (#8).

## 8. Nginx, network and RCON inventory

Inspect only through existing read-only access:

- Nginx service identity, state and listening sockets.
- Relevant virtual-host and route structure, including which routes reach the browser panel, Crafty and MCP.
- TLS certificate/renewal mechanism and expiry metadata, without exporting private keys.
- Existing rate-limit and request-size controls.
- Host firewall policy and Oracle security-list exposure, summarized by protocol and purpose.
- Direct application listeners and whether the backend is bound to loopback or a broader interface.
- RCON enabled/disabled state, bind scope and exposure. Never reveal its password.

A full Nginx configuration dump may contain sensitive values. Do not publish raw `nginx -T` output or complete configuration files. If a local read-only inspection is necessary, manually record only redacted route/rate-limit facts.

Do not run configuration reloads or tests that change service state. Do not edit Nginx, TLS, DNS, firewall or cloud security settings.

## 9. Existing MCP bridge and SSH identity scope

Record:

- Bridge process/unit, service user/group and network binding.
- Available tool names and documented input/output scope. Prefer metadata inspection; do not invoke broad or mutating tools.
- Token storage mechanism, storage path alias, owner and permissions. Never reveal token contents.
- SSH identity location alias and file metadata only (owner, group, mode and existence).
- Prefer server-side metadata about the SSH identity's account: account type, `id`/group membership and authorized-key options only (`command=`, `from=`, `restrict`, forwarding/PTY restrictions). Never display key material or public-key strings outside the operator's terminal.
- Record target host/account scope, forced-command policy and effective remote permissions/sudo policy only when already available from approved read-only metadata. Do not run commands as that identity to test its reach.
- Which directories, services or commands the identity can reach, supported by existing evidence; otherwise mark UNKNOWN.

Do not print private-key files. Do not fingerprint keys or expose public-key strings in the report. Do not run arbitrary commands through the existing SSH tool. Use only individually reviewed, read-only probes that are already within the authorized scope. If the key's reach cannot be established without executing commands or escalating privileges, mark it **UNKNOWN** and stop.

## 10. Installed mods and plugin inventory

Inventory the actual contents of the existing mods/plugins list using the existing panel or safe read-only directory metadata. Record:

- Mod/plugin name and version.
- Loader compatibility, where visible.
- Source of the inventory and observation timestamp.
- Whether Spark, Chunky, LuckPerms and any map mod are actually installed.

Do not assume a mod is installed based on earlier conversations or proposed features. Do not download, update, install, remove or launch anything.

## 11. Dated resource, player-activity and backup baseline

### 11.1 Measurement rules and permitted sources

Prefer existing historical telemetry and naturally occurring workload. Do not create load, request a peak, ask players to leave, or issue production console commands. TPS/MSPT are recorded only if an existing source already reports them. Vanilla Minecraft 1.20.1 has no built-in TPS command; if Spark or another existing source does not report TPS/MSPT, record **NOT OBSERVED**. That is acceptable and is not a blocker for closing issue #2. Any later measurement requiring new instrumentation belongs on a test instance or in a separately approved read-only soak.

Only `/proc`, `/sys/fs/cgroup` and existing telemetry may be sampled periodically. A small operator-side loop reading a few small files at each interval is acceptable; stop immediately if any degradation is observed. Do not install `sar`, `pidstat`, `perf` or any other tool. All sampling runs in the human operator's own session and is streamed to the terminal, never redirected to a production-host file.

### 11.2 Measurement windows and quality grades

All timestamps are UTC; local time may be recorded secondarily.

| Window | Purpose | Minimum length | Sampling interval | Qualification |
|---|---|---:|---:|---|
| W0 snapshot | Point-in-time state at audit start and end | n/a | Once each | C |
| W-idle | Lowest-activity baseline | 15 min continuous (90 samples) | 10 s | Idle only if zero players for the entire window |
| W-active | Naturally occurring activity | 30 min | 10 s | Active; record player count per sample |
| W-hist | Natural peak over time | 24 h (7 days preferred) | Existing telemetry granularity, e.g. 1 min | Peak is highest 1-min mean in the period, with player count at that time |

If no zero-player window exists, label it **lowest observed activity (N players)**, never idle. Prefer one weekday and one weekend idle window; one is the minimum for audit completion. Do not wait for or induce a peak. If historical telemetry does not exist, peak is **NOT OBSERVED**.

Quality grades: **A** = window requirement met; **B** = shorter window or coarser interval; **C** = single snapshot; **N/O** = not observed, with reason. Record sampler interval, sample count, missing samples and clock source for every figure.

### 11.3 Per-sample fields and calculations

Record, where available:

- UTC timestamp and player count.
- Minecraft cgroup `cpu.stat` (`usage_usec`, `nr_throttled`) and `memory.current` (plus `memory.peak` if present). Find the cgroup path from `/proc/PID/cgroup`.
- If Minecraft shares Crafty's cgroup, use `/proc/PID/stat` `utime` + `stime` deltas for the Java process instead and state that method.
- Process RSS from `/proc/PID/status` (`VmRSS`) only. Never read `/proc/PID/environ` or `/proc/PID/cmdline`.
- Host: first line of `/proc/stat`, `MemAvailable` from `/proc/meminfo`, `/proc/loadavg`, and `/proc/pressure/{cpu,memory,io}` when present.
- Network: `/proc/net/dev` byte counters at window start/end, using interface aliases and no addresses.

CPU % = delta `usage_usec` divided by delta wall-clock microseconds. Report both percent of one core and percent of host capacity, plus mean, p95 and max. Memory: mean/max `memory.current`, with JVM RSS separately. Heap size is not observable without a tool; report only if an existing source provides it. Do not conflate host CPU/memory with Minecraft process CPU/memory.

### 11.4 Results table

| Metric | Value | Unit | UTC timestamp/window | Source and method | Quality/conditions |
|---|---:|---|---|---|---|
| Idle / lowest observed CPU | | % | | | |
| Idle / lowest observed memory | | MiB/GiB | | | |
| Natural peak CPU | | % | | | |
| Natural peak memory | | MiB/GiB | | | |
| TPS | | ticks/s | | | |
| MSPT mean / p95 | | ms | | | |
| Host CPU / memory | | | | | |
| Network RX/TX | | bytes | | | |
| Disk capacity / free | | GiB | | | |
| Inode use | | % | | | |
| World/instance size | | GiB | | | |
| Latest existing backup size / duration | | GiB / min | | | |

### 11.5 Player activity (aggregates only)

Players may remain online throughout the audit. Do not ask players to leave, announce an audit in-game, or schedule downtime. Player presence changes only how a measurement is labelled.

Record only aggregate counts from an existing non-console source: Crafty status page, existing MCP status metadata view, or locally derived join/leave log counts. Do not run console commands. Record min/mean/max player count per window; maximum concurrent players and UTC time-of-day of busiest hour over available history (24 h, preferably 7 days); typical session length and distinct players per day only as counts. Record owner-reported usual play hours and acceptable future maintenance windows as **Reported**, not Verified.

Never record player names, UUIDs or IPs. If logs are used, derive counts locally and discard the source lines; do not copy raw log lines into chat, GitHub or the report. Derive per-sample player counts **after the fact** from join/leave events, counted locally and cross-checked against the existing status source at window start and end. Do not poll any UI or API every 10 seconds.

### 11.6 Backup posture

From existing metadata only, record backup schedule, retention, destination alias (same disk / separate volume / off-box), age and size of newest backup, duration if available, and whether a restore has ever been tested. Mark restore testing **Reported** unless independently evidenced. Record whether any successful backup exists within the last 7 days. Do not create, prune, verify, repair or restore backups during this audit.

### 11.7 Storage and I/O hygiene

Prefer existing size figures. Traversing a large world with `du` creates real disk I/O and is not part of routine sampling. If a world-size figure is essential and unavailable elsewhere, record the gap first; use `du` only as an explicitly justified, single low-priority observation during low activity, with `ionice -c3 nice -n19`, and stop if impact is observed. Never run repeated scans.

### 11.8 Historical event counts

From existing logs/journal metadata, record counts only for Minecraft/Crafty restarts in the last 30 days, crash reports, OOM-kill events and unit failures. Do not publish log lines, player details, IPs or sensitive arguments. If log access is insufficient, mark **UNKNOWN**.

## 12. Free-port and systemd/polkit readiness

### 12.1 Free-port availability

Without attempting to bind or connect, record all TCP and UDP listeners using `ss -lntu` (add `-p` only if permitted), summarized by purpose and bind scope (loopback / all interfaces). Also record `/proc/sys/net/ipv4/ip_local_port_range` and `/proc/sys/net/ipv4/ip_local_reserved_ports`.

Record configured-but-not-listening ports from stopped Crafty server definitions, Nginx upstream metadata and unit references. Identify candidates for `PANEL-HTTP` (loopback only), `TEST-GAME` (test instance) and any second loopback service. A candidate is only provisionally free if it is not listening, not reserved, outside the ephemeral range and not referenced by any configuration observed. Do not open firewall or Oracle security-list rules. External exposure is an owner decision. Free-port status is point-in-time only and must be re-verified at deployment.

### 12.2 systemd and polkit readiness

A read-only audit establishes prerequisites, not viability. Polkit-scoped unit control must be proven on a test instance. Record:

- systemd version and whether cgroup v2 controllers `cpu`, `memory`, `io`, `pids` are available in `/sys/fs/cgroup/cgroup.controllers`.
- Whether `polkitd` is active, its version, whether rules use JavaScript `rules.d` or legacy `.pkla`, and existing rule filenames only.
- Whether the relevant systemd polkit action IDs exist, using read-only `pkaction` output.
- Whether Minecraft already has a systemd unit, its naming pattern, and whether a template name would collide.
- Mandatory access control status (AppArmor on Ubuntu), or UNKNOWN if unreadable.
- Whether the data filesystem supports ACLs, based on mount/filesystem metadata only; do not create test files.
- Host firewall flavor. If rules are unreadable without privilege, record UNKNOWN. Port exposure requires both cloud security-list and host firewall policy.

Do not infer polkit viability from version or action IDs alone. No rules or units are to be created or changed during this audit.

## 13. Consolidated service and access matrix

| Component/identity | Runs as | Reads | Writes | Controls | Evidence/confidence |
|---|---|---|---|---|---|
| Minecraft | | | | | |
| Crafty | | | | | |
| Existing MCP bridge | | | | | |
| MCP SSH identity | | | | | |
| Nginx | | | | | |
| Other relevant service | | | | | |

Use capability summaries, not secret values or sensitive absolute paths.

## 14. Unknowns, risks and decisions

For every unresolved point, record:

| Item | Verified facts | Unknown | Risk | Safe next evidence/test | Owner decision required? |
|---|---|---|---|---|---|
| Crafty/game lifecycle coupling | | | | Isolated test-instance experiment only | |
| MCP SSH identity reach | | | | Approved read-only scope inspection | |
| Browser UI/Crafty access gate | | | | Owner decision issue #5 | Yes |
| Remote MCP connector ingress | | | | Verify supported auth and official egress guidance at deployment | |
| Shared file ownership | | | | Isolated permissions spike #8 | |
| Installed mod list | | | | Confirmed installed-mod inventory only; command classification belongs to issue #7 | |

Do not implement any mitigation during the baseline audit. Create follow-up issues for newly discovered work.

## 15. Stop-and-escalate triggers

**Stop** means cease audit items touching the affected area, read no further content of the affected file, and change nothing. Preserve evidence as metadata only. **Escalate** means notify the owner immediately out of band, not in GitHub comments or AI chat. The issue receives only a status line such as `STOP S-2 triggered, owner notified`; details stay off GitHub and chat.

| ID | Trigger | Severity | Required response |
|---|---|---|---|
| S-1 | RCON enabled and its port listens beyond loopback, or owner-supplied firewall/security-list evidence says it is reachable | Critical | Stop. Do not edit `server.properties`, close ports, restart or probe externally. Check `enable-rcon` and `rcon.port` only if the §2.1 metadata gate clears S-2. If S-2 triggers for `server.properties`, record **UNKNOWN (S-2 triggered)** and obtain the status from the owner through a separately approved source. RCON listener evidence is independent of `server.properties`. A listener owned by the Minecraft Java process that is neither the game port nor bound to loopback is recorded as **POSSIBLE RCON/OTHER (UNVERIFIED)** and escalated under S-1 for owner confirmation. Attribution: a listener counts as attributable only if the owning PID and user are visible to the operator's account without elevation. If the owning process cannot be established, record **POSSIBLE RCON/OTHER, ATTRIBUTION UNKNOWN** and set RCON status to **UNKNOWN (insufficient permission)**. An absent or unattributed listener never means "no RCON", and a port number never means "RCON". Do not assume port numbers and do not probe the port. This path never reads any file and does not bypass S-2. Never read `rcon.password`. Owner decides mitigation separately. |
| S-2 | Secret-bearing file is group/other-readable or writable by anyone but its owner (SSH private keys, MCP token/env, Crafty credentials/DB/config, backup keys, TLS private keys, `server.properties`) | Critical | Stop on that item. Check mode/owner with `stat` only; never read contents to confirm. The file is off-limits for every later step, including filtered/key-specific reads. Treat it as potentially exposed. Permission repair and rotation require separate owner approval. |
| S-3 | MCP bridge SSH identity has privileged/root-equivalent account or passwordless sudo; or has unrestricted command execution because no forced-command or equivalent command restriction is present | High | Record the observed account and restriction metadata and escalate. Lack of an authorized_keys option alone is not proof of root equivalence; assess it with account privilege and other enforced controls. Do not execute through it to prove reach. Owner decides whether to disable the SSH tool. |
| S-4 | Signs of compromise/misuse: unrecognized listeners/users, unfamiliar units/timers/cron/authorized keys, unexplained high-CPU processes or auth-log anomalies | Critical | Stop non-essential audit activity. Do not clean up or kill anything. Preserve evidence and treat host as possibly compromised. |
| S-5 | Crafty or another management UI listens directly on a public interface, bypassing Nginx/TLS | High | Record and escalate; feeds owner decision #5. Make no changes. |
| S-6 | Disk or inodes at least 90% used; recent Java OOM kills; no successful backup in 7 days or backups only on same disk/volume; TLS certificate expires within 14 days or renewal is failing; clock unsynchronized | High | Record and notify owner the same day. Remediation is a separate approved task. |
| S-7 | Audit causes impact (lag, errors, player reports), or operator cannot tell whether a command is read-only | n/a | Stop and ask. Never run a command just to discover what it does. |
| S-8 | A secret value is displayed or pasted anywhere outside the operator's terminal (chat, issue, PR, log, clipboard manager) | Critical | Stop. Treat secret as compromised; rotation requires owner approval. Remove the pasted text where possible and record only that an incident occurred. |

Thresholds (90%, 7 days, 14 days) are proposed and may be adjusted by the owner. Add an escalation record to the private audit report: trigger ID, UTC time, item alias, evidence class (metadata / owner-reported), who was notified and how, owner's decision and follow-up issue. Resume only with the owner's explicit go-ahead for that specific item.

If the operator is also the owner, "out of band" means: write the stop record, pause the audit, keep details out of AI chat and GitHub, and resume only after a deliberate written go-ahead for that item.

## 16. Completion checklist

- [ ] Audit timestamp, operator and approved access path recorded.
- [ ] Host/OS/CPU/RAM/swap/cgroup/systemd/filesystem facts recorded or marked unknown.
- [ ] Crafty and Minecraft service/process relationship documented without restarting either.
- [ ] Java, Minecraft, Fabric and installed mod versions recorded.
- [ ] Data paths, ownership, groups, modes and ACLs summarized using aliases; every configuration-file read passed the §2.1 metadata-first gate, and no S-2-triggered file was read afterward.
- [ ] Nginx, firewall, Oracle exposure, listener and RCON state summarized without sensitive values.
- [ ] Existing MCP bridge tools and SSH identity reach documented without secret/key disclosure.
- [ ] Idle/peak CPU and memory, TPS/MSPT, disk and backup metrics recorded with timestamps or marked not observed.
- [ ] Unknowns and evidence gaps are explicit.
- [ ] Report contains no real hostnames, IPs, secrets, keys, tokens, player data or sensitive paths.
- [ ] No production process, service, file, permission, configuration, backup or network state was changed.
- [ ] §3 items marked UNKNOWN for insufficient permission are listed.
- [ ] §5a Crafty parity inventory complete (schedules, backup configuration, role names/counts, API-key and webhook existence, server definitions).
- [ ] §11.2–11.3 windows recorded with quality grades; idle vs lowest-observed labelling correct.
- [ ] §11.5 player-activity aggregates recorded, with no identifiers.
- [ ] §11.6 backup posture recorded, including newest-backup age and restore-tested status marked Reported or Verified.
- [ ] §11.8 historical event counts recorded or marked UNKNOWN.
- [ ] §12.1 listener summary, reserved/ephemeral port ranges and candidate ports recorded.
- [ ] §12.2 systemd/polkit prerequisites recorded; viability explicitly marked "not established (test-instance spike)".
- [ ] §14 table filled; follow-up issues created for new findings.
- [ ] §15 escalation record present for every trigger hit, or "none triggered" stated.
- [ ] §17 publication gate passed (secret scan, IP/hostname check, second reader), run off the production host.

## 17. Report publication

Treat the audit report as sensitive even after redaction. Before committing it under `docs/audits/` with a date in the filename:

- Run a secret scanner and a separate regex check for IPv4/IPv6 addresses and hostnames.
- Have a second person or a fresh independent review pass inspect the diff.
- Commit only to the private repository.
- Preserve the distinction between verified evidence and owner-reported assumptions.

This checklist itself is not evidence that the audit was performed. Do not mark issue #2 complete until the report is reviewed and all safety/acceptance criteria are satisfied.
