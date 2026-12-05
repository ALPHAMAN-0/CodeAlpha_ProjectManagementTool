---
status: accepted
date: 2026-08-18
decision-makers: project maintainers
---

# Order cards and columns with sparse float positions

## Context and Problem Statement

People drag cards and columns while others edit the same board. A move should change one document
and must not disturb other items. A stale client must not write a position that clashes with a
concurrent move. The README says a move request sends neighbour ids, never a position. How should
the order of cards and columns be stored and changed?

## Decision Drivers

* A move changes one document in the normal case.
* A stale board cannot write a clashing position.
* The optimistic position on the client matches the server value.

## Considered Options

* Float position per item; the server computes the midpoint of the neighbours
* Integer index renumbering
* Fractional index strings
* Client sends the new position

## Decision Outcome

Chosen option: "Float position per item; the server computes the midpoint of the neighbours", because a
move writes one document, the server reads the neighbours' current positions so a stale board cannot
collide, and the same midpoint function in `shared` lets the client predict the result.

### Consequences

* Good, because one drag writes one document in the normal case.
* Good, because concurrent moves do not overwrite each other's positions.
* Good, because the optimistic position matches the server value, so the card does not jump on response.
* Bad, because repeated moves into the same gap halve it each time. After about 25 such moves the
  floats run out of room, so the column must be renormalized.
* Bad, because renormalization writes every item in the column and broadcasts to everyone, including the mover.

### Confirmation

`shared/src/position.ts` holds `calcPosition` and `needsRenormalize`. `server/src/modules/tasks/tasks.routes.ts`
and `server/src/modules/lists/lists.routes.ts` read the neighbours on the server. The server tests in
`server/tests/board.test.ts` cover midpoints, a stale neighbour and renormalization.

## Pros and Cons of the Options

### Integer index renumbering

* Good, because it is simple to reason about.
* Bad, because one move rewrites every later item in the column (inferred: the repository does not say
  why it was not chosen; the code avoids touching other documents).

### Fractional index strings

* Good, because it never needs renumbering, and ordering is a string comparison.
* Bad, because it is a different encoding with more code to get right (inferred: not mentioned in the repository).

### Client sends the new position

* Good, because the server is simpler.
* Bad, because a stale board can write a clashing position. The README says positions are always computed on the server.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `shared/src/position.ts`,
`server/src/utils/position.ts`, `shared/src/constants.ts`, `server/tests/board.test.ts`, `README.md` (Card ordering).
The original reasoning was not recorded; points marked (inferred) are reconstructed.

Known risk: two moves can compute the same midpoint if they read the same neighbours at the same moment. The
code does not use a lock or a unique index for positions (inferred; not tested under concurrency).
