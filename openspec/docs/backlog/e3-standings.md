# E3 Standings

**Goal:** Standings owns the league table, built with tactical DDD.
**Depends on:** E2.
**Done when:** legacy no longer computes or stores the table.

Stories are refined before the epic starts.

| Story | Description |
|---|---|
| E3-S1 Domain model | League table, team standing, match result; ranking by points, goal difference, goals scored. Plain unit tests |
| E3-S2 Own schema | Flyway `V7+`: schema `standings`, data moved from `teams_table`, Event Publication Registry table |
| E3-S3 Integration events | `ScoreChanged`, `MatchFinished`, `TeamsImported`; legacy publishes them temporarily. Match events carry `homeTeamId` and `awayTeamId`, which legacy looks up because current messages hold only names. `TeamsImported` carries `teamId, name, crest`; applying it never resets results (D21) |
| E3-S4 Official table | Apply `MatchFinished` once per match ID |
| E3-S5 Live table | Provisional results in Redis, cleared when the match finishes; survives a restart; keeps current "matches played" behaviour during a live match |
| E3-S6 Switch over | Standings serves the table endpoint and table updates; remove the legacy table code; ArchUnit rules |

**Fixes:** stale live bonus between matchdays, NPE after a restart.
