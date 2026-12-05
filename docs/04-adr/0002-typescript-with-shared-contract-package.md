---
status: accepted
date: 2026-08-18
decision-makers: project maintainers
---

# Use TypeScript across client, server and a shared contract package

## Context and Problem Statement

The app has a React client and an Express server. Both must agree on request bodies, response
shapes, socket event names and the position arithmetic. An error in any of these would show up only
at runtime. The README says the Zod schemas are "one set of validators used by Express AND the
React forms".

## Decision Drivers

* Request and response shapes must match on both sides.
* Socket event names must match on both sides.
* The position arithmetic must give the same result in the browser and on the server.

## Considered Options

* TypeScript on client, server and a shared `shared` package
* JavaScript with no shared types
* Separate schemas for the client and the server, generated from an API spec

## Decision Outcome

Chosen option: "TypeScript on client, server and a shared `shared` package", because the compiler
checks the contract on both sides, and the shared package holds the one copy of the schemas, types,
events and position functions.

### Consequences

* Good, because a change to a schema in `shared/src/schemas.ts` is checked by both the server and the client.
* Good, because the move-position maths runs the same way in the browser and on the server, so an
  optimistic move lands where the server puts it.
* Bad, because `shared` must be built to `dist` before the server or the client can use it.
  `npm run dev` and `npm run build` do this first.
* Bad, because the server uses NodeNext module resolution, so relative imports need `.js` extensions.

### Confirmation

`shared/package.json` is a dependency of both `server/package.json` and `client/package.json`. The
root `typecheck` script checks all three packages. CI runs it on every push (`.github/workflows/ci.yml`).

## Pros and Cons of the Options

### JavaScript with no shared types

* Good, because there is less build setup.
* Bad, because contract drift between client and server would show only at runtime.

### Separate schemas generated from an API spec

* Good, because each side is independent, and an API spec can be published.
* Bad, because it needs a spec file, a code generator and a build step for each side (inferred: no
  spec file or generator exists in the repository).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `shared/package.json`,
`shared/src/schemas.ts`, `shared/src/events.ts`, `shared/src/position.ts`, `server/package.json`, `client/package.json`, `package.json`.
The original reasoning was not recorded; points marked (inferred) are reconstructed.

Known risk: some server code casts Mongoose documents to shapes that the compiler cannot check. See
[arc42 §11](../02-arc42/11-risks-and-technical-debt.md) (technical debt).
