# Decisions

| # | Decision | Why / consequence |
|---|---|---|
| D1 | Rebuild the backend as a modular monolith with Fixtures, Live Match and Standings; the frontend stays untouched | Portfolio project; frontend contract is frozen (see `architecture.md`) |
| D2 | Each context gets the internal architecture that matches its complexity | Layered + ACL, ports and adapters, tactical DDD |
| D3 | Design boundaries so contexts can be extracted later, but build no microservice infrastructure now | Wrong boundaries are expensive to fix; delivery mechanisms are replaceable |
| D4 | Separate domain events from integration events | Domain events can change freely; integration events are a public contract |
| D5 | Event Publication Registry only for facts that must not be lost (`SimulateMatch`, `MatchFinished`, `TeamsImported`); plain `@EventListener` for score changes and ticks | A lost tick is repaired by the next one. A synchronous listener couples modules, so nothing may rely on that coupling |
| D6 | No inbox table. `LiveMatch` overwrites its state, ignores events after `FINISHED`, and never lets an older minute overwrite a newer one | Redelivery from Kafka is harmless |
| D7 | `@ApplicationModuleListener` needs a transaction, so Live Match publishes `MatchFinished` from a `@Transactional` method even though its state is in Redis | Without a transaction the listener is not invoked |
| D8 | A matchday finishes only when all its matches have finished | Until match recovery exists, a dead worker leaves the matchday `LIVE` until the database is rebuilt |
| D9 | Fixtures stores only kick-off and final result; live state comes from Live Match | Replaces the every-10th-minute write-behind |
| D10 | Standings keeps its own copy of team names and crests, fed by `TeamsImported` | No query into Fixtures |
| D11 | Goals scored becomes a ranking criterion after points and goal difference | Not exposed in the JSON |
| D12 | Keep Flyway and `ddl-auto=validate`. Never edit `V1`–`V6`; add `V7+` per story | The database may be rebuilt from scratch, so data migrations need not be elaborate |
| D13 | Remove Replay and Kafka Streams | Currently broken; kept in the backlog |
| D14 | The worker changes only as far as `contracts` requires | Focus is on the monolith |
| D15 | Java 25 and Jackson 3. Target Spring Boot 4.2.0, Spring Modulith 2.2.0, ArchUnit 1.5.1 | Latest releases on Maven Central on 2026-12-05; compatibility is verified in E2. The project is on Boot 4.0.3 today |
| D16 | Tests: characterization tests first, then `modules.verify()`, ArchUnit in Live Match and Standings, plain domain unit tests, Testcontainers flows | |
| D17 | OpenSpec is introduced before the refactoring. A story becomes an OpenSpec change only when it is started | Changes written in advance go stale |
| D18 | One branch per epic, at least one commit and push per story, pull request to `master` with a merge commit (no squash) | Keeps the history readable |
| D19 | GitHub Releases only for major versions: `v1.0.0` big ball of mud, `v2.0.0` modular monolith, `v3.0.0` microservices | Published tags are never moved |
| D20 | Learning mode through the learning-output-style plugin, which decides during implementation what the author writes | Stories and tasks do not assign author work in advance |
| D21 | Live matches carry a snapshot of display data: `SimulateMatch` holds team IDs, names and crests, the worker returns them in match progress, and Live Match keeps them in the match state and passes them to Push | `/simulation/match-update` needs names and crests; no extra queries and no data of its own in Push. The snapshot is taken at kick-off. Fixtures remains the owner |
