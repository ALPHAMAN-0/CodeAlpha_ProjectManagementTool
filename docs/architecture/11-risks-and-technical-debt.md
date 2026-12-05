# 11. Risks and technical debt

These risks come from reading the code. None was tested against a running system. The
severity is the author's reading of the code, not a measured value.

## Risks

| ID | Risk | Evidence in the code | Severity (assessed) | Suggested mitigation |
| --- | --- | --- | --- | --- |
| R-01 | A deployment that forgets `NODE_ENV=production` runs with the development JWT secret, insecure cookies and no CSP | `NODE_ENV` defaults to `development` in `server/src/config/env.ts`. The secure cookie flag and CSP depend on it (`server/src/utils/token.ts`, `server/src/app.ts`). | High | Set `NODE_ENV=production` on every host. Consider making the default fail closed, or require `JWT_SECRET` in every non-test environment. |
| R-02 | Any signed-in user can search for another user and read that user's email address | `server/src/modules/users/users.routes.ts` matches name or email and returns up to 8 results with `toUserDTO`, which includes `email`. No membership check is made. A code comment there says it returns "public fields only", but the email address is included. | Medium | Return name and avatar only to people outside the project. Or limit search to people who share a project with the caller. |
| R-03 | A removed member keeps receiving live board events until they reconnect | `server/src/modules/projects/projects.routes.ts` emits `member:removed` to the project room. `server/src/realtime/io.ts` checks membership only when a socket joins, and does not remove the removed user's sockets from the room. | Medium | On removal, find the user's sockets and make them leave `project:<id>`. Check membership again before each broadcast if that is cheap enough. |
| R-04 | A stolen token stays valid for its full lifetime | Logout only clears the cookie (`server/src/modules/auth/auth.routes.ts`). The JWT lasts `JWT_EXPIRES_IN`, default 7 days. README "Known limitations" says there is no refresh or revocation. | Medium | Store a token version on the user and check it in `requireAuth`, or keep a server-side session list. Shorten the default lifetime. |
| R-05 | A failed cascade delete can leave orphaned records | `server/src/services/cascade.ts` deletes in sequence with no transaction. README says transactions need a replica set, which the dev database is not. | Low to medium | Children are removed first, so reads are safe. Add a periodic orphan cleanup, or use a replica set in production. |
| R-06 | Demo credentials are public and hardcoded | README.md (Demo account line), `client/src/pages/LoginPage.tsx` (demo hint), `server/src/seed.ts` (`DEMO_PASSWORD`). `seed.ts` refuses production unless `--force` is passed. | Medium if seed runs against a real database | Do not run the seed against a production database. Remove or change the demo account on any public deployment. |
| R-07 | The rate limiter counts per process, so several instances weaken it | `server/src/modules/auth/auth.routes.ts` uses `express-rate-limit` with no external store. (Inferred: the library default store is in memory.) | Low | Use a shared store if the app is ever run on more than one instance. |
| R-08 | Lists are unbounded in several places | Comment threads are not paginated (`server/src/modules/comments/comments.routes.ts`). `listProjectsForUser` returns every project of the user (`server/src/modules/projects/projects.service.ts`). Presence calls `fetchSockets` on each change (`server/src/realtime/io.ts`). | Low now, grows with use | Add paging to comments and projects. Keep the notification cap at 50. |
| R-09 | Adding a member can create a duplicate membership under concurrent requests | `addMember` checks for an existing member and then saves the whole project (`server/src/modules/projects/projects.service.ts`). There is no unique index on `members.user`. (Inferred from code; not tested.) | Low | Add an atomic update that adds the member only when absent, such as a conditional `$push`. |
| R-10 | Any member can edit any card, including its assignees and due date | `tasks.routes.ts` patches a card with `requireTaskAccess('member')`. Only delete is restricted to the creator or an admin. | Low, probably intended | Confirm the policy. If it is not intended, require the creator or an admin for changes. |
| R-11 | Client source maps ship in production builds | `client/vite.config.ts` sets `build.sourcemap` to `true`. | Low | Turn source maps off for production, or upload them only to an error tracker. |
| R-12 | Large parts of the client and the realtime path have no automated test | No test files exist under `client/`. `server/tests/` has no realtime test. See the [gaps list](../requirements/traceability-matrix.md#gaps). | Medium | Add client tests for the board mutations and realtime handlers, and a socket integration test. |
| R-13 | Node version statements differ | `package.json` says `>=20`. README says "Requires Node 20+". CI uses Node 22. | Low | Pick one minimum and state it in both places. |
| R-14 | The client dev server reads the same `PORT` variable as the API | `client/vite.config.ts` reads `PORT` and defaults to 5173. The API reads `PORT` in `server/src/config/env.ts` and defaults to 4000. `.env.example` sets `PORT=4000`. | Low | Use a separate variable for the client dev port, such as `CLIENT_PORT`. |

## Technical debt

- **Duplicate role checks in code paths.** Role rules are in both the middleware and the service
  layer. Both are needed for different cases, but the pattern is easy to misread.
- **Some server code bypasses type checks.** The `shared` package holds the DTOs, but
  Mongoose documents are cast to the expected shapes in several places. For example,
  `server/src/realtime/io.ts` casts a user document with `as unknown as UserShape`. The
  type system cannot check those casts.
- **Mixed naming for the same concept.** The UI says "card" and "column", and the code says
  "task" and "list". The [glossary](12-glossary.md) explains the mapping.
- **Root-level Markdown notes overlap with these docs.** `ARCHITECTURE.md`, `ServerAPI.md`,
  `Realtime.md` and the `obsidian-vault/` notes describe parts of the same system. Keep one
  source of truth, and link from those notes to these docs when they are next changed.
