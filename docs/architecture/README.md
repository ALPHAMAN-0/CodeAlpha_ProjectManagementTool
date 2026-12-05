# Kanvas architecture (arc42)

This folder follows the [arc42](https://arc42.org) template, one file per section.

Kanvas is one Node process. It serves a REST API under `/api`, a Socket.IO endpoint
under `/socket.io`, and (in production) the built React single-page app. The data
lives in MongoDB. Every write is a REST call that validates, authorizes and saves
the change, and only then broadcasts it to the other people looking at the same
board. Shared Zod schemas and types in the `shared` workspace keep the client and the
server on one contract.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Decision records live in the [ADR folder](../adr/README.md). Requirements live in the
[traceability matrix](../requirements/traceability-matrix.md).
