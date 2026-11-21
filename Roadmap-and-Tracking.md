# Roadmap and execution tracking

**Source:** uploaded `PROJECT_IMPLEMENTATION_PLAN.md` (Phases 9–18). Progress here is an initial **assessment**, not a claim of completed user acceptance or deployed production systems.

| Phase | Scope | Initial state | Release evidence needed |
|---|---|---|---|
| 1–8 | Original user-service foundation | Historical baseline in supplied plan | Preserve original completion artifacts |
| 9 | Auth hardening, token lifecycle, readiness, CI | Substantial code present; verify | Auth E2E, security and CI run |
| 10 | Task service, ordering, pagination, transactions | Substantial code present; verify | Tenant and conflict tests |
| 11 | Workspaces, projects, roles, invitations | Substantial code present; verify | Role/action test matrix |
| 12 | API gateway, OpenAPI, compatibility | Substantial code present; verify | Gateway smoke and contract run |
| 13 | Web app foundation/auth UI | Starter only | Integrated auth E2E |
| 14 | Task web UX | Not demonstrated | Complete task workflow E2E |
| 15 | Comments, files, durable notifications | Planned / not verified | Async delivery/replay tests |
| 16 | Production security & observability | Partial security/telemetry code; gate open | Threat model, SLO dashboards, scans |
| 17 | Deployment, backups, restore, resilience | Local Compose; production not verified | Staging, rollback and restore proof |
| 18 | Release qualification and launch | Not verified | Signed release checklist |

## Suggested GitHub Project fields
**Status:** Backlog · Ready · In progress · In review · Blocked · Done.
**Phase:** Phase 9–18. **Area:** user · task · gateway · frontend · infra · docs.
**Priority:** P0 · P1 · P2 · P3. **Owner:** GitHub handle.
**Target release:** milestone/version. **Risk:** low · medium · high.

## Seed issues (proposals; not yet created)
| Priority | Title | Phase |
|---|---|---|
| P0 | Validate full local backend smoke test | 9–12 |
| P0 | Implement frontend auth and routing | 13 |
| P0 | Implement workspaces, projects and task UI | 14 |
| P1 | Add frontend E2E and CI workflow | 13–14 |
| P1 | Harden event delivery and notifications | 15 |
| P1 | Record threat model, metrics and alerting SLOs | 16 |
| P1 | Establish staging IaC and backup/restore drills | 17 |
| P2 | Release qualification, load test and launch checklist | 18 |

## Issue template
```md
## Goal / user value
## Scope and exclusions
## Contract or UX changes
## Security / authorization considerations
## Data, migration and rollback
## Acceptance criteria
- [ ] Acceptance test demonstrably passes
- [ ] Tests and docs updated
- [ ] Monitoring/diagnostic evidence recorded
## Dependencies / links
## Owner / milestone / risk
```

## Tracking rules
- Every issue must have an owner and testable acceptance criteria before **In progress**.
- Every PR links an issue and updates docs/contracts as needed.
- A phase is **Verified** only with test evidence and acceptance signoff.
- A phase is **Released** only with build SHA, deployment evidence and rollback instructions.
- Review this page at least once per milestone; GitHub Issues/Projects should remain the live task ledger.
