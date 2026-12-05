# 1. Introduction and goals

Kanvas lets a team create a project, add teammates who already have an account, and work on a
board of user-defined columns. Cards move between columns by drag and drop, and the board updates
live for everyone who has it open. The purpose of this page is to say what the system does and
which qualities matter most.

## Requirements overview

- Accounts with email and password, and a session cookie.
- Projects with three roles: owner, admin and member.
- Boards with columns (called lists in the code) and cards (called tasks in the code).
- Drag and drop for cards and columns, with optimistic updates that roll back on error.
- Card details: title, description, assignees, due date, priority and labels.
- A comment thread per card, with edit and delete rules.
- In-app notifications with an unread count.
- Live updates over Socket.IO, with a presence list and a connection status indicator.
- Deep links to a card: `/projects/:id?task=:taskId`.

The full list, with IDs and status, is in the [RTM](../05-rtm/README.md). The README says the
project was built as a CodeAlpha internship task.

## Quality goals

| Priority | Quality goal | Motivation | Requirement |
|----------|--------------|------------|-------------|
| 1 | Security (authorization in one place) | Every write goes through REST middleware and the service rules, so access rules exist once. Non-members get 404. | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Reliability (consistent board under concurrent edits) | Positions are computed on the server from current neighbours, and deletes remove children first. (Motivation partly inferred from the code.) | NFR-09 ([RTM](../05-rtm/README.md#non-functional-requirements)), FR-15 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 3 | Usability (responsive feel) | Moves apply at once, and the tab that made a change does not get its own broadcast back. | NFR-15 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Operability (simple deployment) | One process serves the API, the sockets and the client; a health route exists for uptime checks. | NFR-12, NFR-14 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 5 | Maintainability (verified server behaviour) | Integration tests run against a throwaway in-memory MongoDB, and CI runs them on every push. | NFR-10, NFR-11 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

The goals come from the README and the code structure. Where the repository does not state the
motivation, it is marked `(inferred)` in the table above.

## Stakeholders

| Role | Expectation |
|------|-------------|
| Team member (end user) | Create projects, move cards, comment, and get notified when something concerns them. |
| Project admin | Add and remove members, change roles, edit columns and project details. |
| Maintainer | Keep the code, the tests and these docs in step. |
| Reviewer | Open the deployed link and sign in with the demo account described in the README. Expects the first request to be slow on a free host. |

## Related

- [Context and scope](03-context-and-scope.md)
- [Glossary](12-glossary.md)

**Evidence:** `README.md` (What it does, Security notes, Deploying), `server/src/modules/`, `client/src/features/board/cache.ts`
