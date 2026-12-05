# C4 Level 3: Components, the parts inside each container

This page zooms into the two containers with real internal structure: the API Server and the
Web App. A component is a group of files that does one job. The database has no components to
show.

## API Server

This diagram shows the modules, middleware and services of the [API Server](02-container.md).
Every module passes through the Auth Middleware and the Error Middleware. Only the main arrows
are drawn.

```mermaid
flowchart TB
    web["<b>Web App</b><br/>[Container: React single-page app]"]
    subgraph apiBoundary ["API Server [Container: Node.js, Express 5, Socket.IO]"]
        authMod["<b>Auth Module</b><br/>[Component: Express router]<br/>Sign up, sign in, sign out and the current user"]
        usersMod["<b>Users Module</b><br/>[Component: Express router]<br/>Searches accounts by name or email"]
        projMod["<b>Projects Module</b><br/>[Component: Express router]<br/>Projects, board read, members and roles"]
        boardMod["<b>Lists and Tasks Module</b><br/>[Component: Express router]<br/>Columns and cards: create, edit, move and delete"]
        commentMod["<b>Comments Module</b><br/>[Component: Express router]<br/>Comment thread of a card"]
        notifMod["<b>Notifications Module</b><br/>[Component: Express router]<br/>Lists notifications and marks them read"]
        authMw["<b>Auth Middleware</b><br/>[Component: Express middleware]<br/>Loads the caller from the session cookie"]
        accessMw["<b>Access Middleware</b><br/>[Component: Express middleware]<br/>Finds the caller's role in a project and answers 404 to non-members"]
        validateMw["<b>Validation Middleware</b><br/>[Component: Zod schemas]<br/>Parses request bodies and query strings"]
        errorMw["<b>Error Middleware</b><br/>[Component: Express middleware]<br/>Maps errors to JSON responses"]
        notify["<b>Notify Service</b><br/>[Component: TypeScript]<br/>Creates notifications for recipients"]
        cascade["<b>Cascade Service</b><br/>[Component: TypeScript]<br/>Deletes child records before their parents"]
        gateway["<b>Realtime Gateway</b><br/>[Component: Socket.IO server]<br/>Checks the handshake cookie, manages project rooms and presence"]
        emitter["<b>Realtime Emitter</b><br/>[Component: TypeScript]<br/>Broadcasts typed events and skips the sender's socket"]
        models["<b>Mongoose Models</b><br/>[Component: Mongoose 8]<br/>Schemas for the six collections"]
    end
    db[("<b>Database</b><br/>[Container: MongoDB]")]

    web -->|"REST calls under /api<br/>[JSON over HTTPS]"| authMod
    web -->|"REST calls under /api<br/>[JSON over HTTPS]"| usersMod
    web -->|"REST calls under /api<br/>[JSON over HTTPS]"| projMod
    web -->|"REST calls under /api<br/>[JSON over HTTPS]"| boardMod
    web -->|"REST calls under /api<br/>[JSON over HTTPS]"| commentMod
    web -->|"REST calls under /api<br/>[JSON over HTTPS]"| notifMod
    web <-->|"Joins project rooms and receives events<br/>[WebSocket, Socket.IO]"| gateway
    projMod -->|"Requires the role for each action"| accessMw
    boardMod -->|"Requires the role for each action"| accessMw
    commentMod -->|"Requires the role for each action"| accessMw
    usersMod -->|"Requires a signed-in caller"| authMw
    notifMod -->|"Requires a signed-in caller"| authMw
    authMod -->|"Checks sign-up and sign-in bodies"| validateMw
    projMod -->|"Broadcasts member and project changes"| emitter
    boardMod -->|"Broadcasts column and card changes"| emitter
    commentMod -->|"Broadcasts comment changes"| emitter
    boardMod -->|"Notifies assignees"| notify
    commentMod -->|"Notifies assignees and creator"| notify
    projMod -->|"Notifies added or re-roled members"| notify
    notify -->|"Pushes each notification to the user room"| emitter
    projMod -->|"Deletes a project's children"| cascade
    boardMod -->|"Deletes a column's or card's children"| cascade
    gateway -->|"Hands over the Socket.IO server"| emitter
    gateway -->|"Checks project membership on join"| models
    accessMw -->|"Reads projects, columns, cards and comments"| models
    cascade -->|"Deletes documents"| models
    models -->|"Reads and writes documents<br/>[MongoDB wire protocol]"| db

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class web,db c4container
    class authMod,usersMod,projMod,boardMod,commentMod,notifMod,authMw,accessMw,validateMw,errorMw,notify,cascade,gateway,emitter,models c4component
    style apiBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Auth Module | Component | Express router | Sign up, sign in, sign out, current user. Rate limited. | `server/src/modules/auth/auth.routes.ts` |
| Users Module | Component | Express router | Account search for the member and assignee pickers | `server/src/modules/users/users.routes.ts` |
| Projects Module | Component | Express router, service | Projects, board read, members and roles | `server/src/modules/projects/projects.routes.ts` |
| Lists and Tasks Module | Component | Express router, service | Columns and cards: create, read, update, move, delete | `server/src/modules/lists/lists.routes.ts`, `server/src/modules/tasks/tasks.routes.ts` |
| Comments Module | Component | Express router | Comment list, create, edit, delete | `server/src/modules/comments/comments.routes.ts` |
| Notifications Module | Component | Express router | List, mark one read, mark all read | `server/src/modules/notifications/notifications.routes.ts` |
| Auth Middleware | Component | Express middleware | Verifies the session cookie and loads the user | `server/src/middleware/auth.ts` |
| Access Middleware | Component | Express middleware | Resolves the role per project, list, card or comment | `server/src/middleware/projectAccess.ts` |
| Validation Middleware | Component | Zod | Parses bodies and queries with the shared schemas | `server/src/middleware/validate.ts`, `shared/src/schemas.ts` |
| Error Middleware | Component | Express middleware | Maps errors to JSON with the right status code | `server/src/middleware/error.ts` |
| Notify Service | Component | TypeScript | Creates notifications and pushes them to user rooms | `server/src/services/notify.ts` |
| Cascade Service | Component | TypeScript | Removes child records first, without a transaction | `server/src/services/cascade.ts` |
| Realtime Gateway | Component | Socket.IO server | Authenticates the handshake, joins project rooms after a membership check, sends presence | `server/src/realtime/io.ts` |
| Realtime Emitter | Component | TypeScript | Typed broadcast helpers that skip the sender's socket | `server/src/realtime/emit.ts` |
| Mongoose Models | Component | Mongoose 8 | Schemas for users, projects, lists, tasks, comments and notifications | `server/src/models/` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Web App | Modules (six routers) | REST calls under `/api` | JSON over HTTPS |
| Web App | Realtime Gateway | Joins a project room; receives events | WebSocket, Socket.IO |
| Projects, Lists and Tasks, Comments Modules | Access Middleware | Checks the caller's role | Function call |
| Users, Notifications Modules | Auth Middleware | Requires a signed-in caller | Function call |
| Projects, Lists and Tasks, Comments Modules | Realtime Emitter | Broadcasts changes to a project room | Function call |
| Notify Service | Realtime Emitter | Pushes a notification to one user room | Function call |
| Projects, Lists and Tasks, Comments Modules | Notify Service | Creates notifications | Function call |
| Projects, Lists and Tasks Modules | Cascade Service | Deletes children before parents | Function call |
| Realtime Gateway | Mongoose Models | Checks membership when a socket joins | Function call |
| Mongoose Models | Database | Reads and writes documents | MongoDB wire protocol |

**Evidence:** `server/src/app.ts`, `server/src/modules/router.ts`, `server/src/middleware/`, `server/src/modules/`, `server/src/services/`, `server/src/realtime/`

## Web App

This diagram shows the parts of the [Web App](02-container.md). Pages choose features, and features
read and write the server data through the Query Cache.

```mermaid
flowchart TB
    api["<b>API Server</b><br/>[Container: Express and Socket.IO]"]
    subgraph webBoundary ["Web App [Container: React single-page app]"]
        pages["<b>Pages</b><br/>[Component: React Router]<br/>Login, register, dashboard, board and not found"]
        authG["<b>Auth Guards</b><br/>[Component: React]<br/>Sends signed-out users to sign-in and signed-in users away from it"]
        projF["<b>Projects Feature</b><br/>[Component: React]<br/>Project list and the create dialog"]
        boardF["<b>Board Feature</b><br/>[Component: React and dnd-kit]<br/>Columns, cards, drag and drop, optimistic mutations"]
        taskF["<b>Task Feature</b><br/>[Component: React]<br/>Card dialog and comment thread"]
        notifF["<b>Notifications Feature</b><br/>[Component: React]<br/>Bell, unread count and read state"]
        rtF["<b>Realtime Feature</b><br/>[Component: React hooks]<br/>Subscribes a board to live events and patches the cache"]
        apiC["<b>API Client</b><br/>[Component: fetch wrapper]<br/>Sends the cookie on every call and the socket id on writes"]
        sockC["<b>Socket Client</b><br/>[Component: Socket.IO client]<br/>One socket per tab, authenticated by the cookie"]
        cache["<b>Query Cache</b><br/>[Component: TanStack Query]<br/>Holds server data and the helpers that patch it"]
    end

    pages -->|"Guards routes using"| authG
    pages -->|"Shows the project list using"| projF
    pages -->|"Shows the board using"| boardF
    pages -->|"Opens a card using"| taskF
    pages -->|"Subscribes the board using"| rtF
    pages -->|"Shows the bell using"| notifF
    projF -->|"Reads and writes through"| apiC
    boardF -->|"Reads and writes through"| apiC
    taskF -->|"Reads and writes through"| apiC
    notifF -->|"Reads and writes through"| apiC
    boardF -->|"Patches the board in"| cache
    taskF -->|"Patches the comment thread in"| cache
    rtF -->|"Patches the cache from live events in"| cache
    rtF -->|"Joins the project room through"| sockC
    apiC -->|"REST calls under /api<br/>[JSON over HTTPS]"| api
    sockC <-->|"Live events<br/>[WebSocket, Socket.IO]"| api

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class api c4container
    class pages,authG,projF,boardF,taskF,notifF,rtF,apiC,sockC,cache c4component
    style webBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

