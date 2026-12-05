# ADR-0005: Send all writes over REST and use Socket.IO only to broadcast

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the Date above is unknown.

## Context
Boards must update live for everyone who has them open. The README says authorization
should exist in exactly one place, not be repeated across two transports. The originating tab
applies its own change at once, so it must not receive that change again as an event.

## Decision
Every write is a REST call. The server validates the body, checks the caller's role, saves
the change and only then broadcasts it to the project room. Clients never emit writes on the
socket. The socket server accepts only `project:join` and `project:leave`. The originating tab
sends its socket id in `x-socket-id`, and the broadcast excludes that socket. The API, the
sockets and the built client run in one Node process on one origin.

## Alternatives Considered
### Alternative 1: Accept writes over the socket as well
- **Pros**: One transport for everything. Lower latency for the author (inferred).
- **Cons**: Authorization must be written for two transports and kept in step.
- **Why not**: The README rules this out: "Clients never mutate over the WebSocket."

### Alternative 2: Separate API and realtime servers on different origins
- **Pros**: Each can scale on its own (inferred).
- **Cons**: Cookies become cross-origin, and CORS must be configured.
- **Why not**: The README says same-origin means no CORS configuration and a first-party cookie.

## Consequences
### Positive
- Authorization lives in the REST middleware only.
- An author's tab does not apply its change twice.
- Deployment is one process, one port, one origin.

### Negative
- Sockets are a broadcast channel only. The client must refetch or patch its cache after a
  write.
- Membership is checked at join time only. A removed member keeps receiving events until they
  leave the room. See [§11](../architecture/11-risks-and-technical-debt.md) (R-03).

### Risks
- Hosts that recycle processes per request cannot hold the socket connection. The README
  recommends a long-lived service.
