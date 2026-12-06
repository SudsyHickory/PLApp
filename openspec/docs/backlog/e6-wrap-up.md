# E6 Wrap-up

**Goal:** publish the finished modular monolith as `v2.0.0`.
**Depends on:** E5.

Stories are refined before the epic starts.

| Story | Description |
|---|---|
| E6-S1 Push module | All STOMP delivery in one thin module |
| E6-S2 Remove legacy | Delete the transitional module and leftover tables (Flyway `V7+`) and unused endpoints |
| E6-S3 Architecture checks | Full `modules.verify()` and ArchUnit rules |
| E6-S4 README | Describe the real design and add an "Evolution" section; correct claims about health checks, write-behind and tie-breaking |
| E6-S5 Release | `v2.0.0` with release notes comparing it to `v1.0.0` |
