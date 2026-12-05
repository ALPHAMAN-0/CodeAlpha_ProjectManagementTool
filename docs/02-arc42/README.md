# Kanvas architecture (arc42)

This folder follows the [arc42](https://arc42.org) template, one file per section.

Kanvas is one Node.js process. It serves a REST API under `/api`, a Socket.IO endpoint under
`/socket.io`, and (in production) the built React single-page app. The data lives in MongoDB.
Every write is a REST call that validates, authorizes and saves the change, and only then
broadcasts it to the other people looking at the same board. Shared Zod schemas and types in the
`shared` workspace keep the client and the server on one contract.

The C4 diagrams that these sections refer to are in the [C4 model](../03-c4-model/README.md).
Decision records are in the [ADR folder](../04-adr/README.md). Requirements are in the
[traceability matrix](../05-rtm/README.md).

## Sections

| § | Section | Summary for Kanvas |
|---|---------|--------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | A Trello-style board tool: projects, columns, cards, comments, notifications and live updates. Five quality goals. |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Node 20 or later (CI uses 22), TypeScript, Express 5, MongoDB only, same-origin cookie auth, no email. |
| 3 | [Context and scope](03-context-and-scope.md) | Team members and project admins use a browser; the system talks to MongoDB only. No third-party API. |
| 4 | [Solution strategy](04-solution-strategy.md) | Shared TypeScript contract, MongoDB with Mongoose, JWT in a cookie, REST writes with socket broadcast, sparse float ordering. |
| 5 | [Building block view](05-building-block-view.md) | Three workspaces (`shared`, `server`, `client`), then the server modules and the client features. |
| 6 | [Runtime view](06-runtime-view.md) | Four flows: move a card, comment on a card, sign in, open a board. |
| 7 | [Deployment view](07-deployment-view.md) | Build and start commands, environment variable names, CI, and how the app runs locally. No deploy files in the repo. |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Authentication, authorization, validation, errors, persistence, realtime, ordering, configuration, testing. |
| 9 | [Architecture decisions](09-architecture-decisions.md) | Index of the seven ADRs. |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree and scenarios with the tests that back them. No measured targets. |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Access and token risks, untested client, demo credentials, and the cleanup in the git history. |
| 12 | [Glossary](12-glossary.md) | Project terms: board, column (list), card (task), echo suppression, renormalize. |

## Quick tour

For a ten-minute overview read §1, §3, §4 and §5. For the request path read §6, then the
[Level 2 container diagram](../03-c4-model/02-container.md).

**Evidence:** `README.md`, `package.json`, `server/src/app.ts`, `server/src/realtime/io.ts`
