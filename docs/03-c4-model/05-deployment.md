# C4 Deployment: where the containers run

This is a supplementary view. The repository has no production deployment files, so this page
shows how the containers run on a developer machine with `npm run dev`. Production hosting is
not set in the repository. See [arc42 §7](../02-arc42/07-deployment-view.md) for the evidence.

```mermaid
flowchart TB
    subgraph dev ["Developer machine [Deployment node: npm run dev]"]
        webI["<b>Web App</b><br/>[Container: Vite dev server on port 5173]"]
        apiI["<b>API Server</b><br/>[Container: tsx watch on port 4000]"]
        dbI[("<b>Database</b><br/>[Container: local mongod on port 27018]")]
    end
    webI -->|"Proxies /api and /socket.io to<br/>[HTTP and WebSocket]"| apiI
    apiI -->|"Reads and writes documents using<br/>[MongoDB wire protocol]"| dbI

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class webI,apiI,dbI c4container
    style dev fill:none,stroke:#444444
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Developer machine | Deployment node | `npm run dev` starts four processes: the dev database, a shared-package watcher, the API server and the Vite client | Runs all containers for development |
| Web App | Container instance | Vite dev server | Serves the React app on port 5173 and proxies `/api` and `/socket.io` |
| API Server | Container instance | tsx watch, Node.js | Serves the API and sockets on port 4000 (default) |
| Database | Container instance | Local `mongod`, started by `server/src/devDb.ts` | Stores development data under the repository's `.data` folder |

## Production

Not set in the repository: no Dockerfile, compose file, Vercel or Netlify configuration, Procfile,
or deploy job. The README lists Render, Railway, Fly and a VPS as options. Any of them would run
the one process described in [C4 Level 2](02-container.md), with `MONGODB_URI` pointing at a
MongoDB server. The process must be long-lived because it holds WebSocket connections.

**Evidence:** `package.json` (scripts `dev`, `dev:db`, `start`), `server/src/devDb.ts`,
`client/vite.config.ts`, `server/src/config/env.ts`, `README.md` (Running it locally, Deploying)
