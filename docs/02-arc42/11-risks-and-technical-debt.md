# 11. Risks and technical debt

These risks come from reading the code, the git history and the README. None was tested against a
running system, and the impact levels are the reviewer's reading, not measured values.

## Risks

| ID | Risk or debt | Evidence | Impact | Suggested mitigation |
|----|--------------|----------|--------|----------------------|
| R-01 | A host that does not set `NODE_ENV=production` runs with the development JWT secret, non-secure cookies and no strict content policy. | `NODE_ENV` defaults to `development` (`server/src/config/env.ts`). The secure cookie flag and the strict policy depend on it (`server/src/utils/token.ts`, `server/src/app.ts`). | High (assessed) | Set `NODE_ENV=production` on every host. Consider failing closed, or requiring `JWT_SECRET` in every environment that is not a local test. |
| R-02 | Any signed-in user can search for another user and read that user's email address. | `server/src/modules/users/users.routes.ts` matches name or email and returns up to 8 results with `toUserDTO`, which includes the email. The route does not check membership. | Medium (assessed) | Return name and avatar only to people outside the project, or limit search to people who share a project with the caller. |
| R-03 | A removed member keeps receiving live board events until they reconnect. | `server/src/modules/projects/projects.service.ts` removes the member, and `server/src/modules/projects/projects.routes.ts` emits `member:removed` to the project room. `server/src/realtime/io.ts` checks membership only when a socket joins, and nothing removes the removed user's sockets from the room. | Medium (assessed) | When a member is removed, make that user's sockets leave `project:<id>`. Check membership again before each broadcast if that is cheap enough. |
| R-04 | A stolen token stays valid for its full lifetime. | Logout only clears the cookie (`server/src/modules/auth/auth.routes.ts`). The JWT lasts `JWT_EXPIRES_IN`, 7 days by default. `README.md` (Known limitations) says there is no refresh or revocation. | Medium (assessed) | Store a token version on the user and check it in `requireAuth`, or keep a server-side session list. Shorten the default lifetime. |
| R-05 | A failed cascade delete can leave orphaned records. | `server/src/services/cascade.ts` deletes in sequence with no transaction. `README.md` says transactions need a replica set, which the dev database is not. | Low to medium (assessed) | Children are removed first, so reads stay safe. Add a periodic orphan cleanup, or use a replica set in production. |
| R-06 | Demo sign-in credentials are committed and shown in the UI. | Literal demo password in `server/src/seed.ts`; the demo account is described in the `README.md` header and hinted on the sign-in page in `client/src/pages/LoginPage.tsx`. The seed refuses production unless `--force` is passed. | Medium if the seed runs against a real database (assessed) | Do not run the seed against a production database. Remove or change the demo account on any public deployment, and remove the literal from source. |
| R-07 | The rate limiter counts per process, so several instances weaken it. | `server/src/modules/auth/auth.routes.ts` uses `express-rate-limit` with no external store. (inferred: the library default store is in memory.) | Low | Use a shared store if the app is ever run on more than one instance. |
| R-08 | Lists are unbounded in several places. | Comment threads are not paginated (`server/src/modules/comments/comments.routes.ts`). `listProjectsForUser` returns every project of the user (`server/src/modules/projects/projects.service.ts`). Presence calls `fetchSockets` on each change (`server/src/realtime/io.ts`). | Low now, grows with use | Add paging to comments and projects. Keep the notification cap at 50. |
| R-09 | Adding a member can create a duplicate membership under concurrent requests. | `addMember` checks for an existing member and then saves the whole project (`server/src/modules/projects/projects.service.ts`). There is no unique index on `members.user`. (inferred from code; not tested.) | Low | Add an atomic update that adds the member only when absent, such as a conditional `$push`. |
| R-10 | Any member can edit any card, including its assignees and due date. | `server/src/modules/tasks/tasks.routes.ts` patches a card with `requireTaskAccess('member')`. Only delete is restricted to the creator or an admin. | Low (probably intended) | Confirm the policy. If it is not intended, require the creator or an admin for changes. |
| R-11 | Client source maps ship in production builds. | `client/vite.config.ts` sets `build.sourcemap` to `true`. | Low | Turn source maps off for production, or upload them only to an error tracker. |
| R-12 | The client and the realtime path have no automated tests. | No test files exist under `client/`. `server/tests/` has no realtime test. See the [gaps list](../05-rtm/README.md#gaps). | Medium | Add client tests for the board mutations and realtime handlers, and a socket integration test. |
| R-13 | Node version statements differ. | `package.json` says `>=20`. `README.md` says "Requires Node 20+" and its stack table says Node 22. CI uses Node 22. | Low | Pick one minimum and state it in both places. |
| R-14 | The client dev server and the API read the same `PORT` variable. | `client/vite.config.ts` reads `PORT` and defaults to 5173. The API reads `PORT` in `server/src/config/env.ts` and defaults to 4000. `.env.example` sets `PORT=4000`. | Low | Use a separate variable for the client dev port, such as `CLIENT_PORT`. |
| R-15 | The git history contains a commit that removed injected loader code from the project. | Commit `dbc25e6` (2026-11-01, "remove injected malware") deletes init scripts, a VS Code task file and a font payload, and removes the hooks that ran them from `package.json`. The current tree shows no such files. The commit was not reviewed by this docs run, and the lockfile was not audited. | Potentially high if such code returns (assessed) | Review the lockfile and the dependency list before installing from a fresh clone. Keep the cleanup visible in the history. |

## Technical debt

- **Duplicate role checks.** Role rules are in both the middleware and the service layer. Both are
  needed for different cases, but the pattern is easy to misread.
- **Some server code bypasses type checks.** The `shared` package holds the DTOs, but Mongoose
  documents are cast to the expected shapes in several places. For example,
  `server/src/realtime/io.ts` casts a user document with `as unknown as UserShape`. The compiler
  cannot check those casts.
- **Mixed naming for the same concept.** The UI says "card" and "column", and the code says "task"
  and "list". The [glossary](12-glossary.md) explains the mapping.
- **Root-level Markdown notes overlap with these docs.** `ARCHITECTURE.md`, `ServerAPI.md`,
  `Realtime.md` and the `obsidian-vault/` notes describe parts of the same system. Keep one source
  of truth, and link from those notes to these docs when they are next changed.

**Evidence:** `server/src/modules/users/users.routes.ts`, `server/src/realtime/io.ts`, `server/src/modules/projects/projects.service.ts`, `server/src/modules/projects/projects.routes.ts`, `server/src/services/cascade.ts`, `server/src/seed.ts`, `client/src/pages/LoginPage.tsx`, `client/vite.config.ts`, `README.md`, git commit `dbc25e6`
