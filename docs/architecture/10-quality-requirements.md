# 10. Quality requirements

## Quality tree

```mermaid
flowchart TB
    Q["Kanvas quality"]
    Q --> SEC["Security"]
    Q --> CON["Consistency"]
    Q --> LIVE["Liveness"]
    Q --> MAINT["Maintainability"]
    Q --> OPS["Operability"]
    SEC --> SEC1["Authorization on every write"]
    SEC --> SEC2["No account enumeration"]
    SEC --> SEC3["Credentials never returned"]
    CON --> CON1["Positions computed on the server"]
    CON --> CON2["Cascade removes children first"]
    LIVE --> LIVE1["Board events reach viewers"]
    LIVE --> LIVE2["Resync after reconnect"]
    MAINT --> MAINT1["One contract for client and server"]
    MAINT --> MAINT2["Integration tests on the API"]
    OPS --> OPS1["Fails at boot on bad config"]
    OPS --> OPS2["One process to run"]
```

The tree lists what the code and README aim for. Only the items named in the scenarios
below have a source to point to.

## Quality scenarios

Measures are not given because the repository does not record any performance or
availability numbers. Where a scenario has a test, the test is named.

| ID | Quality | Scenario | Response in the code | Verified by |
| --- | --- | --- | --- | --- |
| QS-01 | Security | A signed-in user asks for a project they are not in | 404 with the same message as a missing project | `server/tests/projects.test.ts` ("hides a project from non-members with 404, not 403") |
| QS-02 | Security | A user tries to read a comment thread of a card in another project | Refused | `server/tests/comments.test.ts` ("keeps non-members out of a task thread") |
| QS-03 | Security | An admin tries to demote or remove the owner or another admin | Refused with 400 or 403 | `server/tests/projects.test.ts` ("will not let an admin touch the owner or a fellow admin") |
| QS-04 | Security | Someone tries to log in with a wrong password or an unknown email | Same message and similar work for both | `server/tests/auth.test.ts` ("gives the same answer for a wrong password and an unknown account") |
| QS-05 | Security | A card is assigned to a person who is not in the project | Refused with 400 | `server/tests/board.test.ts` ("only assigns people who are in the project") |
| QS-06 | Consistency | Two people move cards into the same gap | The server reads current neighbours and ignores a stale one | `server/tests/board.test.ts` ("ignores a stale neighbour instead of failing the move") |
| QS-07 | Consistency | A gap between cards is too small after many moves | The column is rewritten to clean positions and the order is kept | `server/tests/board.test.ts` ("renormalizes the column once the gap collapses, preserving order") |
| QS-08 | Consistency | A card is moved to a column in another project | Refused with 404 | `server/tests/board.test.ts` ("refuses to move a card into another project") |
| QS-09 | Liveness | A change is made in one tab | Other tabs on the same board receive the change, the sender does not | None (no realtime test). Behaviour read from `server/src/realtime/emit.ts`. |
| QS-10 | Liveness | The socket drops and reconnects | The board is refetched and the room is joined again | None (no client test). Behaviour read from `client/src/features/realtime/useBoardRealtime.ts`. |
| QS-11 | Operability | Production starts without `MONGODB_URI` or with a short `JWT_SECRET` | The process refuses to start with a message | None (no test). Behaviour read from `server/src/config/env.ts`. |
| QS-12 | Maintainability | A change breaks typing in any of the three workspaces | CI fails on typecheck | `.github/workflows/ci.yml` (step "Typecheck") |
| QS-13 | Security | Too many login attempts from one client | Requests are refused by the limiter after 20 in 15 minutes | None (no test). The limiter is skipped under the test environment. |

## Targets not stated in the repository

The repository gives no latency, uptime or capacity targets. The README warns that free
hosting tiers may take about 50 seconds to wake after idle time. That is a hosting note,
not a target.
