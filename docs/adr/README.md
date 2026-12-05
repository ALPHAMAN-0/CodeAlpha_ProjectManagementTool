# Architecture Decision Records

Each record explains one decision, why it was made and what follows from it. The format
is Nygard style, from [adr.github.io](https://adr.github.io). See the [blank template](template.md).

Records marked "Backfilled" were reconstructed from the code on 2026-12-05. Their original
decision dates are not known.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | unknown |
| [0002](0002-typescript-with-shared-contract-package.md) | Use TypeScript across client, server and a shared contract package | accepted | unknown |
| [0003](0003-mongodb-with-mongoose.md) | Store data in MongoDB with Mongoose and cascade deletes in code | accepted | unknown |
| [0004](0004-jwt-session-in-httponly-cookie.md) | Keep the session in a JWT inside an httpOnly cookie | accepted | unknown |
| [0005](0005-rest-writes-with-socket-broadcast.md) | Send all writes over REST and use Socket.IO only to broadcast | accepted | unknown |
| [0006](0006-sparse-float-ordering.md) | Order cards and columns with sparse float positions | accepted | unknown |

To add a decision: copy [template.md](template.md), take the next free number, and add a
row here. Never edit an accepted record to change its decision. Write a new record that
supersedes it, and change the old record's status to `superseded by ADR-NNNN`.
