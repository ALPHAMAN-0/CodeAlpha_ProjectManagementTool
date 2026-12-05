# 2. Architecture constraints

Constraints are fixed decisions that the team cannot change freely. They limit the solution.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Node.js 20 or later. CI runs on Node 22. | `package.json` (`engines`), `.github/workflows/ci.yml`, `README.md` (Running it locally says Node 20+) |
| TypeScript everywhere, with `strict` and `noUncheckedIndexedAccess` on. | `tsconfig.base.json` |
| Express 5 for HTTP. Route paths use Express 5 syntax such as `*splat`. | `server/package.json`, `server/src/app.ts` |
| MongoDB is the only data store. Its connection string comes from `MONGODB_URI`. | `server/src/db/connect.ts`, `server/src/config/env.ts` |
| No MongoDB transactions in the code. Cascade deletes run one step at a time. | `server/src/services/cascade.ts`, `README.md` (Known limitations) |
| WebSockets need a long-lived process. Per-request serverless hosting cannot hold them. | `README.md` (Deploying) |
| Same origin for the API, the sockets and the client. No CORS setup. | `server/src/app.ts`, `server/src/realtime/io.ts`, `client/vite.config.ts` |
| The auth cookie is `httpOnly` and `SameSite=Lax`. It is `Secure` only in production. | `server/src/utils/token.ts` |
| The `shared` workspace must be built before the server and the client use it. The dev script builds it first. | `package.json` (`dev`, `build`), `shared/package.json` (`main`, `types`) |
| Email is not delivered. There is no verification, no password reset and no invite link. | `README.md` (Known limitations) |
| Notifications are in-app only. There is no scheduler for due-date reminders. | `README.md` (Known limitations) |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| npm workspaces: `shared`, `server` and `client`. | `package.json` (`workspaces`) |
| CI runs typecheck, tests and the production build on every push to `main` and on every pull request. | `.github/workflows/ci.yml` |
| Every package is marked `"private": true`, so npm will not publish them. | `package.json`, `server/package.json`, `client/package.json`, `shared/package.json` |
| Built as a CodeAlpha internship task. | `README.md` |

## Convention constraints

| Convention | Background / evidence |
|------------|-----------------------|
| Server TypeScript imports use explicit `.js` extensions, as NodeNext needs. | `server/src/index.ts`, `server/src/app.ts` |
| Root scripts call `tsc`, `vite` and `tsx` directly. They do not call `npm run -w`. The reason is written in the `comments` field of the root `package.json`. | `package.json`, `CLAUDE.md` |
| Authorization is checked in REST middleware and service rules only. Socket clients never send writes. | `README.md` (One rule holds the design together), `server/src/realtime/io.ts` |
| Labels are a fixed palette in code, not a collection in the database. | `shared/src/constants.ts` |
| Positions are sparse floats. The server computes them. | `shared/src/position.ts`, `server/src/utils/position.ts` |

## Related

- [Solution strategy](04-solution-strategy.md)
- [Deployment view](07-deployment-view.md)
- [Architecture decisions](09-architecture-decisions.md)

**Evidence:** `package.json`, `server/package.json`, `client/package.json`, `shared/package.json`, `tsconfig.base.json`, `.github/workflows/ci.yml`, `server/src/db/connect.ts`, `server/src/utils/token.ts`
