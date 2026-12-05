# C4 model: Kanvas diagrams

The [C4 model](https://c4model.com) shows the architecture as a set of maps at different zoom
levels. Start at Level 1 and zoom in only as far as you need. These pages are the single source
for the diagrams: [arc42](../02-arc42/README.md) links here instead of copying them.

| Level | Page | Shows | Audience |
|-------|------|-------|----------|
| 1 | [System context](01-system-context.md) | Kanvas as one box, its users and the systems it talks to | Everyone |
| 2 | [Containers](02-container.md) | The web app, the API server and the database, and how they talk | Technical people |
| 3 | [Components](03-component.md) | The parts inside the API server and inside the web app | Developers |
| 4 | [Code](04-code.md) | The core data model (ORM models) | Developers |
| + | [Deployment](05-deployment.md) | Where the containers run in development; production hosting is not set in the repository | Developers, operators |

## Legend

```mermaid
flowchart LR
    p(["<b>Person</b>"])
    s["<b>Software system</b><br/>this one"]
    c["<b>Container</b>"]
    k["<b>Component</b>"]
    x["<b>External system</b>"]
    d[("<b>Data store</b>")]
    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class p c4person
    class s c4system
    class c,d c4container
    class k c4component
    class x c4external
```

Shapes: a person is a rounded box, a software system or container is a box, a data store is a
cylinder, and a component is a light box. Every arrow has a label that says what it does and the
protocol it uses.

## Names used on every page

One name per thing. The same name appears in these diagrams, in arc42, in the ADRs and in the RTM.

| Name | Type | Meaning |
|------|------|---------|
| Team member | Person | A signed-in user. Any project role. |
| Project admin | Person | A team member with the owner or admin role in a project. The role changes what the person may do. |
| Kanvas | Software system | The whole system: web app, API server and database. |
| Web App | Container | The React single-page app that runs in the browser. |
| API Server | Container | The Node.js process that serves the REST API, the Socket.IO endpoint and, in production, the built web app. |
| Database | Container | The MongoDB database that holds all data. |
| Auth Module, Users Module, Projects Module, Lists and Tasks Module, Comments Module, Notifications Module | Component | The server modules, one per resource. |
| Auth Middleware, Access Middleware, Validation Middleware, Error Middleware | Component | Request middleware for sessions, roles, validation and errors. |
| Notify Service, Cascade Service | Component | Server services for notifications and for deletes that span collections. |
| Realtime Gateway, Realtime Emitter | Component | Socket.IO connections, rooms and presence; and the typed broadcast helpers. |
| Mongoose Models | Component | The schemas for the six collections. |
| Pages, Auth Guards, Projects Feature, Board Feature, Task Feature, Notifications Feature, Realtime Feature | Component | Web app parts, one per screen or feature. |
| API Client, Socket Client, Query Cache | Component | Web app libraries for REST calls, the socket and the server-data cache. |

## Notation rules

1. Every element shows its name, its type in brackets, its technology (containers and components)
   and a one-line responsibility.
2. Every arrow points one way and has a label: a verb phrase and the protocol, for example
   `Reads and writes using<br/>[MongoDB wire protocol]`.
3. Every diagram has a heading that says its level and scope.
4. A diagram shows at most about 15 to 20 elements. Larger areas are split.
5. Names match the table above everywhere.
6. Only what exists in code or configuration is drawn. Platform behaviour that the code relies on
   is marked `(inferred)` in its label.

## Evidence

`README.md`, `server/package.json`, `client/package.json`, `server/src/app.ts`, `server/src/index.ts`,
`server/src/realtime/io.ts`, `client/src/lib/api.ts`, `client/src/lib/socket.ts`.
