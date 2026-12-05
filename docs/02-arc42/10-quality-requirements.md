# 10. Quality requirements

This section lists the quality attributes the system is built for, as scenarios with a source,
a stimulus and a response. The repository states no performance, availability or capacity numbers,
so every measure is `Target not defined`.

## Quality tree

```mermaid
flowchart LR
    Q["Kanvas quality"]
    Q --> SEC["Security"]
    Q --> REL["Reliability"]
    Q --> LIVE["Usability and live updates"]
    Q --> MAINT["Maintainability"]
    Q --> OPS["Operability"]
    SEC --> QS01["QS-01 hidden projects"]
    SEC --> QS02["QS-02 comment threads"]
    SEC --> QS03["QS-03 owner and admins"]
    SEC --> QS04["QS-04 login answers"]
    SEC --> QS05["QS-05 assignees"]
    SEC --> QS13["QS-13 login rate"]
    REL --> QS06["QS-06 stale neighbour"]
    REL --> QS07["QS-07 renormalize"]
    REL --> QS08["QS-08 cross-project move"]
    LIVE --> QS09["QS-09 other tabs"]
    LIVE --> QS10["QS-10 reconnect"]
    MAINT --> QS12["QS-12 typing in CI"]
    OPS --> QS11["QS-11 boot check"]
```

The tree shows the qualities the code and README aim for. Each leaf is a scenario below.

## Quality scenarios

| ID | Quality | Scenario | Measure | Related requirement |
|----|---------|----------|---------|---------------------|
| QS-01 | Security | A signed-in user asks for a project they are not a member of. The response is 404, the same as for a missing project. | Target not defined | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)), FR-07 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-02 | Security | A user tries to read the comment thread of a card in a project they are not in. The response is refused. | Target not defined | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-03 | Security | An admin tries to demote or remove the owner or another admin. The response is 400 or 403. | Target not defined | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)), FR-05 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-04 | Security | Someone signs in with a wrong password or an unknown email. The response has the same message and similar work for both. | Target not defined | NFR-02 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-05 | Security | A card is assigned to a person who is not in the project. The response is 400. | Target not defined | FR-16 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-06 | Reliability | Two people move cards into the same gap. The server reads the current neighbours and ignores a stale one. | Target not defined | FR-14 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-07 | Reliability | A gap between cards is too small after many moves. The column is rewritten to clean positions and its order is kept. | Target not defined | FR-15 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-08 | Reliability | A card is moved to a column in another project. The response is 404. | Target not defined | NFR-05 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-09 | Usability | A change is made in one tab. Other tabs on the same board receive it; the sending tab does not. | Target not defined | NFR-15 ([RTM](../05-rtm/README.md#non-functional-requirements)), FR-22 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-10 | Usability | The socket drops and reconnects. The board is refetched and the room is joined again. | Target not defined | FR-25 ([RTM](../05-rtm/README.md#functional-requirements)) |
| QS-11 | Operability | Production starts without `MONGODB_URI`, or with a `JWT_SECRET` shorter than 32 characters. The process refuses to start with a message. | Target not defined | NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-12 | Maintainability | A change breaks typing in any of the three workspaces. CI fails on the typecheck step. | Target not defined | NFR-11 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| QS-13 | Security | Too many sign-in attempts come from one client. Requests are refused after 20 in 15 minutes. | Target not defined | NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Tests that back these scenarios

- QS-01: `server/tests/projects.test.ts` ("hides a project from non-members with 404, not 403").
- QS-02: `server/tests/comments.test.ts` ("keeps non-members out of a task thread").
- QS-03: `server/tests/projects.test.ts` ("will not let an admin touch the owner or a fellow admin").
- QS-04: `server/tests/auth.test.ts` ("gives the same answer for a wrong password and an unknown account").
- QS-05: `server/tests/board.test.ts` ("only assigns people who are in the project").
- QS-06: `server/tests/board.test.ts` ("ignores a stale neighbour instead of failing the move").
- QS-07: `server/tests/board.test.ts` ("renormalizes the column once the gap collapses, preserving order").
- QS-08: `server/tests/board.test.ts` ("refuses to move a card into another project").
- QS-09, QS-10, QS-11, QS-13: no automated test. Behaviour read from `server/src/realtime/emit.ts`,
  `client/src/features/realtime/useBoardRealtime.ts`, `server/src/config/env.ts` and
  `server/src/modules/auth/auth.routes.ts`.
- QS-12: `.github/workflows/ci.yml` (typecheck step).

## Targets not stated in the repository

The repository gives no latency, uptime or capacity targets. The README warns that free hosting
tiers may take about 50 seconds to wake after idle time. That is a hosting note, not a target.

**Evidence:** `server/tests/`, `server/src/middleware/projectAccess.ts`, `server/src/modules/`, `server/src/realtime/`, `server/src/config/env.ts`, `.github/workflows/ci.yml`, `README.md`
