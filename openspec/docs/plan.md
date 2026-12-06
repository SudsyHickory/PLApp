# Plan

Goal: turn the big ball of mud (`v1.0.0`) into a modular monolith (`v2.0.0`) without breaking the running application.

## Epics

| Epic | Branch | Goal | Depends on | Done when | Status |
|---|---|---|---|---|---|
| [E0 Workshop](backlog/e0-workshop.md) | `feature/e0_workshop` | reproducible starting point, tooling, plan | | `v1.0.0` released, OpenSpec and docs merged | in progress |
| [E1 Safety net](backlog/e1-safety-net.md) | `feature/e1_safety_net` | current behaviour protected by tests and described in specs | E0 | contract and flow tests green, first specs in `openspec/specs` | todo |
| [E2 Foundation](backlog/e2-foundation.md) | `feature/e2_foundation` | one build, current versions, module skeleton | E1 | multi-module build and Docker work, `modules.verify()` green | todo |
| [E3 Standings](backlog/e3-standings.md) | `feature/e3_standings` | first extracted context | E2 | legacy no longer computes the table | todo |
| [E4 Live Match](backlog/e4-live-match.md) | `feature/e4_live_match` | live state behind ports and adapters | E3 | legacy no longer consumes match events | todo |
| [E5 Fixtures](backlog/e5-fixtures.md) | `feature/e5_fixtures` | schedule and matchday lifecycle | E4 | legacy holds no business logic | todo |
| [E6 Wrap-up](backlog/e6-wrap-up.md) | `feature/e6_wrap_up` | finished monolith | E5 | `v2.0.0` released | todo |

[Later](backlog/later.md) collects what is deliberately out of scope for `v2.0.0`.

Standings goes first because it mostly consumes events and has the clearest logic. Until E4 and E5 the legacy code temporarily publishes the events Standings needs.

## Workflow

1. Create the epic branch from an up-to-date `master`.
2. Before an epic starts (E3–E6), refine its stories and add acceptance criteria.
3. Start a story as an OpenSpec change (`/openspec-propose`), implement it (`/openspec-apply-change`), archive it (`/openspec-archive-change`).
4. Commit and push at least once per story. Mark the story done in its backlog file.
5. At the end of the epic open a pull request to `master` and merge it with a merge commit.

## Definition of done (every story)

- Build and tests are green.
- The application starts with `docker compose up --build` and a matchday can be simulated.
- The frozen frontend contract still holds.
- Specs and these documents reflect the change.
