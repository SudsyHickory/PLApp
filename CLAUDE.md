# CLAUDE.md

Premier League match simulator being refactored from a big ball of mud (`v1.0.0`) into a modular monolith (`v2.0.0`).

## Read first

| File | Content |
|---|---|
| `openspec/docs/plan.md` | epics, order of work, workflow, definition of done |
| `openspec/docs/architecture.md` | current and target architecture, frozen frontend contract |
| `openspec/docs/decisions.md` | agreed decisions; do not reopen them silently |
| `openspec/docs/backlog/` | epics and stories |
| `openspec/specs/` | behaviour of the system |

If code, specs and documents contradict each other, ask the author. Differences between the current code and the target architecture are expected.

## Layout

- `main-app/`: Spring Boot backend (REST, STOMP, PostgreSQL, Redis, Kafka)
- `app-worker/`: Spring Boot match simulation engine (Kafka)
- `frontend/`: React application, not part of the refactoring
- `compose.yaml`: the whole system, including infrastructure

## Run and test

Running needs Docker and a `.env` file in the root with `FOOTBALL_API_KEY`.

```powershell
docker compose up --build
```

Frontend: http://localhost:5173, backend: http://localhost:8080.

Tests are run per application from its directory (Testcontainers needs Docker):

```powershell
.\mvnw test
```

## Rules

- Do not modify `frontend/`. Its REST and STOMP contract is frozen (see `architecture.md`).
- Never edit Flyway migrations `V1`-`V6`; add new versions.
- Never commit `.env` or print its content.
- One backlog story becomes one OpenSpec change when it is started.
- One branch per epic; pull request to `master` with a merge commit, no squash.
- After finishing a story, update `openspec/docs`.
