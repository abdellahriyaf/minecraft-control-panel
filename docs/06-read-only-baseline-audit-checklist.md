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
- Using unrestricted SSH, arbitrary shell, sudo shells, write-capable commands or unknown MCP tools.

**Secret handling:**

- Never print or export environment variables, raw service environments, credentials, tokens, passwords, private-key contents, cookies or complete secret-bearing configuration.
- Avoid commands that dump complete process arguments or full configuration files.
- Record only the secret's presence, type, storage mechanism/location alias, owner and permissions. Never record its value, fingerprint or reusable fragment.
- If a command unexpectedly emits sensitive material, stop capturing, do not paste it into chat or GitHub, and report only that the output was redacted.

Use only the already-authorized access path and permissions. Do not request broader access or escalate privileges to complete a checklist item. A missing permission means **unknown**, not permission to work around it.

## 3. Audit session record

Fill this before inspection:

| Field | Value |
|---|---|
| Audit date/time (UTC) | |
| Audit date/time (Africa/Casablanca) | |
| Operator | |
| Approved access path | |
| Host alias | HOST-A |
| Minecraft service alias | SERVICE-MC |
| Crafty service alias | SERVICE-CRAFTY |
| MCP bridge alias | MCP-BRIDGE |
| Audit issue | #2 |
| Production changes made | **None** |

Record the tool/source used for each observation. Keep raw terminal output on the operator's machine only when necessary; publish only redacted summaries.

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

Redact hostnames, device identifiers and sensitive mount paths in the report.

### 4.2 Services and processes

- List relevant active/inactive service units without dumping their complete definitions.
- Identify the service identities (user/group), active state, restart policy, main PID and cgroup.
- Record process names, PIDs, parent PIDs, users and groups. Do not collect full command lines or environment blocks.
- Identify listeners by protocol and purpose. Redact bound addresses and any sensitive port mapping from the report unless a sanitized port summary is sufficient.
- Record whether systemd is the Minecraft process supervisor, Crafty is the supervisor, or another mechanism is used.

Example read-only commands:

- `systemctl list-units --type=service --all --no-pager`
- `systemctl show SERVICE-ALIAS -p Id -p ActiveState -p SubState -p User -p Group -p Restart -p MainPID -p ControlGroup -p FragmentPath -p UMask`
- `ps -eo pid,ppid,user,group,comm --sort=pid`
- `pstree -p CRAFTY-PID`
- `systemd-cgls --no-pager`
- `ss -lnt`

Replace aliases with the actual unit/PID locally. Do not use `systemctl cat`, full `ps aux`, `printenv`, `env` or commands that reveal secrets. If more detailed unit/config inspection is essential, inspect locally and manually extract only non-secret fields; never publish the complete file.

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
- `du -sh PATH-ALIAS`

