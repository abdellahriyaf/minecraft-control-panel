# Minecraft Control Panel — Design Documents

**Status:** Draft v0.2 for review · **Date:** 2026-12-18 · **Stage:** Discovery and architecture (no application code exists yet)
**Source of truth for scope:** the project brief in Notion ("Minecraft Control Panel — Crafty Replacement").

These documents are the Claude-led design input that the brief requires *before* any implementation starts.

| Doc | Purpose |
|---|---|
| [01-product-spec.md](01-product-spec.md) | Goals, personas, requirements with IDs and phases, resource budgets, acceptance criteria for retiring Crafty |
| [02-feature-comparison.md](02-feature-comparison.md) | What the leading panels do best, where each falls short, and a feature matrix against this design |
| [03-architecture.md](03-architecture.md) | Components, process and user layout, the Fabric bridge mod protocol, data model, backups, metrics, migration and rollback |
| [04-security-model.md](04-security-model.md) | Assets, threat model, authentication, RBAC matrix, MCP/AI controls, host hardening, audit |
| [05-decisions.md](05-decisions.md) | Decision log: every major technical choice, the alternatives, the trade-offs, and what would make us revisit it |
| [06-read-only-baseline-audit-checklist.md](06-read-only-baseline-audit-checklist.md) | Read-only inspection procedure for the host, Crafty, Minecraft, MCP bridge, permissions, network and dated baseline measurements (issue #2) |

## The five decisions that matter most

1. **The panel never owns the Minecraft process.** Minecraft runs as its own `systemd` unit; the panel is a controller, so a panel crash, upgrade or compromise cannot take the world down. (ADR-002)
2. **Provisional stack direction: Go + SQLite + an embedded Svelte SPA.** The Go and Svelte choices remain provisional until a target-ARM prototype meets the measured resource and compressed-bundle budgets. (ADR-001, 003, 004)
3. **A small server-side Fabric mod ("bridge") is the only way live player and inventory data is read or written.** Never edit `playerdata/*.dat` for a player who is online. Edits use compare-and-swap so they cannot clobber what the player just did. (ADR-005)
4. **No RCON, no SSH-as-a-tool, no sudo.** Service control goes through `systemd` + a polkit rule scoped to named units. (ADR-006)
5. **AI actions are *proposed* by the agent and *approved* by a human in the panel UI**, out of band. An in-band `confirm: true` flag is not a control, because the model can set it itself. (ADR-009)

## Research limits (read this)

- Panel research is from public documentation, repositories and third-party comparisons found on 2026-12-18. I did **not** install or benchmark any panel. Third-party RAM figures are indicative only; we will measure the live Crafty install in the baseline audit.
- I have **no access to the Oracle host**, and per the brief nothing was inspected or changed on it. Every statement about the current environment comes from the Notion brief and is marked as an assumption to verify in the baseline audit (spec §9).
- Fabric/Minecraft API details (e.g. exact mappings, tick-time accessors) are design intent for 1.20.1 and must be confirmed in a spike before the protocol is frozen.

## Decisions needed from the project owner

Recommendations are in spec §8. In short: Owner-only first release with RBAC in the data model from day one; keep Crafty as fallback until acceptance criteria pass; **make the GitHub repo private before any hostnames, paths, token formats or configuration are committed**. The Go/Svelte stack is a provisional direction until a small prototype meets the measured resource and bundle budgets.

## Follow-up design deliverables (before implementation freeze)

- Specify the Fabric bridge wire protocol: handshake, message types, error codes, version negotiation, compatibility policy and failure behavior.
- Add a tool-by-tool MCP catalog showing arguments, output/redaction, required permission, risk tier, and whether each existing bridge tool is retained, replaced or retired.
- Define the audit event taxonomy and the versioned API endpoint list, including request/response schemas and permission requirements.
- Resolve the remaining host access-gate decision for panel and Crafty before any mutating release.

These are intentionally not invented in this documentation fixup; they remain design work, not implementation tasks.

## Review workflow

Per the brief, implementation must not begin on a feature until its design section here is approved. Suggested gate: owner approves this PR → ChatGPT opens implementation issues referencing requirement IDs (e.g. `PLY-4`) → each PR cites the ADRs it relies on and updates them if it deviates.
