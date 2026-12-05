# 3. Context and scope

This section says who uses Kanvas, what it talks to, and where its limits are.

## Business context

| Actor / partner | What it sends to the system | What it gets back |
|-----------------|-----------------------------|-------------------|
| Team member | Sign-up and sign-in, projects, cards, comments, card moves | Boards, notifications, live updates |
| Project admin | Membership changes, role changes, column edits, project settings | Live updates, and notifications for the people affected |

Kanvas has no paying customers, billing or external partners in the code.

## Technical context

Kanvas has two runtime neighbours. It calls no third-party API.

| Interface | Protocol / format | Channel |
|-----------|-------------------|---------|
| Web browser (React single-page app) | HTTP `fetch` to `/api` with JSON, and Socket.IO at `/socket.io` | Same origin, first-party cookie |
| MongoDB | MongoDB wire protocol, through Mongoose | TCP to the URI in `MONGODB_URI` |

In production the browser downloads the single-page app from the same process. In development
Vite serves the app and proxies `/api` and `/socket.io` to the API on port 4000. See
[`client/vite.config.ts`](../../client/vite.config.ts).

Diagram: [C4 Level 1: System context](../03-c4-model/01-system-context.md) and
[C4 Level 2: Containers](../03-c4-model/02-container.md).

## Scope

In scope:

- Accounts, projects, membership and roles.
- Boards with columns, cards, assignees, comments and notifications.
- Live updates to people viewing a board.

Out of scope, as the README states:

- File attachments, checklists, subtasks and time tracking.
- Email of any kind, including verification, password reset and invites.
- Ownership transfer. The API does not accept `owner` as a role.
- Pagination of comment threads. The notification list is capped at 50 (`NOTIFICATION_PAGE_SIZE`).

## Related

- [Building block view](05-building-block-view.md)
- [Runtime view](06-runtime-view.md)
- [RTM](../05-rtm/README.md)

**Evidence:** `README.md` (Known limitations), `client/vite.config.ts`, `server/src/app.ts`, `shared/src/constants.ts`, `server/src/modules/projects/projects.service.ts`
