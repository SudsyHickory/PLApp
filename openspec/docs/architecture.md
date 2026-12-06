# Architecture

## Current state (v1.0.0)

Two Spring Boot applications and a React frontend, orchestrated with Docker Compose.

- `main-app`: REST, STOMP, persistence (PostgreSQL), live cache (Redis), Kafka consumers and producers, all organised by technical layer.
- `app-worker`: consumes the `simulation` topic and publishes match progress to `match-events`.
- The two applications keep their own copies of the message classes.

### Known problems

Found by reading the code; not yet reproduced in a running system.

| Problem | Fixed in |
|---|---|
| A matchday is marked finished as soon as its first match ends | E5 |
| A match is lost if the worker simulating it goes down (`@Async` listener) | Later |
| Live bonus sorted sets are not cleared between matchdays | E3 |
| Restarting `main-app` during a matchday empties the team cache and breaks table updates (NPE) | E3 |
| Simulation commands are sent to Kafka before the database transaction commits | E5 |
| Two concurrent requests can both start a matchday | E5 |
| Match replay sends to `/topic/match-ticks`, which the broker does not handle | Removed in E2 |

## Target (v2.0.0): modular monolith

```
parent POM
├── main-app     one Maven module, one package per context
│   ├── fixtures
│   ├── livematch
│   ├── standings
│   └── push
├── contracts    Kafka published language shared with the worker
└── app-worker   match simulation engine
```

| Module | Responsibility | Internal architecture | Own data |
|---|---|---|---|
| Fixtures | teams, matches, matchdays, matchday lifecycle, import from football-data.org | layered CRUD + anti-corruption layer | PostgreSQL schema `fixtures` |
| Live Match | state of matches being played | small aggregate (`LiveMatch`) + ports and adapters | Redis |
| Standings | official and live league table | tactical DDD | PostgreSQL schema `standings`, provisional results in Redis |
| Push | delivery to the browser over STOMP | thin delivery adapter, not a business context | none |

Rules:

- No foreign keys or joins across contexts. Contexts refer to each other's data by ID, but may keep their own copy of display data (team name, crest). Fixtures remains its owner.
- Domain events never leave their context. Contexts talk through integration events (immutable records carrying full data, no entities) or a public module API.
- Kafka message classes live in `contracts` and are separate from in-process events. Adapters translate between them.

## Communication

| From → to | Message | Delivery |
|---|---|---|
| Fixtures → worker | `SimulateMatch` | Kafka, Event Publication Registry + `@Externalized` |
| worker → Live Match | match progress (published language) | Kafka, no inbox; offset committed after handling |
| Live Match → Standings | `ScoreChanged` (full current score) | `@EventListener` |
| Live Match → Push | `MatchStateChanged` | `@EventListener` |
| Live Match → Fixtures, Standings | `MatchFinished` | `@ApplicationModuleListener` + registry, consumers idempotent by match ID |
| Fixtures → Standings | `TeamsImported` | `@ApplicationModuleListener` + registry |
| Standings → Push | table changed (name to be set in E3) | `@EventListener` |
| Fixtures → Live Match | query for live state | public module API |

### Team names and crests

| Used by | Source | How it gets there |
|---|---|---|
| Standings (table endpoint and table updates) | own copy in schema `standings` | `TeamsImported` with `teamId, name, crest` per team; applied as insert or update that never resets results |
| Push (match updates and logs) | snapshot in the live match state | `SimulateMatch` → worker → match progress → Live Match → `MatchStateChanged` |

`ScoreChanged` and `MatchFinished` identify teams by ID only; Standings already has their names and crests.

## Frozen frontend contract

The frontend is not changed. These must keep working with the same JSON shapes.

| Kind | Path | Payload |
|---|---|---|
| REST GET | `/api/football/matches/{matchday}` | list of matches: `id, homeTeam, homeTeamGoals, homeTeamCrest, awayTeam, awayTeamGoals, awayTeamCrest, currentMinute, matchday, status` |
| REST GET | `/api/football/teams/table` | list of rows: `name, points, crest, goalsDifference, matchesPlayed` |
| REST POST | `/api/football/matches/simulation/{matchday}` | none |
| STOMP endpoint | `/websocket` | |
| STOMP | `/simulation/match-update` | `{ match, minute, action }` |
| STOMP | `/topic/match-logs` | same shape, goals only |
| STOMP | `/simulation/table-update` | same shape as the table endpoint |

`GET /matches/{matchday}` is owned by Fixtures, which overlays the live state queried from Live Match.
