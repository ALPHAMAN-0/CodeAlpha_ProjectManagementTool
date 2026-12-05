# 1. Introduction and goals

## Purpose

Kanvas is a Trello or Asana style project management tool. A team creates a project,
adds teammates by email, and works on a board of user-defined columns. Cards move
between columns by drag and drop. Each card has assignees, a due date, a priority, labels
and a comment thread. The board updates live for everyone who has it open.

The README says it was built as a CodeAlpha internship task.

## Key features

- Email and password sign-up and sign-in, with a session cookie.
- Projects with three roles: `owner`, `admin` and `member`.
- Boards made of columns (called lists in the code) and cards (called tasks in the code).
- Drag and drop for cards and columns, with optimistic updates that roll back on error.
- Card details: title, description, multiple assignees, due date, priority and labels.
- Comments per card, with edit and delete rules.
- In-app notifications with an unread count.
- Live updates over Socket.IO, with a presence list and a connection status indicator.
- Deep links to a card: `/projects/:id?task=:taskId`.

Source: [README.md](../../README.md) (What it does).

## Quality goals

| Priority | Goal | Why it matters in the code |
| --- | --- | --- |
| 1 | Authorization in one place | Every write goes through REST, so access rules exist once. See [§8](08-crosscutting-concepts.md). |
| 2 | Board consistency under concurrent edits | Card and column positions are computed on the server from current neighbours. See [§10](10-quality-requirements.md). |
| 3 | Responsive feel | Moves apply optimistically, and the originating tab does not get its own broadcast back. |
| 4 | Simple deployment | One process serves the API, the sockets and the client. |
| 5 | Verified server behaviour | 41 integration tests run against a throwaway in-memory MongoDB. |

These goals come from the README and from the code structure (inferred where noted in
[§10](10-quality-requirements.md)).

## Stakeholders

| Role | Interest |
| --- | --- |
| Repository maintainers | Keep the code and the docs in step. (Inferred from the repository owner.) |
| Team members (end users) | Create projects, move cards, comment, get notified. |
| Reviewers | Open the deployed link and sign in with the demo account described in the README. |

## Related

- [Context and scope](03-context-and-scope.md)
- [Glossary](12-glossary.md)
