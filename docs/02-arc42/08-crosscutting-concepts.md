# 8. Crosscutting concepts

These concepts apply across many parts of the system. Each one says how it works and where the
code is.

## Authentication

- Sign-up and sign-in issue a JWT whose subject is the user id. The token is signed with
  `JWT_SECRET`. The algorithm is the library default (HS256), which is an inference from the
  library defaults, as no algorithm is set in the code (`server/src/utils/token.ts`).
- The token is stored in a cookie named by `COOKIE_NAME`. The cookie is `httpOnly`, `SameSite=Lax`
  and `path=/`, and `Secure` only when `NODE_ENV=production` (`server/src/utils/token.ts`).
- The cookie lifetime equals `JWT_EXPIRES_IN`, parsed by `server/src/utils/duration.ts`.
- `requireAuth` reads the cookie, verifies the token and loads the user. A valid token for a
  deleted user clears the cookie (`server/src/middleware/auth.ts`).
- Logout only clears the cookie. The token stays valid until it expires (`README.md`, Known
  limitations). See [§11](11-risks-and-technical-debt.md).
- Sockets use the same cookie during the handshake. An unauthenticated socket is refused
  (`server/src/realtime/io.ts`).

## Authorization

- Roles are `member`, `admin` and `owner`, with ranks 1, 2 and 3 (`shared/src/constants.ts`).
- Route guards take a minimum role: `requireProjectRole`, `requireListAccess`, `requireTaskAccess`,
  `requireCommentAccess` (`server/src/middleware/projectAccess.ts`).
- A non-member gets 404, not 403, so a project's existence is not revealed. A member without the
  needed role gets 403.
- Rank rules sit in the service layer. An actor can act only on a member of lower rank. The owner's
  role cannot be changed, and the owner cannot leave (`server/src/modules/projects/projects.service.ts`).
- A card can be deleted by its creator or by an admin. Comments can be edited only by their
  author. An author or an admin can delete a comment (`server/src/modules/tasks/tasks.routes.ts`,
  `server/src/modules/comments/comments.routes.ts`).
- Any member can edit a card's fields, including its assignees and due date. See
  [R-10](11-risks-and-technical-debt.md).
- Assignees must be members of the project (`server/src/modules/tasks/tasks.service.ts`).

## Validation

- Every request body is parsed with a Zod schema from `shared/src/schemas.ts` by `validateBody`.
  Query strings use `validateQuery`.
- Schemas trim strings, set defaults and limit lengths. Ids that are checked use a 24-hex-digit
  pattern (`objectId` in `shared/src/schemas.ts`). Passwords must be 8 to 72 characters and contain
  a letter and a digit.
- Mongoose validation runs as well, in the models.

## Error handling

- Known errors are `AppError` instances with a status code (`server/src/middleware/error.ts`).
  Helpers `badRequest`, `unauthorized`, `forbidden`, `notFound` and `conflict` build them.
- Zod errors become 400 with field details. Cast errors become 400. Duplicate-key errors (code
  11000) become 409.
- Unknown errors become 500 with a generic message. Outside production the message is shown too,
  which helps development.
- Unknown `/api` routes return a JSON 404.
- The client wraps failures in `ApiError` (`client/src/lib/api.ts`). Query retries are skipped for
  4xx responses (`client/src/lib/queryClient.ts`).

## Persistence

- MongoDB through Mongoose 8. Models are in `server/src/models/`.
- `passwordHash` is `select: false`, and `toJSON` removes it as well.
- Some values are denormalized on purpose: `Task.project` for one-hop authorization, and
  `Task.commentCount` for the card badge. `Comment.project` is also denormalized.
- Indexes exist for board order, membership lookups and the unread notification query.
- No foreign keys. Deletes cascade in code (`server/src/services/cascade.ts`). Cascades are not
  transactional. Children are removed first, so an interrupted delete leaves orphans, not dangling
  references in reads (`README.md`, Known limitations).

## Realtime

- Rooms: one per user (`user:<id>`) and one per project (`project:<id>`), built by `roomForUser` and
  `roomForProject` in `shared/src/events.ts`.
- Clients send only `project:join` and `project:leave`. Joining re-checks membership.
- Every server broadcast is typed by `ServerToClientEvents` in `shared/src/events.ts`.
- Echo suppression: the client sends its socket id in `x-socket-id` on writes. Broadcasts use
  `.except(socketId)` (`server/src/realtime/emit.ts`).
- Presence: the server lists the users with a socket in the room and emits `presence:update`
  (`server/src/realtime/io.ts`).
- Membership is checked when a socket joins a room. Removing a member does not remove their open
  sockets from the room (see [R-03](11-risks-and-technical-debt.md)).
- After a reconnect the client rejoins the room and refetches the board.

## Ordering

- Positions are floats. A new item goes at the end at `POSITION_STEP` (1000) after the last one.
  A move writes the midpoint of its neighbours (`shared/src/position.ts`).
- When the gap between neighbours is below `MIN_POSITION_GAP` (0.0001), the whole column is
  rewritten to multiples of 1000 and the new positions are broadcast.

## Configuration

- All environment variables are validated once at boot with Zod (`server/src/config/env.ts`).
  Production refuses to start without `MONGODB_URI` or a 32-character `JWT_SECRET`.
- Outside production, a fixed development JWT secret is used and a warning is logged. This is a
  development-only fallback. Do not deploy with it.

## Security headers and transport

- Helmet runs in every environment with its default headers. Its default HSTS header is therefore
  sent in development too, because the code does not turn it off (`server/src/app.ts`).
- The strict content security policy is production only. The production policy allows scripts only
  from `self`, restricts connections to `self` and WebSockets, and sets `frame-ancestors` to none.
- Cross-origin embedder policy is off.
- Trust proxy is set to 1 in production, so rate limits see the client address.

## Rate limiting

- Sign-in and sign-up share one limiter: 20 requests per 15 minutes (`server/src/modules/auth/auth.routes.ts`).
  It is skipped under the test environment.
- The limiter's store is the library default, which is in memory for each process (inferred).

## Logging

- The app logs with `console` only. There is no logger library.
- Startup logs the server URL and the database URI with the password replaced by `***`
  (`server/src/index.ts`).
- Server errors (status 500 and above) are printed with `console.error` (`server/src/middleware/error.ts`).

## Internationalisation

Not applicable: the UI strings and error messages are written in English directly in the code and
there is no translation layer.

## Testing

- Integration tests use Supertest against `createApp()` and an in-memory MongoDB per test file. The
  database is cleared after every test (`server/tests/setup.ts`). There are 41 test cases in six files.
- There are no client tests and no realtime tests. See [§10](10-quality-requirements.md).

## Related

- [Architecture decisions](09-architecture-decisions.md)
- [Quality requirements](10-quality-requirements.md)

**Evidence:** `server/src/utils/token.ts`, `server/src/middleware/auth.ts`, `server/src/middleware/projectAccess.ts`, `server/src/middleware/error.ts`, `server/src/realtime/io.ts`, `server/src/realtime/emit.ts`, `server/src/app.ts`, `server/src/config/env.ts`, `shared/src/schemas.ts`, `shared/src/position.ts`, `server/tests/setup.ts`
