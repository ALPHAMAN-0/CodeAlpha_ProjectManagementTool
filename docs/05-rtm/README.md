# Requirements Traceability Matrix

Each row links one requirement to its design, its code and its automated tests. The requirements come
from the README (written requirements) and from behaviour that the code clearly implements (marked
`Inferred from code`). Traced against commit `66434e8` on 2026-12-06. The IDs are never renumbered or reused.

**Status legend:** `Implemented` (code exists and does what the requirement says) ·
`Partial` (some of it exists) · `Not implemented` (stated but missing in code) ·
`Unverified` (code exists, but reading it cannot tell whether it works) · `Removed`
(dropped, kept for history).

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | A visitor can create an account with a name, an email and a password. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-jwt-session-in-httponly-cookie.md) | `server/src/modules/auth/auth.routes.ts`, `server/src/modules/auth/auth.service.ts`, `shared/src/schemas.ts` | `server/tests/auth.test.ts` | Implemented |
| FR-02 | A user signs in and out. The session lives in an httpOnly cookie, and the current-user route returns the user. | `README.md` | [§6](../02-arc42/06-runtime-view.md#scenario-3-sign-in-and-open-the-app), [ADR-0004](../04-adr/0004-jwt-session-in-httponly-cookie.md) | `server/src/utils/token.ts`, `server/src/middleware/auth.ts`, `server/src/modules/auth/auth.routes.ts`, `client/src/features/auth/guards.tsx` | `server/tests/auth.test.ts` | Implemented |
| FR-03 | A user creates a project. The creator becomes its owner and the board starts with three columns. | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `server/src/modules/projects/projects.service.ts`, `server/src/modules/projects/projects.routes.ts`, `client/src/features/projects/CreateProjectDialog.tsx` | `server/tests/projects.test.ts` | Implemented |
| FR-04 | An owner or admin adds an existing account to a project by email, as admin or member. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#authorization) | `server/src/modules/projects/projects.routes.ts`, `server/src/modules/projects/projects.service.ts`, `client/src/features/board/MembersPanel.tsx` | `server/tests/projects.test.ts` | Implemented |
| FR-05 | Roles are owner, admin and member. An actor can change only the role of someone of lower rank. The owner's role cannot change. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#authorization) | `server/src/modules/projects/projects.service.ts`, `shared/src/constants.ts` | `server/tests/projects.test.ts` | Implemented |
| FR-06 | An owner or admin removes a member of lower rank. Any member can leave. The owner cannot leave or be removed. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#authorization) | `server/src/modules/projects/projects.routes.ts`, `server/src/modules/projects/projects.service.ts` | `server/tests/projects.test.ts`, `server/tests/cascade.test.ts` | Implemented |
| FR-07 | A non-member gets 404 for a project, a list, a card or a comment they cannot see. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#authorization), [§10](../02-arc42/10-quality-requirements.md) | `server/src/middleware/projectAccess.ts` | `server/tests/projects.test.ts`, `server/tests/comments.test.ts` | Implemented |
| FR-08 | An admin edits the project name and description. The owner deletes the project, and its columns, cards, comments and notifications go with it. | `README.md` | [§7](../02-arc42/07-deployment-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#persistence) | `server/src/modules/projects/projects.routes.ts`, `server/src/services/cascade.ts` | `server/tests/projects.test.ts`, `server/tests/cascade.test.ts` | Implemented |
| FR-09 | The dashboard lists the user's projects with counts of columns, cards and cards assigned to them. | `Inferred from code` | [§5](../02-arc42/05-building-block-view.md) | `server/src/modules/projects/projects.service.ts`, `client/src/pages/DashboardPage.tsx` | None (no automated test) | Implemented |
| FR-10 | A member creates, renames and reorders columns on the board. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [ADR-0006](../04-adr/0006-sparse-float-ordering.md) | `server/src/modules/lists/lists.routes.ts`, `client/src/features/board/hooks.ts` | None (no automated test) | Implemented |
| FR-11 | An admin deletes a column, and its cards and their comments go with it. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#persistence) | `server/src/modules/lists/lists.routes.ts`, `server/src/services/cascade.ts` | `server/tests/board.test.ts`, `server/tests/cascade.test.ts` | Implemented |
| FR-12 | A member adds a card to a column with a title, description, assignees, priority, labels and due date. | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `server/src/modules/tasks/tasks.routes.ts`, `shared/src/schemas.ts`, `client/src/features/board/AddCardForm.tsx` | `server/tests/board.test.ts` | Implemented |
| FR-13 | A member edits the fields of a card. | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `server/src/modules/tasks/tasks.routes.ts`, `client/src/features/task/TaskDialog.tsx` | None (no automated test) | Implemented |
| FR-14 | A member drags a card within a column or into another column. The server sets its position from the neighbouring cards. | `README.md` | [§6](../02-arc42/06-runtime-view.md#scenario-1-move-a-card-to-another-column), [ADR-0006](../04-adr/0006-sparse-float-ordering.md) | `server/src/modules/tasks/tasks.routes.ts`, `server/src/utils/position.ts`, `shared/src/position.ts` | `server/tests/board.test.ts` | Implemented |
| FR-15 | When the gap between cards is too small, the column is rewritten to clean positions and its order is kept. | `README.md` | [ADR-0006](../04-adr/0006-sparse-float-ordering.md), [§8](../02-arc42/08-crosscutting-concepts.md#ordering) | `server/src/utils/position.ts`, `server/src/modules/tasks/tasks.routes.ts` | `server/tests/board.test.ts` | Implemented |
| FR-16 | Assignees must be members of the card's project. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#authorization) | `server/src/modules/tasks/tasks.service.ts` | `server/tests/board.test.ts` | Implemented |
| FR-17 | Only the card's creator or an admin can delete it. | `Inferred from code` | [§8](../02-arc42/08-crosscutting-concepts.md#authorization) | `server/src/modules/tasks/tasks.routes.ts` | `server/tests/board.test.ts` | Implemented |
| FR-18 | A card opens directly from a link with the `task` query parameter. | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `client/src/pages/BoardPage.tsx`, `client/src/features/task/TaskDialog.tsx` | None (no automated test) | Implemented |
| FR-19 | Each card has a comment thread. Authors edit their own comments. The author or an admin deletes a comment. | `README.md` | [§5](../02-arc42/05-building-block-view.md), [§6](../02-arc42/06-runtime-view.md#scenario-2-comment-on-a-card) | `server/src/modules/comments/comments.routes.ts`, `client/src/features/task/CommentThread.tsx` | `server/tests/comments.test.ts` | Implemented |
| FR-20 | A user is notified when assigned to a card, when a comment lands on a card they created or are assigned to, when added to a project, and when their role changes. A user is never notified of their own action. | `README.md` | [§6](../02-arc42/06-runtime-view.md#scenario-2-comment-on-a-card) | `server/src/services/notify.ts`, `client/src/features/notifications/NotificationBell.tsx` | `server/tests/notifications.test.ts` | Implemented |
| FR-21 | A user lists notifications, marks one as read, or marks all as read. Only the recipient can change read state. | `README.md` | [§5](../02-arc42/05-building-block-view.md) | `server/src/modules/notifications/notifications.routes.ts`, `client/src/features/notifications/hooks.ts` | `server/tests/notifications.test.ts` | Implemented |
| FR-22 | Every change to a board reaches everyone who has it open. The header shows who is on the board. | `README.md` | [§6](../02-arc42/06-runtime-view.md#scenario-4-open-a-board-and-join-its-live-room), [ADR-0005](../04-adr/0005-rest-writes-with-socket-broadcast.md) | `server/src/realtime/io.ts`, `server/src/realtime/emit.ts`, `client/src/features/realtime/useBoardRealtime.ts`, `client/src/pages/BoardPage.tsx` | None (no automated test) | Implemented |
| FR-23 | A move or edit appears at once and is rolled back if the server rejects it. | `README.md` | [§6](../02-arc42/06-runtime-view.md#scenario-1-move-a-card-to-another-column), [ADR-0007](../04-adr/0007-react-single-page-app-with-query-cache.md) | `client/src/features/board/hooks.ts`, `client/src/features/board/cache.ts` | None (no automated test) | Implemented |
| FR-24 | A user searches other accounts by name or email for the member and assignee pickers. | `Inferred from code` | [§5](../02-arc42/05-building-block-view.md), [§11](../02-arc42/11-risks-and-technical-debt.md) (R-02) | `server/src/modules/users/users.routes.ts` | None (no automated test) | Implemented |
| FR-25 | The board shows whether live updates are working. After a dropped connection, the board is reloaded. | `README.md` | [§6](../02-arc42/06-runtime-view.md#scenario-4-open-a-board-and-join-its-live-room) | `client/src/components/ConnectionBadge.tsx`, `client/src/features/realtime/useConnection.ts`, `client/src/features/realtime/useBoardRealtime.ts` | None (no automated test) | Implemented |
| FR-26 | A card's due date is marked overdue in red, and due today or tomorrow in amber. | `Inferred from code` | [§5](../02-arc42/05-building-block-view.md) | `client/src/features/board/DueDate.tsx` | None (no automated test) | Implemented |
| FR-27 | The bell shows the unread count, updates live when a notification arrives, and opens the related card or project. | `README.md` | [§6](../02-arc42/06-runtime-view.md#scenario-2-comment-on-a-card), [§5](../02-arc42/05-building-block-view.md) | `client/src/features/notifications/NotificationBell.tsx`, `client/src/features/notifications/hooks.ts`, `server/src/services/notify.ts` | None (no automated test) | Implemented |
| FR-28 | A developer can load a sample board and the demo account with one command. The command refuses a production database unless forced. | `README.md` | [§7](../02-arc42/07-deployment-view.md) | `server/src/seed.ts` | None (no automated test) | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Passwords are stored only as bcrypt hashes with cost 12. The hash is never returned in any response. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#authentication) | `server/src/modules/auth/auth.service.ts`, `server/src/models/User.ts`, `server/src/utils/serialize.ts` | `server/tests/auth.test.ts` | Implemented |
| NFR-02 | A failed login gives the same answer for a wrong password and an unknown email. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#authentication), [§10](../02-arc42/10-quality-requirements.md) | `server/src/modules/auth/auth.service.ts` | `server/tests/auth.test.ts` | Implemented |
| NFR-03 | Sign-in and sign-up are rate limited to 20 requests per 15 minutes per client. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#rate-limiting) | `server/src/modules/auth/auth.routes.ts` | None (no automated test) | Implemented |
| NFR-04 | Every request body and query is validated with the shared Zod schemas. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#validation), [ADR-0002](../04-adr/0002-typescript-with-shared-contract-package.md) | `server/src/middleware/validate.ts`, `shared/src/schemas.ts` | `server/tests/auth.test.ts`, `server/tests/comments.test.ts` | Implemented |
| NFR-05 | Every write checks the caller's role on the server. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#authorization) | `server/src/middleware/projectAccess.ts`, `server/src/modules/projects/projects.service.ts` | `server/tests/projects.test.ts`, `server/tests/board.test.ts`, `server/tests/comments.test.ts` | Implemented |
| NFR-06 | Responses carry Helmet security headers. Production adds a strict content security policy. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#security-headers-and-transport) | `server/src/app.ts` | None (no automated test) | Implemented |
| NFR-07 | The server validates its configuration at boot. Production refuses to start without `MONGODB_URI` or a 32-character `JWT_SECRET`. | `README.md` | [§7](../02-arc42/07-deployment-view.md), [§8](../02-arc42/08-crosscutting-concepts.md#configuration) | `server/src/config/env.ts` | None (no automated test) | Implemented |
| NFR-08 | A socket connects only with a valid session cookie. Joining a project room checks membership again. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#realtime), [ADR-0005](../04-adr/0005-rest-writes-with-socket-broadcast.md) | `server/src/realtime/io.ts` | None (no automated test) | Implemented |
| NFR-09 | Deleting a parent record also deletes its children, and children are removed first. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#persistence), [ADR-0003](../04-adr/0003-mongodb-with-mongoose.md) | `server/src/services/cascade.ts` | `server/tests/cascade.test.ts` | Implemented |
| NFR-10 | The server test suite runs against a throwaway in-memory MongoDB and needs no running database. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#testing), [§10](../02-arc42/10-quality-requirements.md) | `server/tests/setup.ts`, `server/vitest.config.ts` | `server/tests/auth.test.ts`, `server/tests/board.test.ts`, `server/tests/cascade.test.ts`, `server/tests/comments.test.ts`, `server/tests/notifications.test.ts`, `server/tests/projects.test.ts` | Implemented |
| NFR-11 | CI runs typecheck, tests and the production build on every push to `main` and every pull request. | `README.md` | [§7](../02-arc42/07-deployment-view.md#continuous-integration) | `.github/workflows/ci.yml` | None (no automated test) | Implemented |
| NFR-12 | One Node process serves the API, the sockets and the built client on one origin, so no CORS setup is needed. | `README.md` | [§7](../02-arc42/07-deployment-view.md), [ADR-0005](../04-adr/0005-rest-writes-with-socket-broadcast.md) | `server/src/app.ts`, `server/src/index.ts`, `client/vite.config.ts` | None (no automated test) | Implemented |
| NFR-13 | The session lasts 7 days by default, and the cookie lifetime follows the token lifetime. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#authentication), [ADR-0004](../04-adr/0004-jwt-session-in-httponly-cookie.md) | `server/src/utils/token.ts`, `server/src/utils/duration.ts`, `server/src/config/env.ts` | None (no automated test) | Implemented |
| NFR-14 | The API has a health route at `/api/health` that reports the process is up, for uptime checks. | `README.md` | [§7](../02-arc42/07-deployment-view.md#hosting-notes) | `server/src/app.ts` | None (no automated test) | Implemented |
| NFR-15 | The tab that makes a change applies it at once and does not receive its own broadcast back. | `README.md` | [§8](../02-arc42/08-crosscutting-concepts.md#realtime), [ADR-0005](../04-adr/0005-rest-writes-with-socket-broadcast.md) | `client/src/lib/api.ts`, `server/src/realtime/emit.ts` | None (no automated test) | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 43 (28 FR, 15 NFR) |
| With an automated test | 23 (17 FR, 6 NFR) |
| Implemented / Partial / Not implemented / Unverified / Removed | 43 / 0 / 0 / 0 / 0 |

All automated tests are server-side integration tests in `server/tests/`. The suite has 41 test cases.
No test file exists under `client/`. Tests are listed here, but this table does not claim they pass.

## Gaps

### Requirements without automated tests

- FR-09 dashboard counts; FR-10 create, rename and reorder columns; FR-13 edit card fields
- FR-18 deep link to a card; FR-22 live updates and presence; FR-23 optimistic update and rollback
- FR-24 user search; FR-25 connection badge and resync; FR-26 due-date colours
- FR-27 notification bell; FR-28 seed command
- NFR-03 sign-in rate limit; NFR-06 security headers; NFR-07 boot-time configuration check
- NFR-08 socket authentication and membership check; NFR-11 CI pipeline; NFR-12 single-origin serving
- NFR-13 session lifetime; NFR-14 health route; NFR-15 echo suppression

The client has no test files at all, and no test covers the realtime path. See
[§11](../02-arc42/11-risks-and-technical-debt.md) (R-12).

### Documented features missing from the code

None found in a static read. The README's "Known limitations" lists features that are absent on
purpose, such as email, attachments and checklists. They are not requirements.

### Requirements with known weaknesses

- FR-24 returns email addresses to any signed-in user, and the route does not check membership. See
  [§11](../02-arc42/11-risks-and-technical-debt.md) (R-02).
- FR-02 and NFR-13: a token cannot be revoked before it expires. See R-04.
- FR-22 and NFR-08: a removed member keeps receiving events until they reconnect. See R-03.
