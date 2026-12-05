# 12. Glossary

Terms in alphabetical order. The code names are given where the code uses a different word.

| Term | Meaning in this repository | Where it appears in the code |
|------|----------------------------|------------------------------|
| ADR | Architecture Decision Record. One file per significant decision. | [ADR folder](../04-adr/README.md) |
| arc42 | The architecture documentation template used in this folder. | [arc42 index](README.md) |
| Assignee | A project member who is responsible for a card. | `Task.assignees` |
| Board | The view of one project: its columns and cards. | `BoardDTO`, `client/src/features/board/` |
| Card | A work item in a column. Called a *task* in the code and the API. | `server/src/models/Task.ts`, `server/src/modules/tasks/` |
| Cascade delete | Deleting child records in code, because MongoDB has no foreign keys. | `server/src/services/cascade.ts` |
| Column | A stage on the board. Called a *list* in the code and the API. | `server/src/models/List.ts`, `server/src/modules/lists/` |
| C4 model | The four-level diagram set (context, container, component, code) plus deployment. | [C4 index](../03-c4-model/README.md) |
| Cookie (`httpOnly`) | A cookie that JavaScript cannot read. Holds the session token. | `COOKIE_NAME` (default `pm_token`) |
| DTO | A data transfer object: the JSON shape sent to the client. | `shared/src/types.ts` |
| Echo suppression | Skipping the tab that made a change when broadcasting it. | `x-socket-id` header, `emitToProject` in `server/src/realtime/emit.ts` |
| JWT | JSON Web Token. Holds the user id in this app. | `server/src/utils/token.ts` |
| Label | A tag from a fixed palette of six keys: bug, feature, design, docs, urgent, blocked. | `LABEL_PALETTE` in `shared/src/constants.ts` |
| Member | A user who belongs to a project, with a role. | `Project.members` |
| Midpoint | The average of the two neighbour positions, used to place a moved item. | `calcPosition` in `shared/src/position.ts` |
| Notification | An in-app message to one user about an assignment, a comment, an added member or a role change. | `server/src/services/notify.ts` |
| Optimistic update | Showing the expected result before the server answers, and rolling back on error. | `useBoardMutation` in `client/src/features/board/hooks.ts` |
| Owner | The user who created the project. Cannot be removed or demoted. | `Project.owner` |
| Position | A float that sets the order of columns or cards. | `shared/src/position.ts` |
| Presence | The list of people who currently have a board open. | `presence:update` |
| Priority | `low`, `medium` or `high`. | `PRIORITIES` in `shared/src/constants.ts` |
| Project | A group of people and one board. | `server/src/models/Project.ts` |
| RTM | Requirements traceability matrix. | [RTM](../05-rtm/README.md) |
| Renormalize | Rewriting the positions of a column to clean multiples of 1000 when the gap is too small. | `renormalizeTasks`, `renormalizeLists` in `server/src/utils/position.ts` |
| Role | `member`, `admin` or `owner`. Ranks 1, 2 and 3. | `ROLES`, `ROLE_RANK` in `shared/src/constants.ts` |
| Room | A Socket.IO group. One per user (`user:<id>`) and one per project (`project:<id>`). | `roomForUser`, `roomForProject` in `shared/src/events.ts` |
| Socket.IO | The library for live events over WebSocket with fallbacks. | `server/src/realtime/io.ts` |
| Zod | The schema library used for validation on both sides. | `shared/src/schemas.ts` |

**Evidence:** `shared/src/constants.ts`, `shared/src/events.ts`, `shared/src/position.ts`, `server/src/utils/position.ts`, `server/src/services/cascade.ts`, `server/src/models/Project.ts`
