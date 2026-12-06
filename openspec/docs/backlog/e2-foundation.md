# E2 Foundation

**Goal:** a consistent build and a module skeleton the contexts can move into.
**Scope:** build, versions, dead code, packaging. No behaviour changes.

## E2-S1 Remove Replay and Kafka Streams

- **Scope:** delete the replay endpoint, the Streams topology and state directory settings (`compose.yaml`, `.gitignore`), and the custom serializers if nothing else uses them.
- **Acceptance criteria:** no `kafka-streams` dependency; E1 tests green.
- **Depends on:** E1.

## E2-S2 Parent POM

- **Scope:** turn the root `pom.xml` into a real parent of `main-app` and `app-worker`; manage versions in one place.
- **Acceptance criteria:**
  - One command at the root builds and tests everything.
  - Both Dockerfiles build with the repository root as context, and `compose.yaml` matches.
- **Depends on:** E2-S1.

## E2-S3 Java 25 and Spring Boot upgrade

- **Scope:** Java 25 everywhere; Spring Boot to the version in D15, after checking it works with Spring Modulith.
- **Acceptance criteria:** same Java version in POM, Dockerfiles and README; tests green; application runs in Docker.
- **Depends on:** E2-S2.

## E2-S4 Jackson 3

- **Scope:** replace Jackson 2 usage in code, Kafka configuration and tests.
- **Acceptance criteria:** no direct Jackson 2 databind usage; contract tests unchanged and green.
- **Depends on:** E2-S3.

## E2-S5 Module skeleton

- **Scope:** add Spring Modulith; move all existing code into a transitional `org.mainapp.legacy` module; create modules only when they get code.
- **Acceptance criteria:**
  - `ApplicationModules.verify()` runs as a test and passes.
  - The module documentation can be generated.
- **Depends on:** E2-S3.
