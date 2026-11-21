# Current implementation status

**Baseline:** repository `master` inspected 2026-10-25. These are code-presence observations, **not** runtime, staging, or production acceptance test results. Reassess after each milestone.

| Area | Evidence in repository | Status | Next verification |
|---|---|---|---|
| User API and auth lifecycle | `user-service/internal`, auth routes, tests | Implemented in code | Execute auth lifecycle E2E and email delivery tests |
| Workspace/project/task backend | `task-service/internal`, REST/gRPC contracts, service tests | Implemented in code | Verify workflows, concurrent edits, cross-tenant denial |
| Workspace role policy | `task-service/docs/authorization.md`, policy tests | Implemented in code | Re-run full role/action matrix |
| Public gateway | `gateway-service`, OpenAPI contract, proxy and tests | Implemented in code | Smoke test authenticated and unauthenticated routes |
| Local orchestration | root `docker-compose.yml` | Configured | Start services and verify health endpoints |
| CI quality/security | `.github/workflows/ci.yml` | Configured | Verify latest runs pass; check frontend job gap |
| Web frontend | `webapp/src/App.tsx` is a Vite starter view | Not product-ready | Implement auth, app shell, task flows |
| Notifications/files/realtime | Not established from inspected tree | Planned / not verified | Implement per roadmap after stable core |
| Production deployment and restore | No production IaC/runbook evidence in inspected tree | Not verified | Build staging and exercise rollback/restore |

## Immediate priorities
1. Validate backend end-to-end against a fresh local stack; record any bugs as GitHub issues.
2. Deliver Phase 13 frontend foundation, using the gateway contract.
3. Deliver Phase 14 task management user journeys.
4. Add Phase 15 collaboration/notifications only once core authorization and mutations are stable.
5. Continue security/observability hardening and build deployment/recovery evidence.

## Status definitions
- **Planned:** specified, no verified implementation.
- **In progress:** code exists but acceptance criteria not met.
- **Implemented in code:** feature and tests exist; end-to-end / production proof may remain.
- **Verified:** linked tests and acceptance evidence have passed on a documented revision.
- **Released:** deployed with release notes, owner, monitoring, and rollback procedure.

Do not mark a phase complete from file existence alone. Record linked PRs, test runs, and acceptance evidence.