Do not run chmod, chown, setfacl, touch, mkdir, rm, mv, cp or any write-capable test. Do not use a test file on production. The actual panel/game file replacement behavior belongs in the isolated permissions spike (#8).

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
- Target host/account scope, SSH restrictions, forced-command policy, forwarding/PTY restrictions and authorized-key restrictions, where safely readable.
- Effective remote permissions and sudo policy only when already available through an approved read-only inspection.
- Which directories, services or commands the identity can reach, supported by evidence.

Do not print private-key files. Do not fingerprint keys or expose public-key strings in the report. Do not run arbitrary commands through the existing SSH tool. Use only individually reviewed, read-only probes that are already within the authorized scope. If the key's reach cannot be established without executing commands or escalating privileges, mark it **UNKNOWN** and stop.

## 10. Installed mods and plugin inventory

Inventory the actual contents of the existing mods/plugins list using the existing panel or safe read-only directory metadata. Record:

- Mod/plugin name and version.
- Loader compatibility, where visible.
- Source of the inventory and observation timestamp.
- Whether Spark, Chunky, LuckPerms and any map mod are actually installed.

Do not assume a mod is installed based on earlier conversations or proposed features. Do not download, update, install, remove or launch anything.

## 11. Dated resource and backup baseline

### 11.1 Measurement rules

- Prefer existing historical telemetry and naturally occurring workload.
- Record idle samples with a timestamp and sample duration.
- Record peak values only from an observed natural peak or existing historical metrics. Do not create load.
- Record TPS/MSPT only from existing metrics/reports. Do not issue production console commands to obtain them.
- Record the size and duration of an already completed backup from existing metadata/logs only.
- Do not create, prune, verify, repair or restore backups for this audit.
- If no reliable source exists, write **NOT OBSERVED** and explain why. Never manufacture a peak or fill missing values with estimates.

### 11.2 Results table

| Metric | Value | Unit | Timestamp/timezone | Source and method | Conditions/confidence |
|---|---:|---|---|---|---|
| Idle CPU | | % | | | |
| Idle memory | | MiB/GiB | | | |
| Peak CPU | | % | | | |
| Peak memory | | MiB/GiB | | | |
| TPS | | ticks/s | | | |
| MSPT mean | | ms | | | |
| MSPT p95 | | ms | | | |
| Disk capacity | | GiB | | | |
| Disk free | | GiB | | | |
| World/instance size | | GiB | | | |
| Latest existing backup size | | GiB | | | |
| Latest existing backup duration | | min | | | |

### 11.3 Measurement source notes

Describe whether each value came from a host metric, systemd/cgroup counter, existing Spark report, Crafty history, backup job metadata or another existing source. Note whether the sample was instantaneous, averaged, historical or unavailable.

Do not conflate host CPU/memory with the Minecraft process's CPU/memory. Distinguish panel/Crafty, Minecraft and other processes where evidence allows.

## 12. Consolidated service and access matrix

| Component/identity | Runs as | Reads | Writes | Controls | Evidence/confidence |
|---|---|---|---|---|---|
| Minecraft | | | | | |
| Crafty | | | | | |
| Existing MCP bridge | | | | | |
| MCP SSH identity | | | | | |
| Nginx | | | | | |
| Other relevant service | | | | | |

Use capability summaries, not secret values or sensitive absolute paths.

## 13. Unknowns, risks and decisions

For every unresolved point, record:

| Item | Verified facts | Unknown | Risk | Safe next evidence/test | Owner decision required? |
|---|---|---|---|---|---|
| Crafty/game lifecycle coupling | | | | Isolated test-instance experiment only | |
| MCP SSH identity reach | | | | Approved read-only scope inspection | |
| Browser UI/Crafty access gate | | | | Owner decision issue #5 | Yes |
| Remote MCP connector ingress | | | | Verify supported auth and official egress guidance at deployment | |
| Shared file ownership | | | | Isolated permissions spike #8 | |
| Installed command set | | | | Confirmed mod inventory | |

Do not implement any mitigation during the baseline audit. Create follow-up issues for newly discovered work.

## 14. Completion checklist

- [ ] Audit timestamp, operator and approved access path recorded.
- [ ] Host/OS/CPU/RAM/swap/cgroup/systemd/filesystem facts recorded or marked unknown.
- [ ] Crafty and Minecraft service/process relationship documented without restarting either.
- [ ] Java, Minecraft, Fabric and installed mod versions recorded.
- [ ] Data paths, ownership, groups, modes and ACLs summarized using aliases.
- [ ] Nginx, firewall, Oracle exposure, listener and RCON state summarized without sensitive values.
- [ ] Existing MCP bridge tools and SSH identity reach documented without secret/key disclosure.
- [ ] Idle/peak CPU and memory, TPS/MSPT, disk and backup metrics recorded with timestamps or marked not observed.
- [ ] Unknowns and evidence gaps are explicit.
- [ ] Report contains no real hostnames, IPs, secrets, keys, tokens, player data or sensitive paths.
- [ ] No production process, service, file, permission, configuration, backup or network state was changed.

## 15. Report publication

After review, save the sanitized findings under `docs/audits/` with a date in the filename. The report must preserve the distinction between verified evidence and owner-reported assumptions.

This checklist itself is not evidence that the audit was performed. Do not mark issue #2 complete until the report is reviewed and all safety/acceptance criteria are satisfied.
