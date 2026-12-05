# ADR-0004: Keep the session in a JWT inside an httpOnly cookie

**Date**: unknown
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; the Date above is unknown.

## Context
The browser app calls the REST API and opens a Socket.IO connection. Both need the caller's
identity. The README says the app is same-origin and that no token should be readable from
JavaScript. The socket must authenticate at the handshake, and the same credential should
serve both transports.

## Decision
Sign-in and sign-up issue a JWT signed with the `JWT_SECRET` value. The token is stored in a
cookie named by `COOKIE_NAME`. The cookie is `httpOnly`, `SameSite=Lax`, and `Secure` in
production. Its lifetime follows `JWT_EXPIRES_IN`, which defaults to 7 days. Each request and
each socket handshake reads the cookie and verifies the token.

## Alternatives Considered
### Alternative 1: Server-side sessions in the database
- **Pros**: Sessions can be revoked at once.
- **Cons**: Each request needs a database lookup for the session. The socket handshake needs it
  too.
- **Why not**: (inferred) The README does not say. The code does not store sessions. Revocation
  is listed as a known limitation.

### Alternative 2: Bearer token kept in browser storage
- **Pros**: Easy to attach to requests and to send over the socket handshake.
- **Cons**: JavaScript can read the token, so any script injection exposes it.
- **Why not**: The README says no token is ever readable from JavaScript. (inferred for the
  reason; stated as a design goal in the README)

## Consequences
### Positive
- No token is visible to page scripts.
- The same cookie works for REST and for sockets, with no second credential.
- Logout is a single cookie clear.

### Negative
- A token cannot be revoked before it expires. Logout clears only the cookie.
- The cookie is first-party only, so the API cannot be called from another origin with a
  cookie.

### Risks
- A copied token stays valid for its full lifetime. See
  [§11](../architecture/11-risks-and-technical-debt.md) (R-04).
- The development fallback secret must never reach production. The server refuses to start in
  production without a 32-character `JWT_SECRET`, but only when `NODE_ENV` is `production`.
