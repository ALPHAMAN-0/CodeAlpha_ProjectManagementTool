# 9. Architecture decisions

Each decision is recorded as a MADR file in the [ADR folder](../04-adr/README.md). The table below
links every record. Dates are the earliest git evidence for each decision.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](../04-adr/0002-typescript-with-shared-contract-package.md) | Use TypeScript across client, server and a shared contract package | accepted | 2026-08-18 |
| [0003](../04-adr/0003-mongodb-with-mongoose.md) | Store data in MongoDB with Mongoose and cascade deletes in code | accepted | 2026-08-18 |
| [0004](../04-adr/0004-jwt-session-in-httponly-cookie.md) | Keep the session in a JWT inside an httpOnly cookie | accepted | 2026-08-18 |
| [0005](../04-adr/0005-rest-writes-with-socket-broadcast.md) | Send all writes over REST and use Socket.IO only to broadcast | accepted | 2026-08-18 |
| [0006](../04-adr/0006-sparse-float-ordering.md) | Order cards and columns with sparse float positions | accepted | 2026-08-18 |
| [0007](../04-adr/0007-react-single-page-app-with-query-cache.md) | Build the client as a React single-page app with a TanStack Query cache | accepted | 2026-08-18 |

Decisions that are not recorded as ADRs are listed in [§4](04-solution-strategy.md): the UI
libraries and the choice of individual helper libraries.

**Evidence:** `docs/04-adr/README.md`, `shared/src/position.ts`, `server/src/models/Task.ts`, `server/src/utils/token.ts`, `server/src/realtime/io.ts`, `client/src/lib/queryClient.ts`
