# E5 Fixtures

**Goal:** Fixtures owns teams, matches and the matchday lifecycle.
**Depends on:** E4.
**Done when:** legacy holds no business logic.

Stories are refined before the epic starts.

| Story | Description |
|---|---|
| E5-S1 Own schema | Flyway `V7+`: schema `fixtures` for teams, matches and matchdays |
| E5-S2 Anti-corruption layer | football-data.org import; publishes `TeamsImported` |
| E5-S3 Matchday lifecycle | Finishes only when all matches finished; only one live matchday, also under concurrent requests |
| E5-S4 Reliable start | `SimulateMatch` through the registry and `@Externalized` |
| E5-S5 Schedule endpoint | Stored data overlaid with live state; only kick-off and result are persisted |
| E5-S6 Switch over | Remove the legacy schedule code |

**Fixes:** early matchday finish, double start, send before commit.
