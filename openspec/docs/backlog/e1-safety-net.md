# E1 Safety net

**Goal:** protect externally visible behaviour before moving any code.
**Scope:** tests and specs. Production code changes only where a test cannot be written otherwise.

Tests assert the frozen contract and behaviour that must survive. They do not lock in the known problems listed in `../architecture.md`.

## E1-S1 Existing tests are green

- **Goal:** a trustworthy baseline.
- **Scope:** run the tests of `main-app` and `app-worker`, fix what fails for environment or version reasons, document how to run them.
- **Acceptance criteria:**
  - `mvnw test` passes in both applications with Docker running.
  - No test needs a manually started service or a real API key.
- **Depends on:** nothing.

## E1-S2 REST contract tests

- **Goal:** the three frozen endpoints cannot change silently.
- **Scope:** application-level tests with Testcontainers (PostgreSQL with the Flyway migrations, Redis, Kafka); football-data.org clients replaced by test doubles.
- **Acceptance criteria:**
  - `GET /matches/{matchday}` and `GET /teams/table` are checked field by field.
  - `POST /matches/simulation/{matchday}` publishes one command per match and marks the matchday `LIVE`.
  - A second POST while a matchday is live publishes nothing.
- **Depends on:** E1-S1.

## E1-S3 STOMP contract tests

- **Goal:** the live messages cannot change silently.
- **Scope:** publish match events to `match-events`, subscribe through `/websocket`, assert destinations and payloads.
- **Acceptance criteria:**
  - Every event reaches `/simulation/match-update`.
  - Only goals reach `/topic/match-logs`.
  - `/simulation/table-update` delivers rows in the table shape.
- **Depends on:** E1-S2 (shared test setup).

## E1-S4 Matchday flow test

- **Goal:** one test that follows a matchday from start to the final table.
- **Scope:** start a matchday, feed a scripted sequence of events (no random worker), check results and table.
- **Acceptance criteria:**
  - Final scores are returned by `GET /matches/{matchday}`.
  - Points, goal difference and matches played in the table are correct for a win, a draw and a loss.
  - The test is deterministic.
- **Depends on:** E1-S2.

## E1-S5 First specs

- **Goal:** describe current visible behaviour in OpenSpec.
- **Scope:** short specs under `openspec/specs` for the match schedule, matchday simulation, live updates and league table.
- **Acceptance criteria:**
  - Every requirement has at least one scenario backed by a test from this epic.
  - `openspec validate --specs` passes.
- **Depends on:** E1-S2 to E1-S4.
