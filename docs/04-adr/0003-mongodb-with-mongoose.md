---
status: accepted
date: 2026-08-18
decision-makers: project maintainers
---

# Store data in MongoDB with Mongoose and cascade deletes in code

## Context and Problem Statement

The data is a set of users, projects with embedded members, columns, cards, comments and
notifications. Cards are read as a whole board. Local development must need no database setup, and
the README says the dev database is not a replica set. The code notes that MongoDB has no foreign
keys. Which data store and access layer should the app use?

## Decision Drivers

* A board is read as one set of documents with a few queries.
* Local development must start without a database to install.
* Relations between collections must still be kept consistent.

## Considered Options

* MongoDB with Mongoose, and cascade deletes in code
* PostgreSQL with foreign keys and transactions
* MongoDB with transactions for cascades

## Decision Outcome

Chosen option: "MongoDB with Mongoose, and cascade deletes in code", because a board is a natural
set of documents, and the local development database needs no replica set. Deletes run children
first, in one place, without a transaction in either environment.

### Consequences

* Good, because board reads are a few queries, each with an index (`server/src/models/Task.ts`).
* Good, because the local development database starts from `npm run dev` with no setup
  (`server/src/devDb.ts`).
* Bad, because no database enforces references. Every delete path must cascade in code.
* Bad, because denormalized counts can drift if a write path forgets to update them.

### Confirmation

`server/package.json` depends on `mongoose`. All deletes that span collections go through
`server/src/services/cascade.ts`. The server tests in `server/tests/cascade.test.ts` cover the
cascades.

## Pros and Cons of the Options

### PostgreSQL with foreign keys and transactions

* Good, because foreign keys and transactions handle cascades and consistency.
* Bad, because it needs a schema migration tool and a relational model of the board (inferred: the
  repository does not say why it was not chosen; it shows no migration tool and no SQL).

### MongoDB with transactions for cascades

* Good, because deletes are atomic.
* Bad, because transactions need a replica set, and the local dev database is a single `mongod`.
* Bad, because `README.md` says running development on a different code path from production is
  worse than the failure mode being guarded against.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `server/package.json`,
`server/src/models/Task.ts`, `server/src/services/cascade.ts`, `server/src/devDb.ts`, `README.md`.
The original reasoning was not recorded; points marked (inferred) are reconstructed.

Known risk: an interrupted cascade leaves orphan records. Reads are safe, but storage is not reclaimed.
See [arc42 §11](../02-arc42/11-risks-and-technical-debt.md) (R-05).
