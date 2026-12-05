# Kanvas documentation

Kanvas is a collaborative project management tool: shared boards, drag-and-drop
cards, per-card comments, notifications and live board updates. These docs describe
the code as it is in the repository. They were reconstructed from the source on
2026-12-05.

Start with the [architecture overview](architecture/README.md) if you are new to the
code. For the root-level project overview, setup commands and configuration, see the
repository [README](../README.md).

## What each folder holds

| Folder | Contents |
| --- | --- |
| [architecture/](architecture/README.md) | arc42 architecture document, one file per section (sections 1 to 12). |
| [adr/](adr/README.md) | Architecture Decision Records: why the main technical choices were made. Includes an [index](adr/README.md) and a [blank template](adr/template.md). |
| [requirements/](requirements/traceability-matrix.md) | Requirements traceability matrix (RTM): each requirement linked to its design, its code and its tests. |

Other notes that already exist outside this folder and were not changed:

- `ARCHITECTURE.md`, `CLAUDE.md`, `Client.md`, `Config.md`, `Database.md`,
  `Instruction.md`, `Middleware.md`, `Realtime.md`, `Services.md`, `ServerAPI.md`,
  `Shared.md` in the repository root.
- `obsidian-vault/` (Obsidian notes about the project).

## Docs as code

These rules apply to this repository:

1. Docs live in the repository next to the code.
2. Docs are Markdown. Diagrams are Mermaid, so they render on GitHub.
3. A change to behaviour, structure or configuration changes the matching docs in
   the same pull request as the code.
4. A new architectural decision gets a new ADR. An accepted ADR is never rewritten.
   To change a decision, write a new ADR that supersedes the old one.
5. Every new requirement gets a row in the [traceability matrix](requirements/traceability-matrix.md).
6. Docs must match the code. If code and docs disagree, fix the docs in the same change
   or record the gap in [risks and technical debt](architecture/11-risks-and-technical-debt.md).
