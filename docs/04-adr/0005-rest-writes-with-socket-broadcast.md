---
status: accepted
date: 2026-08-18
decision-makers: project maintainers
---

# Send all writes over REST and use Socket.IO only to broadcast

## Context and Problem Statement

Boards must update live for everyone who has them open. The README says authorization should exist
in exactly one place, not be repeated across two transports. The originating tab applies its own
change at once, so it must not receive that change again as an event. How should writes and live
updates be split between HTTP and the socket?

## Decision Drivers

* Authorization in one place.
* The author's tab must not apply its own change twice.
* One process, one origin, no CORS.

## Considered Options

* Writes over REST; Socket.IO only broadcasts
* Writes over the socket as well as REST
* Separate API and realtime servers on different origins

## Decision Outcome

Chosen option: "Writes over REST; Socket.IO only broadcasts", because authorization then lives in the
REST middleware only, the sender can skip its own broadcast, and the API, the sockets and the client
run in one process on one origin.

### Consequences

* Good, because authorization lives in the REST middleware and service rules only.
* Good, because an author's tab does not apply its change twice.
* Good, because deployment is one process, one port, one origin.
* Bad, because sockets are a broadcast channel only. The client must refetch or patch its cache after a write.
* Bad, because membership is checked at join time only. A removed member keeps receiving events until
  they leave the room. See [arc42 §11](../02-arc42/11-risks-and-technical-debt.md) (R-03).

### Confirmation

`server/src/realtime/io.ts` accepts only `project:join` and `project:leave` from clients, and
`server/src/realtime/emit.ts` excludes the sender with `.except(socketId)`. Routes in
`server/src/modules/` apply the access middleware before each write. CI runs the server tests on every push.

## Pros and Cons of the Options

### Writes over the socket as well as REST

* Good, because there is one transport for everything, and the author may see lower latency (inferred).
* Bad, because authorization must be written for two transports and kept in step.
* Bad, because `README.md` rules this out: clients never mutate over the WebSocket.

### Separate API and realtime servers on different origins

* Good, because each can scale on its own (inferred).
* Bad, because cookies become cross-origin and CORS must be configured (`README.md` says same origin
  avoids this).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `server/src/realtime/io.ts`,
`server/src/realtime/emit.ts`, `shared/src/events.ts`, `client/src/lib/api.ts`, `server/src/app.ts`, `README.md`.
The original reasoning was not recorded; points marked (inferred) are reconstructed.

Known risk: hosts that recycle processes per request cannot hold the socket connection. The README
recommends a long-lived service.
