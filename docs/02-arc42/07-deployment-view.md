# 7. Deployment view

This section describes how Kanvas is built, started and configured. The repository has no
production deployment files; the evidence is the scripts and the README.

## Infrastructure

No Dockerfile, compose file, Vercel or Netlify configuration, Procfile, Kubernetes manifest or
deploy workflow exists in the repository. The README says any Node host works and lists Render,
Railway, Fly and a VPS as options. The diagram of the containers is in the
[C4 deployment diagram](../03-c4-model/05-deployment.md).

Environments visible in the repository:

| Environment | How it is reached |
|-------------|-------------------|
| Local development | `npm run dev`. The web app on port 5173 proxies `/api` and `/socket.io` to the API on port 4000. The database is a local `mongod` on port 27018. |
| Production (not defined in the repository) | One process on one port. The README suggests `NODE_ENV=production`, `MONGODB_URI` pointing at a managed database, and `JWT_SECRET` of at least 32 characters. |

## Build and run

| Step | Command | What it does | Source |
|------|---------|--------------|--------|
| Install | `npm install` | Installs all workspaces | `package.json` |
| Build | `npm run build` | Compiles `shared`, then compiles `server`, then builds the client into its `dist` folder | `package.json` (`build`) |
| Start | `npm start` | Runs the compiled server entry file. The same process serves the API, the sockets and the built client | `package.json` (`start`), `server/src/app.ts` |
| Seed (optional) | `npm run seed` | Clears and fills the database with demo data. Refuses production without `--force` | `server/src/seed.ts` |
| Dev | `npm run dev` | Starts the dev database, a `shared` watcher, the API with `tsx watch`, and the Vite client | `package.json` (`dev`) |

When the built client folder exists, `server/src/app.ts` serves it with `index: false` and a one-hour
cache lifetime. A GET request for any other path that is not a static file gets `index.html`, so
client-side routes work on refresh.

## Environment variables

Names only. Values are not recorded here.

| Environment variable | Required | Purpose |
|----------------------|----------|---------|
| `NODE_ENV` | No; defaults to `development` | `production` turns on secure cookies, the strict content policy, and makes `MONGODB_URI` and `JWT_SECRET` required |
| `PORT` | No; the API defaults to 4000 | Port of the API server. The client dev server also reads it, and defaults to 5173 |
| `MONGODB_URI` | In production | MongoDB connection string. Outside production, unset means the local dev database |
| `JWT_SECRET` | In production | Signing secret for session tokens; at least 32 characters. Outside production a development fallback is used and a warning is logged |
| `JWT_EXPIRES_IN` | No; defaults to `7d` | Token lifetime; also sets the cookie lifetime |
| `COOKIE_NAME` | No; defaults to `pm_token` | Name of the auth cookie |
| `API_TARGET` | No | Proxy target for `/api` and `/socket.io` in the client dev server. Defaults to the local API on port 4000 |

Variables are read from a `.env` file in the repository root and from a `.env` file in the server
folder (`server/src/config/env.ts`). The template is `.env.example`, which holds empty values and
placeholders only.

## Hosting notes

- WebSockets need a long-lived process. Platforms that recycle a process per request cannot hold
  the connection (`README.md`, Deploying).
- Free tiers usually sleep when idle, so the first request after a quiet period can be slow.
- The health route `GET /api/health` returns a small JSON status. It can be used by an uptime
  checker (`server/src/app.ts`).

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

`npm run dev` starts four processes with `concurrently`: the dev database (`server/src/devDb.ts`),
a `shared` watcher, the API with `tsx watch`, and the Vite client. Development data is written to a
`.data` folder under the repository root, which is in `.gitignore`.

## Related

- [Crosscutting concepts](08-crosscutting-concepts.md)
- [Constraints](02-architecture-constraints.md)
- [C4 deployment](../03-c4-model/05-deployment.md)

**Evidence:** `package.json`, `server/src/app.ts`, `server/src/config/env.ts`, `server/src/devDb.ts`, `server/src/seed.ts`, `client/vite.config.ts`, `.github/workflows/ci.yml`, `.env.example`, `.gitignore`, `README.md`
