# 12. Glossary

| Term | Meaning in this repository | Where it appears in the code |
| --- | --- | --- |
| Board | The view of one project: its columns and cards. | `BoardDTO`, `client/src/features/board/` |
| Project | A group of people and one board. Called `Project` in the code. | `server/src/models/Project.ts` |
| Column | A stage on the board. Called a *list* in the code and the API. | `server/src/models/List.ts`, lists routes |
| Card | A work item on a column. Called a *task* in the code and the API. | `server/src/models/Task.ts`, tasks routes |
| Assignee | A project member who is responsible for a card. | `Task.assignees` |
| Member | A user who belongs to a project, with a role. | `Project.members` |
| Role | `member`, `admin` or `owner`. Ranks 1, 2 and 3. | `ROLES`, `ROLE_RANK` in `shared/src/constants.ts` |
| Owner | The user who created the project. Cannot be removed or demoted. | `Project.owner` |
| Label | A tag from a fixed palette of six keys: bug, feature, design, docs, urgent, blocked. | `LABEL_PALETTE` in `shared/src/constants.ts` |
| Priority | `low`, `medium` or `high`. | `PRIORITIES` in `shared/src/constants.ts` |
| Position | A float that sets the order of columns or cards. | `shared/src/position.ts` |
| Midpoint | The average of the two neighbour positions, used to place a moved item. | `calcPosition` |
| Renormalize | Rewrite the positions of a column to clean multiples of 1000 when the gap is too small. | `renormalizeTasks`, `renormalizeLists` in `server/src/utils/position.ts` |
| Echo suppression | Skipping the tab that made a change when broadcasting the change. | `x-socket-id` header, `emitToProject` in `server/src/realtime/emit.ts` |
| Room | A Socket.IO group. One per user (`user:<id>`) and one per project (`project:<id>`). | `roomForUser`, `roomForProject` in `shared/src/events.ts` |
| Presence | The list of people who currently have a board open. | `presence:update` |
| Notification | An in-app message to one user about an assignment, a comment, an added member or a role change. | `server/src/services/notify.ts` |
| Optimistic update | Showing the expected result before the server answers, and rolling back on error. | `useBoardMutation` in `client/src/features/board/hooks.ts` |
| Cascade delete | Deleting child records in code, because MongoDB has no foreign keys. | `server/src/services/cascade.ts` |
| DTO | A data transfer object: the JSON shape sent to the client. | `shared/src/types.ts` |
| Zod | The schema library used for validation on both sides. | `shared/src/schemas.ts` |
| Socket.IO | The library for live events over WebSocket with fallbacks. | `server/src/realtime/io.ts` |
| JWT | JSON Web Token. Holds the user id in this app. | `server/src/utils/token.ts` |
| httpOnly cookie | A cookie that JavaScript cannot read. Holds the session token. | `COOKIE_NAME` (default `pm_token`) |
| ADR | Architecture Decision Record. | [adr folder](../adr/README.md) |
| arc42 | The architecture documentation template used in this folder. | [architecture index](README.md) |
| RTM | Requirements traceability matrix. | [traceability matrix](../requirements/traceability-matrix.md) |
