# 4. Solution strategy

Each row names a key choice, the reason given in the code or README, and the decision
record that explains it in full.

| Area | Choice | Reason (source) | Decision record |
| --- | --- | --- | --- |
| Language | TypeScript on client, server and shared code | One language for all three workspaces. Shared types give one contract. | [ADR-0002](../adr/0002-typescript-with-shared-contract-package.md) |
| Shared contract | `shared` workspace holds Zod schemas, DTOs, socket events and ordering maths | Client forms and server validation use the same schema (README "Project layout"). | [ADR-0002](../adr/0002-typescript-with-shared-contract-package.md) |
| Data store | MongoDB with Mongoose 8 | Documents fit boards and nested project members. Relations are kept by hand (`server/src/services/cascade.ts`). | [ADR-0003](../adr/0003-mongodb-with-mongoose.md) |
| Authentication | JWT in an `httpOnly` cookie, 7-day lifetime | The token is not readable from JavaScript (README "Accounts"). | [ADR-0004](../adr/0004-jwt-session-in-httponly-cookie.md) |
| Write path | Writes are REST only. Socket.IO only broadcasts. | One place for authorization (README "One rule holds the design together"). | [ADR-0005](../adr/0005-rest-writes-with-socket-broadcast.md) |
| Ordering | Sparse float positions, midpoint between neighbours, server computes the value | One drag writes one document and cannot disturb other cards (README "Card ordering"). | [ADR-0006](../adr/0006-sparse-float-ordering.md) |
| Deployment | One Node process serves API, sockets and SPA | No CORS, one origin, simple hosting (README "Architecture"). | [ADR-0005](../adr/0005-rest-writes-with-socket-broadcast.md) and [§7](07-deployment-view.md) |
| Client state | TanStack Query cache, patched by the same helpers for local and remote changes | Local and remote changes end in the same state (`client/src/features/board/cache.ts`). | Not recorded as an ADR. See [§5](05-building-block-view.md). |
| Client UI | React 19, Vite, Tailwind CSS v4, `@dnd-kit`, Radix primitives | Listed in the README stack table. The choice reasons are not written down (inferred: general preference for mainstream tools). | Not recorded as an ADR. |
| Tests | Vitest and Supertest against `mongodb-memory-server` | No external database needed for tests (README "Tests"). | [§10](10-quality-requirements.md) |

## Structure choices

- Server modules are grouped by resource: `auth`, `users`, `projects`, `lists`, `tasks`,
  `comments`, `notifications`. Each has a `*.routes.ts` file and, where needed, a `*.service.ts`
  file.
- Authorization is middleware (`server/src/middleware/projectAccess.ts`), so route handlers
  do not repeat membership checks.
- Realtime code is split into `server/src/realtime/io.ts` (connections and rooms) and
  `server/src/realtime/emit.ts` (typed broadcast helpers).

See [§5](05-building-block-view.md) for the full block list.
