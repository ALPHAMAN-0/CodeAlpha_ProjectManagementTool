# 6. Runtime view

Four scenarios show the important paths through the code. Each one is taken from the
route handler or the client hook named under it.

## Scenario 1: move a card to another column

Source: `client/src/features/board/hooks.ts` (client mutation), `server/src/modules/tasks/tasks.routes.ts` (`PATCH /:taskId/move`).

The browser predicts the new position with the same `calcPosition` function the server
uses. The server then recomputes the position from the current neighbours, so the
values can differ only when a neighbour moved in between.

```mermaid
sequenceDiagram
    participant Tab as Moving tab
    participant API as Express API
    participant DB as MongoDB
    participant Room as Project room
    Tab->>Tab: apply optimistic move with calcPosition
    Tab->>API: PATCH /api/tasks/taskId/move with list, prevTaskId, nextTaskId
    API->>API: requireAuth then requireTaskAccess member
    API->>DB: find target list inside the same project
    API->>DB: read current positions of the neighbour cards
    API->>DB: save card with new list and position
    API->>Room: task:moved to everyone except the sender socket
    alt gap below threshold
        API->>DB: rewrite positions of the column
        API->>Room: tasks:renormalized to everyone
    end
    API-->>Tab: 200 with the saved card
    Tab->>Tab: settle cache with server value
```

On an error response the client restores the snapshot taken before the optimistic
change and shows a toast.

## Scenario 2: comment on a card

Source: `server/src/modules/comments/comments.routes.ts` (`POST /`), `server/src/services/notify.ts` (`notifyTaskComment`).

```mermaid
sequenceDiagram
    participant Author as Author tab
    participant API as Express API
    participant DB as MongoDB
    participant Room as Project room
    participant User as Other user socket room
    Author->>API: POST /api/tasks/taskId/comments
    API->>API: requireAuth then requireTaskAccess member
    API->>DB: create comment
    API->>DB: increment commentCount on the card
    API->>Room: comment:created except sender socket
    API->>DB: find assignees and creator of the card
    API->>DB: insert one notification per recipient, skipping the author
    API->>User: notification:new with unread count
    API-->>Author: 201 with comment and commentCount
```

The author's tab is excluded from the broadcast, so it does not receive its own comment
as an event. The `comment:created` handler also skips a comment that is already in the
thread, for example after a refetch that ran at the same time.

## Scenario 3: sign in and open the app

Source: `server/src/modules/auth/auth.routes.ts` (`POST /login`), `client/src/features/auth/hooks.ts`.

```mermaid
sequenceDiagram
    participant Browser as Browser
    participant API as Express API
    participant DB as MongoDB
    Browser->>API: POST /api/auth/login with email and password
    API->>API: auth rate limiter, then Zod validation
    API->>DB: find user by email, including the password hash
    API->>API: bcrypt compare, or a dummy compare if no user
    API-->>Browser: 200 with user and Set-Cookie httpOnly
    Browser->>Browser: store user in the me query cache
    Browser->>API: later GET /api/auth/me with the cookie
    API->>DB: load user by id from the token subject
    API-->>Browser: 200 with user
```

The first load of any protected route calls `GET /api/auth/me`. A 401 means signed out.

## Scenario 4: open a board and join its live room

Source: `client/src/pages/BoardPage.tsx`, `client/src/features/realtime/useBoardRealtime.ts`, `server/src/realtime/io.ts`.

```mermaid
sequenceDiagram
    participant Browser as Browser
    participant API as Express API
    participant IO as Socket.IO
    participant DB as MongoDB
    Browser->>API: GET /api/projects/projectId
    API->>DB: check membership, load project, lists and cards
    API-->>Browser: 200 with board
    Browser->>IO: connect with the auth cookie in the handshake
    IO->>IO: verify token and set socket user id
    IO->>IO: join personal user room
    Browser->>IO: project:join with projectId
    IO->>DB: check the user is a member of the project
    IO->>IO: join project room
    IO-->>Browser: presence:update to everyone in the room
```

If the socket reconnects, the client joins the room again and invalidates the board
query, so it refetches the board rather than trusting its patched cache.
