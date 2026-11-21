# Contributing and architecture decisions

## Contribution workflow
1. Open or link a GitHub Issue, including scope, acceptance criteria and owner.
2. Branch from `master` using `feature/<issue>-short-name` or `fix/<issue>-short-name`.
3. Commit code plus tests, API contract updates, schema/index notes, and wiki updates.
4. Run service quality commands and relevant integration tests.
5. Open PR referencing `Closes #N` only when it fully completes that issue.
6. Ask for review, resolve comments, ensure CI passes; merge per team policy.
7. Update issue/Project status and attach evidence; update release notes if applicable.

## PR template
```md
## Summary and issue
## User-visible behavior
## Domain / auth / privacy impact
## API/schema changes, migration and rollback
## Tests run with evidence
## Monitoring / operational impact
## Documentation changed
## Screenshots (if UI)
```

## ADR template
```md
# ADR-0001 — Title
Date: YYYY-MM-DD
Status: Proposed | Accepted | Superseded
Owners:
Context and problem:
Decision:
Alternatives considered:
Consequences and risks:
Rollout / rollback:
Related issues / PRs:
```

## Wiki governance
| Document | Update when | Review cadence |
|---|---|---|
| Architecture/service catalog | service topology or ownership changes | Every release |
| API and contracts | every external/internal API change | Every PR affecting API |
| Data/authorization | schema, policy or migration changes | Every PR affecting schema/security |
| Roadmap/status | milestone moves or acceptance evidence changes | Weekly while actively developing |
| Operations/runbooks | incident learning or deployment change | Quarterly and after incidents |
| Release docs | every staging/prod release | Every release |

## Decisions needing explicit owners
- Broker / Redis selection and operations model.
- Service identity / internal authorization approach.
- File storage/scan service and retention policy.
- Deployment hosting/IaC, uptime goals, backup and recovery objectives.

Log accepted decisions in the repo under `docs/adr/` or in a dedicated wiki page index, with immutable PR/commit links.
