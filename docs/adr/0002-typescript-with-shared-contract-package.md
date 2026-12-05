# ADR-0002: Use TypeScript across client, server and a shared contract package

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the Date above is unknown.

## Context
The app has a React client and an Express server. Both must agree on request bodies,
response shapes, socket event names and the position arithmetic. Errors in any of these
would show up only at runtime. The README says the Zod schemas are "one set of validators
used by Express AND the React forms".

## Decision
We write the client, the server and the shared code in TypeScript. The `shared` workspace
(`@pm/shared`) holds the Zod schemas, DTO types, socket event types, room names and the
position functions. Both sides import it.

## Alternatives Considered
### Alternative 1: JavaScript with no shared types
- **Pros**: Less build setup.
- **Cons**: Contract drift between client and server would show only at runtime.
- **Why not**: (inferred) The shared package exists to stop that drift, so the code shows the
  team chose types over less setup.

### Alternative 2: Separate schemas for the client and the server, generated from an API spec
- **Pros**: Each side is independent. An API spec can be published.
- **Cons**: Needs a spec file, a code generator and a build step for each side.
- **Why not**: (inferred) No spec file or generator exists in the repository.

## Consequences
### Positive
- A change to a schema in `shared/src/schemas.ts` is checked by both the server and the client.
- The move-position maths runs the same way in the browser and on the server, so an optimistic
  move lands where the server puts it.

### Negative
- `shared` must be built to `dist` before the server or the client can use it. `npm run dev`
  and `npm run build` do this first.
- The server uses `NodeNext` module resolution, so relative imports need `.js` extensions.

### Risks
- Some server code casts Mongoose documents to shapes, which the compiler cannot check. See
  [§11](../architecture/11-risks-and-technical-debt.md).
