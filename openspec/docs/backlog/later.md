# Later (not part of v2.0.0)

| Item | Notes |
|---|---|
| Match recovery after a worker dies | Watchdog in Fixtures; worker resumes from minute and score; attempt number in command and events; last-update timestamp; Redis state must outlive detection |
| Live Match reliability | Saving state and publishing `MatchFinished` are not atomic across Redis and PostgreSQL |
| Reliable event delivery | Modulith's Event Publication Registry keeps failed publications but does not retry them by itself. Decide the retry policy: `republish-outstanding-events-on-restart`, a scheduled `FailedEventPublications.resubmit(...)`, `abandon-after-attempts` and `AbandonPolicy` (Modulith 2.2). Check whether resubmissions count towards the attempt limit. Important for the move to microservices; until then `v2.0.0` may lose `MatchFinished` or `TeamsImported` after a listener failure |
| Inbox pattern | Natural first candidate: `MatchFinished` in Standings |
| Match replay | Rebuild after `v2.0.0` |
| Microservices (`v3.0.0`) | Extract contexts: own databases, Kafka between services, contract versioning, local copies instead of cross-context queries |
| Newer Node.js LTS | Locally and in the frontend Dockerfile; Node 22 support ends around April 2027 |
