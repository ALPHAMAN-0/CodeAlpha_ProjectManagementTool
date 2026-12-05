---
status: accepted
date: 2026-08-18
decision-makers: project maintainers
---

# Keep the session in a JWT inside an httpOnly cookie

## Context and Problem Statement

The browser app calls the REST API and opens a Socket.IO connection. Both need the caller's identity.
The README says the app is same-origin and that no token should be readable from JavaScript. The
socket must authenticate at the handshake, and the same credential should serve both transports.
How should the session be carried?

## Decision Drivers

* No token readable from page scripts.
* One credential for REST and for the socket handshake.
* Same origin, so the cookie is first-party.

## Considered Options

* JWT in an `httpOnly` cookie
* Server-side sessions in the database
* Bearer token kept in browser storage

## Decision Outcome

Chosen option: "JWT in an `httpOnly` cookie", because page scripts cannot read it, the same cookie
authenticates both REST calls and the socket handshake, and the app is same-origin so the cookie is
first-party.

### Consequences

* Good, because no token is visible to page scripts.
* Good, because the same cookie works for REST and for sockets, with no second credential.
* Good, because logout is a single cookie clear.
* Bad, because a token cannot be revoked before it expires. Logout clears only the cookie.
* Bad, because the cookie is first-party only, so the API cannot be called from another origin with a cookie.

### Confirmation

`server/src/utils/token.ts` sets the cookie with `httpOnly`, `sameSite: 'lax'`, and `secure` in
production. `server/src/middleware/auth.ts` and `server/src/realtime/io.ts` read it. Server tests in
`server/tests/auth.test.ts` cover the cookie round trip and logout.

## Pros and Cons of the Options

### Server-side sessions in the database

* Good, because sessions can be revoked at once.
* Bad, because each request and each socket handshake needs a database lookup (inferred: the README
  does not say why it was not chosen; the code does not store sessions).

### Bearer token kept in browser storage

* Good, because it is easy to attach to requests and to the socket handshake.
* Bad, because page scripts can read it, so any script injection exposes it (inferred for the reason;
  the README states no token is readable from JavaScript as a design goal).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `server/src/utils/token.ts`,
`server/src/middleware/auth.ts`, `server/src/realtime/io.ts`, `client/src/lib/socket.ts`, `server/src/config/env.ts`, `README.md`.
The original reasoning was not recorded; points marked (inferred) are reconstructed.

Known risks: a copied token stays valid for its full lifetime
([arc42 §11](../02-arc42/11-risks-and-technical-debt.md), R-04). The development fallback secret must
never reach production; the server refuses to start in production without a 32-character `JWT_SECRET`
when `NODE_ENV` is `production`.
