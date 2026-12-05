# ADR-0003: Store data in MongoDB with Mongoose and cascade deletes in code

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the Date above is unknown.

## Context
The data is a set of users, projects with embedded members, columns, cards, comments and
notifications. Cards are read as a whole board. Local development must need no database
setup, and the README says the dev database is not a replica set. The code notes that
MongoDB has no foreign keys.

## Decision
We use MongoDB as the only data store, accessed with Mongoose 8. Project members are an
embedded array. Other relations are ObjectId references. Some values are copied on purpose:
the project id on each card and comment, and a comment count on each card. Deletes that
span collections run in `server/src/services/cascade.ts`, children first, with no
transaction.

## Alternatives Considered
### Alternative 1: PostgreSQL with foreign keys and transactions
- **Pros**: Foreign keys and transactions handle cascades and consistency.
- **Cons**: Needs a schema migration tool and a relational model of the board.
- **Why not**: (inferred) The repository does not say. The code and README show no migration
  tool and no SQL.

### Alternative 2: MongoDB with transactions for cascades
- **Pros**: Atomic deletes.
- **Cons**: Transactions need a replica set. The local dev database is a single `mongod`.
- **Why not**: The README says that running dev on a different code path from production is
  worse than the failure mode being guarded against. Cascades therefore run without a transaction
  in both environments.

## Consequences
### Positive
- Board reads are a few queries, each with an index (`server/src/models/Task.ts`).
- The local dev database starts from `npm run dev` with no setup (`server/src/devDb.ts`).

### Negative
- No database enforces references. Every delete path must cascade in code.
- Denormalized counts can drift if a write path forgets to update them.

### Risks
- An interrupted cascade leaves orphan records. Reads are safe, but storage is not reclaimed.
  See [§11](../architecture/11-risks-and-technical-debt.md) (R-05).
