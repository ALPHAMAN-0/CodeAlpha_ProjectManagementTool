# ADR-0006: Order cards and columns with sparse float positions

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the Date above is unknown.

## Context
People drag cards and columns while others edit the same board. A move should change one
document and must not disturb other items. A stale client must not write a position that
clashes with a concurrent move. The README says a move request sends neighbour ids, never a
position.

## Decision
Each card and column has a float `position`. A new item goes at the end, at the last position
plus 1000. A moved item gets the midpoint of its two neighbours, computed on the server from
their current positions. When the gap between neighbours falls below 0.0001, the server
rewrites the whole column to multiples of 1000 and broadcasts the new positions. The same
midpoint function lives in `shared/src/position.ts`, so the client can predict the server's
result for its optimistic update.

## Alternatives Considered
### Alternative 1: Integer index renumbering
- **Pros**: Simple to reason about.
- **Cons**: One move rewrites every later item in the column.
- **Why not**: (inferred) The repository does not say. The code avoids touching other documents.

### Alternative 2: Fractional index strings
- **Pros**: Never needs renumbering. Ordering is a string comparison.
- **Cons**: A different encoding, and more code to get right.
- **Why not**: (inferred) Not mentioned in the repository.

### Alternative 3: Client sends the new position
- **Pros**: Simpler server.
- **Cons**: A stale board can write a clashing position.
- **Why not**: The README says positions are always computed on the server. Tests cover a stale
  neighbour (`server/tests/board.test.ts`).

## Consequences
### Positive
- One drag writes one document in the normal case.
- Concurrent moves do not overwrite each other's positions.
- The optimistic position matches the server value, so the card does not jump on response.

### Negative
- Repeated moves into the same gap halve it each time. After about 25 such moves the floats run
  out of room, so the column must be renormalized.
- Renormalization writes every item in the column and broadcasts to everyone, including the
  mover.

### Risks
- Two moves can compute the same midpoint if they read the same neighbours at the same moment.
  The code does not use a lock or a unique index for positions. (inferred; not tested under
  concurrency)
