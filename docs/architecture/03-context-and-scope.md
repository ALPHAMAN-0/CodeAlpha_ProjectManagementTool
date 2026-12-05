# 3. Context and scope

## Business context

| Actor | Input to Kanvas | Output from Kanvas |
| --- | --- | --- |
| Team member | Sign-up, projects, cards, comments, moves | Board views, notifications, live updates |
| Project owner or admin | Membership changes, role changes, project settings | Notifications to the people affected |

Kanvas has no paying customers, billing or external partners in the code.

## Technical context

Kanvas has three runtime neighbours. It calls no third-party API.

| Neighbour | Protocol | Used for |
| --- | --- | --- |
| Web browser (React SPA) | HTTP `fetch` to `/api`, and WebSocket at `/socket.io` | All reads and writes, and live events |
| MongoDB | MongoDB wire protocol, through Mongoose | Users, projects, columns, cards, comments, notifications |

The browser downloads the SPA from the same process in production. In development,
Vite serves the SPA and proxies `/api` and `/socket.io` to the API on port 4000.
See [`client/vite.config.ts`](../../client/vite.config.ts).

```mermaid
flowchart LR
    Browser["Browser: React SPA"]
    Kanvas["Kanvas Node process<br/>REST API, Socket.IO, static SPA"]
    Mongo[("MongoDB")]
    Browser -- "fetch to /api" --> Kanvas
    Browser -- "WebSocket to /socket.io" --> Kanvas
    Kanvas -- "Mongoose" --> Mongo
```

## Scope

In scope:

- Accounts, projects, membership and roles.
- Boards with columns, cards, assignees, comments and notifications.
- Live updates to people viewing a board.

Out of scope, as the README states:

- File attachments, checklists, subtasks and time tracking.
- Email of any kind.
- Ownership transfer. The API does not accept `owner` as a role.
- Pagination of comment threads. The notification list is capped at 50.

## Related

- [Building block view](05-building-block-view.md)
- [Runtime view](06-runtime-view.md)
