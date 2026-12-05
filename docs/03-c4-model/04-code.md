# C4 Level 4: Code, the core data model

This diagram shows the main entities that the [Mongoose Models](03-component.md#api-server) store
in the [Database](02-container.md). It shows only the fields the schemas define that matter for
the model. It is for developers. The password hash is stored on the user but is never returned by
any route, so it is left out here.

```mermaid
classDiagram
    class User {
        +string name
        +string email
        +string avatarColor
    }
    class Project {
        +string name
        +string description
        +ObjectId owner
    }
    class ProjectMember {
        +ObjectId user
        +Role role
        +Date joinedAt
    }
    class List {
        +string title
        +number position
    }
    class Task {
        +string title
        +string description
        +string priority
        +string[] labels
        +number position
        +Date dueDate
        +number commentCount
    }
    class Comment {
        +string body
        +Date editedAt
    }
    class Notification {
        +NotificationType type
        +boolean read
    }
    Project "1" *-- "0..*" ProjectMember : members
    Project "1" --> "*" List : columns
    List "1" --> "*" Task : cards
    Task "1" --> "*" Comment : thread
    Task "*" --> "*" User : assignees
    Notification "*" --> "1" User : recipient
```

## Entities

| Entity | Collection of | Key fields | Relations |
|--------|---------------|------------|-----------|
| User | Users | name, email (unique), avatar colour, password hash (not returned) | Owns nothing directly; is a member, assignee, author or recipient |
| Project | Projects | name (up to 80 characters), description (up to 500), owner, members | Has many lists; members are embedded |
| ProjectMember | Embedded in Project | user, role (`member`, `admin` or `owner`), joined date | Points to a User |
| List | Lists (columns) | title (up to 60), position | Belongs to a project; holds tasks |
| Task | Tasks (cards) | title (up to 200), description (up to 5000), priority (`low`, `medium`, `high`), labels (up to 6 keys), position, due date, comment count, creator | Belongs to a list; assignees point to Users |
| Comment | Comments | body (up to 2000), edited date | Belongs to a task and a project; has an author |
| Notification | Notifications | type, read flag | Points to a recipient, an actor and optionally a project, task or comment |

Notes:

- `ProjectMember.role` and `Task.labels` are fixed sets. The labels are a palette in code, not a
  collection. See the glossary in [arc42 §12](../02-arc42/12-glossary.md).
- Denormalized fields: `Task.project` (for one-hop access checks), `Comment.project`, and
  `Task.commentCount` (for the card badge). See [ADR-0003](../04-adr/0003-mongodb-with-mongoose.md).
- The schemas define indexes for board order, project membership and the unread notification query.

**Evidence:** `server/src/models/User.ts`, `server/src/models/Project.ts`, `server/src/models/List.ts`,
`server/src/models/Task.ts`, `server/src/models/Comment.ts`, `server/src/models/Notification.ts`,
`shared/src/constants.ts`
