# 7. Deployment view

## Build and run

The repository has no Dockerfile, no compose file, no Vercel configuration and no deploy
workflow. Deployment is described only in the README, which says any Node host works.

| Step | Command | What it does | Source |
| --- | --- | --- | --- |
| Install | `npm install` | Installs all workspaces. | `package.json` |
| Build | `npm run build` | Compiles `shared`, then compiles `server` into its dist folder, then builds the client into its dist folder. | `package.json` (`build`) |
| Start | `npm start` | Runs the compiled server entry file. The same process serves the API, the sockets and the built client. | `package.json` (`start`), `server/src/app.ts` |
| Seed (optional) | `npm run seed` | Clears and fills the database with demo data. Refuses production without `--force`. | `server/src/seed.ts` |

When the built client folder exists, `server/src/app.ts` serves it with `index: false` and a
one-hour cache lifetime. A GET request for any other path that is not a static file
gets `index.html`, so client-side routes work on refresh.

## Environment variables

Names only. Values are not recorded here.

| Variable | Used by | Required | Notes |
| --- | --- | --- | --- |
| `NODE_ENV` | server | no, defaults to `development` | `production` turns on secure cookies, CSP and HSTS, and makes `MONGODB_URI` and `JWT_SECRET` required. |
| `PORT` | server, client dev server | no, server defaults to 4000 | The client dev server also reads `PORT` in `client/vite.config.ts`. |
| `MONGODB_URI` | server, seed | in production | Unset outside production means the local dev database on port 27018. |
| `JWT_SECRET` | server | in production | Must be at least 32 characters. Outside production a development fallback is used and a warning is logged. |
| `JWT_EXPIRES_IN` | server | no, defaults to `7d` | Also sets the cookie lifetime. |
| `COOKIE_NAME` | server | no, defaults to `pm_token` | Name of the auth cookie. |
| `API_TARGET` | client dev server | no | Proxy target for `/api` and `/socket.io` in development. Defaults to the local API on port 4000. |

Variables are read from a `.env` file in the repository root and from a `.env` file in the server folder
(`server/src/config/env.ts`). The template is `.env.example`, which holds empty values
and placeholders only.

## Hosting

The README lists Render, Railway, Fly and a VPS as options. Its settings are:

- Build command: `npm install && npm run build`
- Start command: `npm start`
- Environment: `NODE_ENV=production`, `MONGODB_URI`, `JWT_SECRET`

The README notes that free tiers sleep when idle, so the first request can be slow. It
also notes that the health route under `/api` (in `server/src/app.ts`) can be used by an uptime pinger.

## Continuous integration

`.github/workflows/ci.yml` runs on every push to `main` and on every pull request:

1. Check out the code and set up Node 22 with the npm cache.
2. Restore a cache of the MongoDB binaries used by `mongodb-memory-server`.
3. `npm ci`
4. `npm run typecheck`
5. `npm test`
6. `npm run build`

CI does not deploy anything.

## Local development

`npm run dev` starts four processes with `concurrently`: the dev database
(`server/src/devDb.ts`), a `shared` watcher, the API with `tsx watch`, and the Vite
client. Vite serves on port 5173 and proxies to the API on port 4000. Development data
is written to a `.data` folder under the repository root, which is in `.gitignore`.

## Related

- [Crosscutting concepts](08-crosscutting-concepts.md)
- [Constraints](02-architecture-constraints.md)
