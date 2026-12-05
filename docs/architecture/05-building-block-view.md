# 5. Building block view

## Level 1: workspaces

The repository has three npm workspaces. `shared` has no server or client code in it.

```mermaid
flowchart TB
    subgraph SH ["shared - @pm/shared"]
        SHC["constants, schemas, types"]
        SHE["events and room names"]
        SHP["position maths"]
    end
    subgraph SV ["server - @pm/server"]
        SVA["Express app and Socket.IO"]
        SVM["modules: REST routes"]
        SVS["services and realtime"]
        SVD["models, db, config"]
    end
    subgraph CL ["client - @pm/client"]
        CLP["pages and features"]
        CLL["lib: api, socket, query cache"]
    end
    DB[("MongoDB")]
    CL -- "imports" --> SH
    SV -- "imports" --> SH
    CL -- "HTTP and WebSocket" --> SV
    SVD -- "Mongoose" --> DB
```

| Block | Responsibility | Source path |
| --- | --- | --- |
| shared | Wire contract: DTOs, Zod schemas, socket events, ordering maths, constants | `shared/src/index.ts` |
| server | REST API, Socket.IO, persistence, SPA hosting | `server/src/index.ts` |
| client | React single-page app | `client/src/main.tsx` |

## Level 2: server

```mermaid
flowchart LR
    APP["app.ts: helmet, JSON, cookies, routers"]
    ROUTER["modules/router.ts"]
    MOD["modules: auth, users, projects, lists, tasks, comments, notifications"]
    MW["middleware: auth, projectAccess, validate, error"]
    SVC["services: notify, cascade"]
    RT["realtime: io.ts, emit.ts"]
    MDL["models: User, Project, List, Task, Comment, Notification"]
    DB[("MongoDB")]
    APP --> ROUTER
    ROUTER --> MOD
    MOD --> MW
    MOD --> SVC
    MOD --> RT
    MW --> MDL
    SVC --> MDL
    SVC --> RT
    RT --> MDL
    MDL --> DB
```

| Block | Responsibility | Source path |
| --- | --- | --- |
| App wiring | Builds the Express app, security headers, SPA fallback, error handler | `server/src/app.ts` |
| Entry point | Connects to MongoDB, starts HTTP and Socket.IO, handles shutdown | `server/src/index.ts` |
| Config | Validates environment variables at boot | `server/src/config/env.ts` |
| Database | Mongoose connection with a retry for the dev database | `server/src/db/connect.ts` |
| Auth middleware | Loads the caller from the cookie | `server/src/middleware/auth.ts` |
| Access middleware | Resolves role per project, list, task or comment, returns 404 for non-members | `server/src/middleware/projectAccess.ts` |
| Validation middleware | Parses bodies and query with Zod | `server/src/middleware/validate.ts` |
| Error middleware | Maps errors to JSON responses | `server/src/middleware/error.ts` |
| Auth module | Register, login, logout, current user | `server/src/modules/auth/auth.routes.ts`, `server/src/modules/auth/auth.service.ts` |
| Users module | Name and email search for pickers | `server/src/modules/users/users.routes.ts` |
| Projects module | Projects, board read, membership and roles | `server/src/modules/projects/projects.routes.ts`, `server/src/modules/projects/projects.service.ts` |
| Lists module | Column create, rename, move, delete | `server/src/modules/lists/lists.routes.ts` |
| Tasks module | Card create, read, update, move, delete, assignee check | `server/src/modules/tasks/tasks.routes.ts`, `server/src/modules/tasks/tasks.service.ts` |
| Comments module | Comment list, create, edit, delete, count upkeep | `server/src/modules/comments/comments.routes.ts` |
| Notifications module | List, mark read, mark all read | `server/src/modules/notifications/notifications.routes.ts` |
| Notification triggers | Creates notifications and pushes them to user rooms | `server/src/services/notify.ts` |
| Cascade deletes | Removes children before parents | `server/src/services/cascade.ts` |
| Realtime connections | Handshake auth, room join with membership check, presence | `server/src/realtime/io.ts` |
| Realtime broadcast | Typed emit helpers that skip the originating socket | `server/src/realtime/emit.ts` |
| Models | Mongoose schemas for the six collections | `server/src/models/User.ts`, `server/src/models/Project.ts`, `server/src/models/List.ts`, `server/src/models/Task.ts`, `server/src/models/Comment.ts`, `server/src/models/Notification.ts` |
| Utilities | Tokens, positions, DTO serializers, duration parsing, params | `server/src/utils/token.ts`, `server/src/utils/position.ts`, `server/src/utils/serialize.ts`, `server/src/utils/duration.ts`, `server/src/utils/params.ts` |
| Dev database | Starts a local `mongod` for `npm run db:dev` | `server/src/devDb.ts` |
| Seed | Fills an empty database with demo data | `server/src/seed.ts` |

## Level 2: client

```mermaid
flowchart LR
    APP["App.tsx: routes and providers"]
    PG["pages: Login, Register, Dashboard, Board, NotFound"]
    FT["features: board, task, projects, notifications, realtime, auth"]
    LIB["lib: api.ts, socket.ts, queryClient.ts"]
    COMP["components: AppShell, Modal, ConnectionBadge, ErrorBoundary, ui"]
    APP --> PG
    PG --> FT
    PG --> COMP
    FT --> LIB
    FT --> COMP
```

| Block | Responsibility | Source path |
| --- | --- | --- |
| Routing and providers | Routes, query client, toaster, error boundary | `client/src/App.tsx` |
| Board screen | Loads the board, opens a card from `?task=` | `client/src/pages/BoardPage.tsx` |
| Dashboard | Project list and create dialog | `client/src/pages/DashboardPage.tsx` |
| Board feature | Columns, cards, drag and drop, mutations, cache helpers | `client/src/features/board/Board.tsx`, `client/src/features/board/hooks.ts`, `client/src/features/board/cache.ts` |
| Card detail | Card dialog and comment thread | `client/src/features/task/TaskDialog.tsx`, `client/src/features/task/CommentThread.tsx` |
| Realtime | Socket subscription, cache patching, connection state | `client/src/features/realtime/useBoardRealtime.ts`, `client/src/features/realtime/useConnection.ts` |
| Notifications | Bell and its queries | `client/src/features/notifications/NotificationBell.tsx`, `client/src/features/notifications/hooks.ts` |
| Auth guards | Redirects signed-out and signed-in users | `client/src/features/auth/guards.tsx`, `client/src/features/auth/hooks.ts` |
| API wrapper | Fetch with cookies, sends `x-socket-id` on writes | `client/src/lib/api.ts` |
| Socket client | One socket per tab, cookie auth | `client/src/lib/socket.ts` |

## Related

- [Runtime view](06-runtime-view.md)
- [Crosscutting concepts](08-crosscutting-concepts.md)
- [Traceability matrix](../requirements/traceability-matrix.md)
