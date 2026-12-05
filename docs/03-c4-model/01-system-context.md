# C4 Level 1: System context, Kanvas and its users

This diagram shows Kanvas as one box and the people who use it. It is for everyone, including
people who have never seen the code. Kanvas calls no third-party service, so no external system
is drawn.

```mermaid
flowchart TB
    member(["<b>Team member</b><br/>[Person]<br/>Creates projects, works on boards, comments and reads notifications"])
    admin(["<b>Project admin</b><br/>[Person]<br/>Owner or admin of a project: manages members, roles and columns"])
    kanvas["<b>Kanvas</b><br/>[Software System]<br/>Shared project boards with live updates"]

    member -->|"Uses boards, cards and comments<br/>[HTTPS and WebSocket]"| kanvas
    admin -->|"Manages members, roles and project settings<br/>[HTTPS and WebSocket]"| kanvas

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4system fill:#1168bd,stroke:#0b4884,color:#ffffff
    class member,admin c4person
    class kanvas c4system
```

A project admin is a team member with the admin or owner role in one project. The diagram draws
the role as a separate person because it changes what that person may do. Roles are described in
[arc42 §8](../02-arc42/08-crosscutting-concepts.md#authorization).

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Team member | Person | Web browser | Signs up, signs in, and works on the boards of the projects they belong to |
| Project admin | Person | Web browser | Adds and removes members, changes roles, and edits columns and project details |
| Kanvas | Software system | Node.js, React, MongoDB | Stores projects and boards, enforces access rules, and pushes changes to people who have a board open |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Team member | Kanvas | Uses boards, cards and comments | HTTPS (REST under `/api`) and WebSocket (Socket.IO) |
| Project admin | Kanvas | Manages members, roles and project settings | HTTPS (REST under `/api`) and WebSocket (Socket.IO) |

## External systems

None. The server dependencies in `server/package.json` include no outbound HTTP client, email
library or payment SDK. Email is not sent (see [arc42 §3](../02-arc42/03-context-and-scope.md)).

**Evidence:** `server/package.json`, `server/src/app.ts`, `server/src/realtime/io.ts`, `README.md`
