# 9. Architecture decisions

Each decision is recorded as an ADR in the [ADR folder](../adr/README.md). The table
below links every record. Dates are `unknown` because the repository has no dated
decision records and the git history was not read for this reconstruction.

| ADR | Title | Status | Date |
| --- | --- | --- | --- |
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | unknown |
| [0002](../adr/0002-typescript-with-shared-contract-package.md) | Use TypeScript across client, server and a shared contract package | accepted | unknown |
| [0003](../adr/0003-mongodb-with-mongoose.md) | Store data in MongoDB with Mongoose and cascade deletes in code | accepted | unknown |
| [0004](../adr/0004-jwt-session-in-httponly-cookie.md) | Keep the session in a JWT inside an httpOnly cookie | accepted | unknown |
| [0005](../adr/0005-rest-writes-with-socket-broadcast.md) | Send all writes over REST and use Socket.IO only to broadcast | accepted | unknown |
| [0006](../adr/0006-sparse-float-ordering.md) | Order cards and columns with sparse float positions | accepted | unknown |

Decisions that are not recorded as ADRs are listed in [§4](04-solution-strategy.md).
They are the client state approach, the UI libraries and the test stack. They are small
enough that a separate record would add little.
