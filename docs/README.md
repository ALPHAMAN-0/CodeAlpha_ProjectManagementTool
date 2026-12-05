# Kanvas documentation

Kanvas is a collaborative project management tool: shared boards, drag-and-drop cards, per-card
comments, in-app notifications and live board updates. It is one Node.js process (Express 5 and
Socket.IO) with a React single-page app and MongoDB. These docs describe the code as it is at
commit `66434e8`.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context → containers → components → code | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement → design → code → test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are… | Read |
|----------|------|
| New to the project | [arc42 §1 Introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running or deploying it | [arc42 §7 Deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

These files live outside this folder. They were not changed by this documentation set.

- `README.md` in the repository root: product overview, setup commands, configuration and security notes.
- `ARCHITECTURE.md`, `ServerAPI.md`, `Realtime.md`, `Client.md`, `Config.md`, `Database.md`,
  `Instruction.md`, `Middleware.md`, `Services.md`, `Shared.md` in the repository root: older notes
  about parts of the system.
- `obsidian-vault/` (Obsidian notes about the project).

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `66434e8` | Whole repository. Migrated from the 2026-12-05 layout (arc42 in `architecture/`, ADRs in `adr/`, RTM in `requirements/`) to the five pillars. Code as of this commit. |
