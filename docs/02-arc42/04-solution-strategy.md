# 4. Solution strategy

Each row names a key choice, the reason given in the code or README, and the decision record that
explains it in full.

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| One language for client, server and shared rules | TypeScript on the client, the server and the `shared` workspace | [ADR-0002](../04-adr/0002-typescript-with-shared-contract-package.md) |
| One validation rule for the API and the forms | The `shared` workspace holds Zod schemas, DTOs, socket events and ordering maths | [ADR-0002](../04-adr/0002-typescript-with-shared-contract-package.md) |
| Store boards and members | MongoDB with Mongoose 8. Members are embedded in the project. Other relations are references, and deletes cascade in code | [ADR-0003](../04-adr/0003-mongodb-with-mongoose.md) |
| Know who is calling (authentication) | JWT in an `httpOnly` cookie, 7-day lifetime by default | [ADR-0004](../04-adr/0004-jwt-session-in-httponly-cookie.md) |
| One place for authorization (quality goal 1) | All writes are REST calls checked by middleware. Socket.IO only broadcasts | [ADR-0005](../04-adr/0005-rest-writes-with-socket-broadcast.md) |
| Live updates for everyone viewing a board (quality goal 3) | Socket.IO rooms per project and per user; the sender's socket is excluded from its own broadcast | [ADR-0005](../04-adr/0005-rest-writes-with-socket-broadcast.md) |
| Consistent ordering under concurrent edits (quality goal 2) | Sparse float positions. The server computes each midpoint from current neighbours and renormalizes a crowded column | [ADR-0006](../04-adr/0006-sparse-float-ordering.md) |
| Simple deployment (quality goal 4) | One Node process serves the API, the sockets and the built client on one origin | [ADR-0005](../04-adr/0005-rest-writes-with-socket-broadcast.md), [§7](07-deployment-view.md) |
| Client data that matches what the server sends | TanStack Query cache. Live events and local mutations patch it with the same helpers | [ADR-0007](../04-adr/0007-react-single-page-app-with-query-cache.md) |
| Fast, responsive board (quality goal 3) | Optimistic updates with rollback; the originating tab sends its socket id so the server skips it | [ADR-0005](../04-adr/0005-rest-writes-with-socket-broadcast.md), [§6](06-runtime-view.md) |
| Tests without a database to run | Vitest and Supertest against `mongodb-memory-server` | [§10](10-quality-requirements.md), [§8 Testing](08-crosscutting-concepts.md#testing) |
| UI libraries (React 19, Vite, Tailwind CSS v4, dnd-kit, Radix) | Listed in the README stack table. The reasons are not written down. (inferred: general preference for mainstream tools) | Not recorded as an ADR; the client framework is in [ADR-0007](../04-adr/0007-react-single-page-app-with-query-cache.md) |

## Structure choices

- Server modules are grouped by resource: `auth`, `users`, `projects`, `lists`, `tasks`,
  `comments`, `notifications`. Each has a `*.routes.ts` file and, where needed, a `*.service.ts`
  file.
- Authorization is middleware (`server/src/middleware/projectAccess.ts`), so route handlers do not
  repeat membership checks. Role rules that depend on the target member sit in the service layer.
- Realtime code is split into `server/src/realtime/io.ts` (connections and rooms) and
  `server/src/realtime/emit.ts` (typed broadcast helpers).

See [§5](05-building-block-view.md) for the full list of building blocks.

**Evidence:** `README.md` (Architecture, Card ordering, Echoes), `server/src/modules/`, `server/src/middleware/projectAccess.ts`, `server/src/realtime/`, `client/src/lib/queryClient.ts`, `client/src/features/board/cache.ts`