### Elements

| Element | Type | Technology | Responsibility | Source path |
|---------|------|------------|----------------|-------------|
| Pages | Component | React Router | Login, register, dashboard, board and not-found screens; the app's routes | `client/src/App.tsx`, `client/src/pages/` |
| Auth Guards | Component | React | Route guards for signed-in and signed-out users | `client/src/features/auth/guards.tsx`, `client/src/features/auth/hooks.ts` |
| Projects Feature | Component | React | Project list and the create dialog | `client/src/features/projects/` |
| Board Feature | Component | React, dnd-kit | Board screen, columns, cards, drag and drop, optimistic mutations | `client/src/features/board/` |
| Task Feature | Component | React | Card dialog and its comment thread | `client/src/features/task/` |
| Notifications Feature | Component | React | Bell, unread count, read state | `client/src/features/notifications/` |
| Realtime Feature | Component | React hooks | Board subscription, cache patching from events, connection state | `client/src/features/realtime/` |
| API Client | Component | fetch | REST wrapper that sends the cookie and the socket id | `client/src/lib/api.ts` |
| Socket Client | Component | Socket.IO client | One socket per tab | `client/src/lib/socket.ts` |
| Query Cache | Component | TanStack Query | Server data cache and the query client settings | `client/src/lib/queryClient.ts`, `client/src/features/board/cache.ts` |

### Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Pages | Auth Guards, feature components | Selects the feature for each screen | Component render |
| Features | API Client | Reads and writes through REST | JSON over HTTPS |
| Board, Task and Realtime Features | Query Cache | Patches the cached board and comment thread | In-memory cache |
| Realtime Feature | Socket Client | Joins and leaves a project room | WebSocket, Socket.IO |
| API Client | API Server | REST calls under `/api` | JSON over HTTPS |
| Socket Client | API Server | Live events | WebSocket, Socket.IO |

**Evidence:** `client/src/App.tsx`, `client/src/pages/`, `client/src/features/`, `client/src/lib/`
