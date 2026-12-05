---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the current
design are hard to recover. The root notes (`ARCHITECTURE.md` and the other root Markdown files,
and `obsidian-vault/`) describe the system but do not record why choices were made. How should
decisions be recorded so they stay next to the code and are easy to review?

## Decision Drivers

* Records must sit in the repository, next to the code they describe.
* Records must be plain text that diffs and reviews well.
* A reader should see the options that were weighed, not only the result.

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository,
is reviewed with the code in the same commit (or pull request), and has a well-known structure that
records options and trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

Changes to the architecture include a new ADR, and the [ADR index](README.md) lists every record.

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because the format is short.
* Bad, because it has no standard place for options and their pros and cons (inferred).

### A wiki page outside the repository

* Good, because it is easy to edit and to format.
* Bad, because it drifts from the code in a different way and is not reviewed with it (inferred).

### No written records

* Good, because nothing new to maintain.
* Bad, because the reasons for the design stay unknown to new contributors.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `docs/04-adr/README.md`,
`ARCHITECTURE.md`, `README.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed.
This record replaces the 2026-12-05 Nygard-format record `0001-record-architecture-decisions.md`. The earliest
git evidence of the decision is commit `66434e8` (2026-12-05), which adds the ADR folder. The architecture notes
it refers to were added on 2026-08-18.

Decisions made before this ADR were backfilled from the code. See the [ADR index](README.md).
MADR: https://adr.github.io/madr/
