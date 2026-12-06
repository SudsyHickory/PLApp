# E4 Live Match

**Goal:** the state of running matches lives in one place, behind ports and adapters.
**Depends on:** E3.
**Done when:** legacy no longer consumes match events.

Stories are refined before the epic starts. No Flyway migrations: state is in Redis.

| Story | Description |
|---|---|
| E4-S1 `contracts` module | Published language for `SimulateMatch` and match progress, both with team IDs, names and crests (D21); worker and legacy use it |
| E4-S2 `LiveMatch` aggregate | State overwrite rules from D6; keeps the team snapshot; plain unit tests |
| E4-S3 Ports and adapters | Kafka inbound adapter (commit after handling), Redis repository; review the 10-minute expiry |
| E4-S4 Publishing | `ScoreChanged` (also at kick-off, 0:0), `MatchStateChanged` (with names and crests), `MatchFinished` from a transactional method |
| E4-S5 Query API | Live state for a matchday, used by the schedule endpoint |
| E4-S6 Switch over | Legacy consumes `MatchFinished` to store results; remove legacy event handling; ArchUnit rules |
