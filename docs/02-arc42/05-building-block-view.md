# 5. Building block view

This section shows the parts of the system and what each one is responsible for. The C4 diagrams
for the same parts are in [C4 Level 2](../03-c4-model/02-container.md) and
[C4 Level 3](../03-c4-model/03-component.md).

## Level 1: workspaces

The repository has three npm workspaces. `shared` holds the contract and no server or client code.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| shared (`@pm/shared`) | Wire contract: DTOs, Zod schemas, socket events, ordering maths, constants | `shared/src/index.ts` |
| server (`@pm/server`) | REST API, Socket.IO, persistence, serving the built client in production | `server/src/index.ts` |
| client (`@pm/client`) | React single-page app | `client/src/main.tsx` |

The client and the server both import `shared`. The client calls the server over HTTP and
WebSocket only. The server reads and writes MongoDB through Mongoose.

## Level 2: server

Diagram: [C4 Level 3, API Server](../03-c4-model/03-component.md#api-server).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| App wiring | Builds the Express app, security headers, JSON body limit, health route, SPA fallback, error handler | `server/src/app.ts` |
| Entry point | Connects to MongoDB, starts HTTP and Socket.IO, handles shutdown | `server/src/index.ts` |
| Config | Validates environment variables at boot | `server/src/config/env.ts` |
| Database | Mongoose connection with a retry for the dev database | `server/src/db/connect.ts` |
| Auth middleware | Loads the caller from the cookie | `server/src/middleware/auth.ts` |
| Access middleware | Resolves role per project, list, card or comment; returns 404 for non-members | `server/src/middleware/projectAccess.ts` |
| Validation middleware | Parses bodies and query strings with Zod | `server/src/middleware/validate.ts` |
| Error middleware | Maps errors to JSON responses | `server/src/middleware/error.ts` |
| Auth module | Register, login, logout, current user | `server/src/modules/auth/auth.routes.ts`, `server/src/modules/auth/auth.service.ts` |
| Users module | Name and email search for the pickers | `server/src/modules/users/users.routes.ts` |
| Projects module | Projects, board read, membership and roles | `server/src/modules/projects/projects.routes.ts`, `server/src/modules/projects/projects.service.ts` |
| Lists module | Column create, rename, move, delete | `server/src/modules/lists/lists.routes.ts` |
| Tasks module | Card create, read, update, move, delete, assignee check | `server/src/modules/tasks/tasks.routes.ts`, `server/src/modules/tasks/tasks.service.ts` |
| Comments module | Comment list, create, edit, delete, comment count | `server/src/modules/comments/comments.routes.ts` |
| Notifications module | List, mark read, mark all read | `server/src/modules/notifications/notifications.routes.ts` |
| Notify service | Creates notifications and pushes them to user rooms | `server/src/services/notify.ts` |
| Cascade service | Removes children before parents | `server/src/services/cascade.ts` |
| Realtime gateway | Handshake authentication, room join with membership check, presence | `server/src/realtime/io.ts` |
| Realtime emitter | Typed broadcast helpers that skip the sender's socket | `server/src/realtime/emit.ts` |
| Models | Mongoose schemas for the six collections | `server/src/models/User.ts`, `server/src/models/Project.ts`, `server/src/models/List.ts`, `server/src/models/Task.ts`, `server/src/models/Comment.ts`, `server/src/models/Notification.ts` |
| Utilities | Tokens, positions, DTO serializers, duration parsing, params | `server/src/utils/token.ts`, `server/src/utils/position.ts`, `server/src/utils/serialize.ts`, `server/src/utils/duration.ts`, `server/src/utils/params.ts` |
| Dev database | Starts a local `mongod` for `npm run db:dev` | `server/src/devDb.ts` |
| Seed | Fills an empty database with demo data | `server/src/seed.ts` |

## Level 2: client

Diagram: [C4 Level 3, Web App](../03-c4-model/03-component.md#web-app).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Routing and providers | Routes, query client, toaster, error boundary | `client/src/App.tsx` |
| Board screen | Loads the board, opens a card from `?task=` and subscribes to live events | `client/src/pages/BoardPage.tsx` |
| Dashboard | Project list and create dialog | `client/src/pages/DashboardPage.tsx`, `client/src/features/projects/CreateProjectDialog.tsx` |
| Board feature | Columns, cards, drag and drop, mutations, cache helpers | `client/src/features/board/Board.tsx`, `client/src/features/board/hooks.ts`, `client/src/features/board/cache.ts` |
| Card detail | Card dialog and comment thread | `client/src/features/task/TaskDialog.tsx`, `client/src/features/task/CommentThread.tsx` |
| Realtime | Socket subscription, cache patching, connection state | `client/src/features/realtime/useBoardRealtime.ts`, `client/src/features/realtime/useConnection.ts` |
| Notifications | Bell, its queries and its live stream | `client/src/features/notifications/NotificationBell.tsx`, `client/src/features/notifications/hooks.ts` |
| Auth guards | Redirects signed-out and signed-in users | `client/src/features/auth/guards.tsx`, `client/src/features/auth/hooks.ts` |
| API wrapper | Fetch with cookies; sends `x-socket-id` on writes | `client/src/lib/api.ts` |
| Socket client | One socket per tab, cookie authentication | `client/src/lib/socket.ts` |

## Important interfaces

- **REST under `/api`:** the contract is the Zod schemas and DTO types in `shared`
  (`shared/src/schemas.ts`, `shared/src/types.ts`).
- **Socket.IO events:** the server-to-client events and the two client events (`project:join`,
  `project:leave`) are typed in `shared/src/events.ts`. Room names come from `roomForProject` and
  `roomForUser` in the same file.
- **Socket id header:** `x-socket-id` carries the sender's socket id on writes
  (`SOCKET_ID_HEADER` in `shared/src/constants.ts`).

## Related

- [Runtime view](06-runtime-view.md)
- [Crosscutting concepts](08-crosscutting-concepts.md)
- [Traceability matrix](../05-rtm/README.md)

**Evidence:** `server/src/app.ts`, `server/src/modules/router.ts`, `server/src/realtime/io.ts`, `client/src/App.tsx`, `client/src/pages/BoardPage.tsx`, `shared/src/events.ts`
