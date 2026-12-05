---
status: accepted
date: 2026-08-18
decision-makers: project maintainers
---

# Build the client as a React single-page app with a TanStack Query cache

## Context and Problem Statement

The board must update live for many people, and the user's own moves must appear at once. The same
change must produce the same screen whether it came from this tab or from another user. How should
the client be structured to show server data, apply optimistic changes and patch live events?

## Decision Drivers

* Local changes and remote changes must end in the same state.
* A failed move must roll back.
* The server stays the source of truth for the board.

## Considered Options

* A React single-page app with a TanStack Query cache, patched by shared helpers
* Server-rendered pages with full reloads after each change
* A global client store (for example Redux or Zustand) holding the board

## Decision Outcome

Chosen option: "A React single-page app with a TanStack Query cache, patched by shared helpers", because
the same helper functions in `client/src/features/board/cache.ts` patch the cache for local mutations and
for live events, so both paths end in identical state, and TanStack Query already gives snapshots for
rollback.

### Consequences

* Good, because local and remote changes use the same cache helpers (`client/src/features/board/cache.ts`).
* Good, because the mutation helper snapshots the board and restores it on error (`client/src/features/board/hooks.ts`).
* Good, because after a dropped connection the client refetches the board rather than trusting a patched cache.
* Bad, because the client has no automated tests, so the cache logic is verified only by reading it (see [arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-12).

### Confirmation

`client/src/features/realtime/useBoardRealtime.ts` calls the same cache helpers as `client/src/features/board/hooks.ts`.
`client/src/lib/queryClient.ts` sets the retry policy. The server tests do not cover the client; the
decision is confirmed by code review.

## Pros and Cons of the Options

### Server-rendered pages with full reloads

* Good, because there is little client state to manage (inferred).
* Bad, because live updates and drag and drop need client-side state (inferred from the feature list in the README).

### A global client store

* Good, because the state is explicit in one place (inferred).
* Bad, because server data would be copied into the store and kept in step by hand (inferred; the repository
  does not say why it was not chosen).

## More Information

Backfilled on 2026-12-06 from the code, with the earliest git evidence from 2026-08-18. Evidence:
`client/src/lib/queryClient.ts`, `client/src/features/board/cache.ts`, `client/src/features/board/hooks.ts`,
`client/src/features/realtime/useBoardRealtime.ts`, `client/package.json`. This decision was not recorded as an ADR
when the code was first written, so the record is a backfill and not a new choice. Points marked (inferred) are reconstructed.
