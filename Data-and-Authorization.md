# Data and authorization

## Storage
Root Compose uses MongoDB 7 single-node replica set with separate logical databases `users` and `tasks`. Task mutation code uses transactions to record state, immutable activity, and idempotency results consistently. In production, index provisioning must be treated as a deployment step, not a potentially blocking startup side effect.

## Main task-service domain
- Workspaces, workspace memberships, invitations and audit records.
- Projects and workspace-scoped tasks.
- Task properties, ordering, dependencies and version-based concurrent editing.
- Activity and idempotency records.

The **code** in `internal/domain` and `internal/repository` is authoritative for exact collection names and shapes. See [task-service README](https://github.com/Ishan-Gijavanekar/Task-Management/blob/master/task-service/README.md).

## Workspace permissions — documented policy

| Action | Owner | Admin | Member | Viewer |
|---|:---:|:---:|:---:|:---:|
| Read workspace / visible projects | ✓ | ✓ | ✓ | ✓ |
| Update workspace | ✓ | ✓ | – | – |
| Archive workspace / transfer ownership | ✓ | – | – | – |
| Create/update/archive projects | ✓ | ✓ | – | – |
| Read members | ✓ | ✓ | ✓ | ✓ |
| Invite / manage members | ✓ | ✓* | – | – |
| Read audit log | ✓ | ✓ | – | – |
| Read tasks | ✓ | ✓ | ✓ | ✓ |
| Create/change tasks | ✓ | ✓ | ✓ | – |

*Admins cannot change the owner, grant the owner role or transfer ownership.* Private projects are limited to owners/admins. Suspended/removed users have no access. Always refer to [policy source](https://github.com/Ishan-Gijavanekar/Task-Management/blob/master/task-service/docs/authorization.md) for changes.

## Change controls
- Require a role/action table test and cross-workspace negative test for every authorization change.
- Keep audit attribution after member removal.
- Record schema revision, indexes, backfill, rollback steps and test evidence.
- Treat soft deletes/retention and PII scrubbing as explicit product/security decisions.
