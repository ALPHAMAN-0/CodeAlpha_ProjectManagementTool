# 6. Runtime view

Four scenarios show the most important paths through the code. Each one follows the route handler
or the client hook named under it. The participant names match [C4 Level 2](../03-c4-model/02-container.md)
and [Level 3](../03-c4-model/03-component.md).

## Scenario 1: move a card to another column

A team member drags a card to another column. The browser predicts the new position with the same
`calcPosition` function the server uses, and the server recomputes it from the current neighbours.

Source: `client/src/features/board/hooks.ts` (client mutation), `server/src/modules/tasks/tasks.routes.ts` (`PATCH /:taskId/move`).

```mermaid
sequenceDiagram
    participant Tab as Web App (moving tab)
    participant API as API Server
    participant DB as Database
    participant Room as Project room
    Tab->>Tab: Apply optimistic move with calcPosition
    Tab->>API: PATCH /api/tasks/taskId/move with list, prevTaskId and nextTaskId
    API->>API: Auth middleware, then access middleware (member)
    API->>DB: Find target list inside the same project
    API->>DB: Read current positions of the neighbour cards
    API->>DB: Save card with new list and position
    API->>Room: task:moved to everyone except the sender socket
    alt gap below threshold
        API->>DB: Rewrite positions of the column
        API->>Room: tasks:renormalized to everyone
    end
    API-->>Tab: 200 with the saved card
    Tab->>Tab: Settle cache with the server value
```

On an error response the client restores the snapshot it took before the optimistic change, and
shows a toast.

Notable points:

- The target column must belong to the same project. Otherwise a member of two projects could drag
  a card from one board into another (`tasks.routes.ts`, `List.findOne` with the project id).
- The neighbour ids come from the client; their positions are read on the server.
- The renormalize broadcast goes to everyone, including the mover, because their optimistic
  positions are now wrong too.

## Scenario 2: comment on a card

A team member posts a comment. Its author's tab is excluded from the live event, and assignees and
the card creator get a notification.

Source: `server/src/modules/comments/comments.routes.ts` (`POST /`), `server/src/services/notify.ts` (`notifyTaskComment`).

```mermaid
sequenceDiagram
    participant Author as Web App (author tab)
    participant API as API Server
    participant DB as Database
    participant Room as Project room
    participant User as Other user room
    Author->>API: POST /api/tasks/taskId/comments
    API->>API: Auth middleware, then access middleware (member)
    API->>DB: Create comment
    API->>DB: Increment commentCount on the card
    API->>Room: comment:created except sender socket
    API->>DB: Find assignees and creator of the card
    API->>DB: Insert one notification per recipient, skipping the author
    API->>User: notification:new with unread count
    API-->>Author: 201 with comment and commentCount
```

The author's tab is excluded from the broadcast, so it does not receive its own comment as an
event. The `comment:created` handler in `client/src/features/realtime/useBoardRealtime.ts` also
skips a comment that is already in the thread, for example after a refetch that ran at the same
time.

## Scenario 3: sign in and open the app

A visitor signs in. The browser keeps the user in its cache and the cookie does the rest.

Source: `server/src/modules/auth/auth.routes.ts` (`POST /login`), `client/src/features/auth/hooks.ts`.

```mermaid
sequenceDiagram
    participant Browser as Web App
    participant API as API Server
    participant DB as Database
    Browser->>API: POST /api/auth/login with email and password
    API->>API: Auth rate limiter, then Zod validation
    API->>DB: Find user by email, including the password hash
    API->>API: bcrypt compare, or a dummy compare if no user
    API-->>Browser: 200 with user and Set-Cookie httpOnly
    Browser->>Browser: Store user in the me query cache
    Browser->>API: Later GET /api/auth/me with the cookie
    API->>DB: Load user by id from the token subject
    API-->>Browser: 200 with user
```

The first load of any protected route calls `GET /api/auth/me`. A 401 means signed out. The
limiter allows 20 sign-in or sign-up attempts per 15 minutes per client.

## Scenario 4: open a board and join its live room

A team member opens a board. The board is loaded over REST, and the socket joins the project room
after a membership check.

Source: `client/src/pages/BoardPage.tsx`, `client/src/features/realtime/useBoardRealtime.ts`, `server/src/realtime/io.ts`.

```mermaid
sequenceDiagram
    participant Browser as Web App
    participant API as API Server
    participant IO as Realtime Gateway
    participant DB as Database
    Browser->>API: GET /api/projects/projectId
    API->>DB: Check membership, load project, lists and cards
    API-->>Browser: 200 with board
    Browser->>IO: Connect with the auth cookie in the handshake
    IO->>IO: Verify token and set socket user id
    IO->>IO: Join personal user room
    Browser->>IO: project:join with projectId
    IO->>DB: Check the user is a member of the project
    IO->>IO: Join project room
    IO-->>Browser: presence:update to everyone in the room
```

If the socket reconnects, the client joins the room again and invalidates the board query, so it
refetches the board rather than trusting its patched cache.

**Evidence:** `server/src/modules/tasks/tasks.routes.ts`, `server/src/modules/comments/comments.routes.ts`, `server/src/modules/auth/auth.routes.ts`, `server/src/realtime/io.ts`, `client/src/features/realtime/useBoardRealtime.ts`, `client/src/pages/BoardPage.tsx`
