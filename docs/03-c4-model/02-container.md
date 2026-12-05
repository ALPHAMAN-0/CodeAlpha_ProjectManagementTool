# C4 Level 2: Containers, the parts that run and store data

This diagram zooms into Kanvas. It shows the three containers, the people who use them and how
they talk. It is for technical people who need to know what runs where.

```mermaid
flowchart TB
    member(["<b>Team member</b><br/>[Person]"])
    admin(["<b>Project admin</b><br/>[Person]"])
    subgraph boundary ["Kanvas [Software System]"]
        web["<b>Web App</b><br/>[Container: React 19 single-page app in the browser]<br/>Renders boards, cards, comments and notifications"]
        api["<b>API Server</b><br/>[Container: Node.js with Express 5 and Socket.IO]<br/>Validates and authorizes writes, saves them, then broadcasts them"]
        db[("<b>Database</b><br/>[Container: MongoDB with Mongoose 8]<br/>Users, projects, columns, cards, comments and notifications")]
    end

    member -->|"Uses<br/>[HTTPS]"| web
    admin -->|"Uses<br/>[HTTPS]"| web
    web -->|"Calls the REST API under /api with the session cookie<br/>[JSON over HTTPS]"| api
    web <-->|"Joins project rooms and receives live events<br/>[WebSocket, Socket.IO]"| api
    api -->|"Reads and writes documents through Mongoose<br/>[MongoDB wire protocol]"| db
    api -->|"Serves the built web app in production<br/>[HTTP static files]"| web

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    class member,admin c4person
    class web,api,db c4container
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Web App | Container | React 19, Vite, TanStack Query, Socket.IO client | Shows the dashboard and the board; sends changes as REST calls and applies live events |
| API Server | Container | Node.js 20 or later, Express 5, Socket.IO 4 | Serves the REST API, authenticates by cookie, checks roles, saves changes, broadcasts them, and serves the built web app in production |
| Database | Container | MongoDB, Mongoose 8 | Stores the six collections: users, projects, lists, tasks, comments and notifications |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Team member | Web App | Uses the app | HTTPS |
| Project admin | Web App | Uses the app | HTTPS |
| Web App | API Server | Calls the REST API under `/api`; the session cookie goes with each call | JSON over HTTPS |
| Web App | API Server | Joins a project room and receives live events | WebSocket, Socket.IO |
| API Server | Database | Reads and writes documents | MongoDB wire protocol, through Mongoose |
| API Server | Web App | Serves the built client files in production | HTTP static files |

The development setup is different. Vite serves the web app on its own port and proxies `/api` and
`/socket.io` to the API server, so the browser still sees one origin. See
[C4 deployment](05-deployment.md).

## Notes

- The API server and the sockets run in one Node process on one port. There is no separate
  realtime server and no CORS setup.
- Writes never travel over the socket. Clients send writes as REST calls and receive broadcasts
  over the socket. See [ADR-0005](../04-adr/0005-rest-writes-with-socket-broadcast.md).

**Evidence:** `server/src/app.ts`, `server/src/index.ts`, `server/src/realtime/io.ts`,
`client/vite.config.ts`, `client/src/lib/api.ts`, `client/src/lib/socket.ts`,
`server/src/config/env.ts`, `server/package.json`, `client/package.json`, `package.json`
