# API and contracts

## Source of truth
- [Public gateway OpenAPI (`gateway-service/api/openapi.json`)](https://github.com/Ishan-Gijavanekar/Task-Management/blob/master/gateway-service/api/openapi.json)
- [Gateway API policy](https://github.com/Ishan-Gijavanekar/Task-Management/blob/master/gateway-service/docs/api-policy.md)
- [Generated TypeScript API models](https://github.com/Ishan-Gijavanekar/Task-Management/blob/master/gateway-service/api/generated.ts)
- [Task `.proto` contracts](https://github.com/Ishan-Gijavanekar/Task-Management/tree/master/task-service/api/proto/task/v1)
- [User auth `.proto` contract](https://github.com/Ishan-Gijavanekar/Task-Management/blob/master/user-service/api/proto/auth/auth.proto)

Use the **OpenAPI file to determine the exact current REST routes, fields and responses**; do not treat examples in this wiki as a complete API spec.

## Known auth routes
`POST /api/v1/auth/register`, `/login`, `/refresh`, `/logout`, `/forgot-password`, `/reset-password`, `/verify-email`, `/resend-verification` (from user-service README).

## Known task behavior
- Create a workspace via `POST /api/v1/workspaces` to become owner.
- Task lists use opaque cursor pagination with stable `(position, _id)` ordering.
- Mutations support `Idempotency-Key`; version-sensitive changes require the current resource `version`.
- Stale `version` returns HTTP `409` or gRPC `ABORTED`.
- Workspace data is filtered by actor membership and domain authorization.

## Compatibility workflow

```bash
cd gateway-service
make contract
make generate
make types-check
```

`make contract` compares to `api/compatibility-baseline.json`, rejecting specified breaking changes. Generated frontend types must remain synchronized. Require an approved version/migration plan before changing public contracts incompatibly.

## Client rules
1. Send authentication only as documented by the gateway contract; browser refresh credentials use secure cookies where configured.
2. Generate fresh idempotency keys for logically new mutations; reuse only on retries of the same operation.
3. Preserve opaque cursors; do not parse them.
4. For concurrency `409`, refetch and explicitly reconcile edits.
5. Store and log request IDs for support; never log tokens.
