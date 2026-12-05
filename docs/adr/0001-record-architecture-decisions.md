# ADR-0001: Record architecture decisions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the Date above is unknown.

## Context
The project has several structural choices that are not obvious from the code: a shared
contract package, a single-process deployment, cookie-based sessions and server-side
ordering. The repository has no decision log of its own. The notes that exist (root
Markdown files and an Obsidian vault) describe the system but do not record why choices
were made. A new contributor cannot tell which choices are firm.

## Decision
We record each significant architecture decision as a numbered Markdown file in `docs/adr/`,
using the Nygard format. Each record has a context, a decision, the alternatives and the
consequences. Accepted records are not edited. A change of decision gets a new record.

## Alternatives Considered
### Alternative 1: Keep decisions in the README or the root notes
- **Pros**: Nothing new to maintain. Readers already open the README.
- **Cons**: Decisions are mixed with setup and feature text. They cannot be superseded cleanly.
- **Why not**: The repository already has several overlapping notes. Adding decisions to them
  would make the overlap worse. (inferred)

### Alternative 2: Record decisions in a wiki outside the repository
- **Pros**: Easy to edit and to format.
- **Cons**: It is separate from the code, so it drifts from the code in a different way.
- **Why not**: The docs-as-code rule in [docs/README.md](../README.md) keeps docs in the same pull request as the code. (inferred)

## Consequences
### Positive
- Each non-obvious choice has one place to look.
- Superseded decisions remain visible, with the reason they changed.

### Negative
- Each decision needs a short written record. This takes effort on every relevant change.

### Risks
- Records can go stale if contributors skip them. The docs-as-code rules in
  [docs/README.md](../README.md) ask for a record with each new decision.
