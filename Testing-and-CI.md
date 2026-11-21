# Testing and CI

## Existing workflow
[`.github/workflows/ci.yml`](https://github.com/Ishan-Gijavanekar/Task-Management/blob/master/.github/workflows/ci.yml) contains jobs for gateway, task, user quality, and security. It runs Go formatting, vet, race tests, contract/type checks, MongoDB integration for user service, vulnerability and secret scanning, Docker builds and image scans.

**Gap:** the inspected workflow does **not** currently define a frontend `npm ci`, lint, build or E2E job. Add this as part of Phase 13.

## Local validation
```bash
# In each Go service
 gofmt -l .
 go vet ./...
 go test -race ./...

# In user-service
make quality
make test-cover

# In gateway-service
make contract
make types-check

# In webapp
npm ci
npm run lint
npm run build
```

## Verification matrix
| Change | Required verification |
|---|---|
| Authentication | token rotation/reuse, verification, reset, expiry, logout, forbidden paths |
| Task mutation | CRUD, 409 conflicts, version, idempotency, stale actor, retry |
| Workspace membership | role/action matrix, removed/suspended member and cross-tenant access |
| Public API | OpenAPI compatibility, generated TS types, error envelope |
| Frontend | unit/component, accessibility, E2E auth & complete task workflow |
| Deployment | startup/readiness, graceful shutdown, upgrade, rollback, restore |

## Pull request gate
No merge without green required checks, migration review, relevant documentation, and at least one appropriate reviewer where the team requires review. For test flakes, retain a reproducer and issue; do not mask failures silently.
