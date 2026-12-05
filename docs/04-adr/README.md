# Architecture Decision Records

This folder records the significant technical decisions of Kanvas in the
[MADR 4.0](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.
Each record gives the context, the options that were considered, the decision and its
consequences. The [blank template](template.md) is the starting point for a new record.

Records marked "Backfilled" were written from the code, not from a decision log. The original
reasoning was not recorded, so points marked `(inferred)` are reconstructed. The dates are the
earliest git evidence for each decision.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-typescript-with-shared-contract-package.md) | Use TypeScript across client, server and a shared contract package | accepted | 2026-08-18 |
| [0003](0003-mongodb-with-mongoose.md) | Store data in MongoDB with Mongoose and cascade deletes in code | accepted | 2026-08-18 |
| [0004](0004-jwt-session-in-httponly-cookie.md) | Keep the session in a JWT inside an httpOnly cookie | accepted | 2026-08-18 |
| [0005](0005-rest-writes-with-socket-broadcast.md) | Send all writes over REST and use Socket.IO only to broadcast | accepted | 2026-08-18 |
| [0006](0006-sparse-float-ordering.md) | Order cards and columns with sparse float positions | accepted | 2026-08-18 |
| [0007](0007-react-single-page-app-with-query-cache.md) | Build the client as a React single-page app with a TanStack Query cache | accepted | 2026-08-18 |

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed` and include it in the same commit (or pull request) as the
   code change.
3. Set `status: accepted` when the change is in `main`, and add a row to this table and to
   [arc42 §9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
