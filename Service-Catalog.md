# Service catalog

| Service | Source | Runtime contract | Dependencies | Code owner |
|---|---|---|---|---|
| User | [user-service](https://github.com/Ishan-Gijavanekar/Task-Management/tree/master/user-service) | Fiber REST, gRPC | MongoDB | **Assign** |
| Task | [task-service](https://github.com/Ishan-Gijavanekar/Task-Management/tree/master/task-service) | REST, `task.v1.TaskService`, `task.v1.WorkspaceService` | MongoDB replica set, user-issued JWT | **Assign** |
| Gateway | [gateway-service](https://github.com/Ishan-Gijavanekar/Task-Management/tree/master/gateway-service) | Public HTTP `/api/v1` | User and task HTTP upstreams | **Assign** |
| Web | [webapp](https://github.com/Ishan-Gijavanekar/Task-Management/tree/master/webapp) | React/Vite | Public gateway (when integrated) | **Assign** |

## Internal package conventions
Go services use `cmd/server`, `api`, `internal/domain`, `internal/service`, `internal/repository`, `internal/transport`, `internal/config`, plus tests. Place domain rules and workspace authorization at the service boundary, not only in HTTP middleware.

## Service change checklist
1. Define expected behavior and failure modes; link an issue.
2. Modify domain and service layers, with tests.
3. Update REST / proto contracts and compatibility checks.
4. Include any DB indexes, backfill and rollback notes.
5. Confirm readiness, logs, metrics and trace propagation.
6. Update this service catalog, [[API-and-Contracts]], and release notes.

## Ownership rule
Replace **Assign** with GitHub handles before production. Each service must have a primary owner and a backup, on-call escalation, known SLOs, and a last-reviewed date. Do not guess these from commit authorship.
