# Architecture

## Deployed locally (repository composition)

```mermaid
flowchart TD
    B[Browser or API consumer] --> G[API Gateway :8088]
    G --> U[User Service HTTP :8080]
    G --> T[Task Service HTTP :8081]
    U --> M[(MongoDB replica set)]
    T --> M
    UI[React/Vite webapp - separate local dev process] --> G
    U -. Internal gRPC :50051 .- T
```

**Important:** gRPC servers/contracts are present, but do not assume the public gateway routes through gRPC: the root Compose file explicitly configures upstream HTTP URLs. Browser frontend is not included in root Compose.

## Responsibilities
- **Gateway:** public `/api/v1` origin, credential validation, routing, normalized errors, request limits, tracing context, OpenAPI publication; no authoritative domain business rules.
- **User service:** user accounts, JWT identity, access/refresh, reset/verification lifecycle, session management, MongoDB persistence.
- **Task service:** workspace/project membership, invitations, tasks, ordering, optimistic concurrency, activity/audit, authorization and MongoDB transactions.
- **Webapp:** TypeScript React client; currently scaffold rather than task UX.

## Request boundaries
1. Browser sends request to gateway.
2. Gateway authenticates/rate-limits and forwards an HTTP request to the owning service.
3. Owning service **independently** enforces actor, workspace scope, and allowed operation.
4. Service reads/writes MongoDB and returns stable error/status semantics.
5. Trace and request IDs should be carried across boundaries.

## Architectural rules
- Keep separate service ownership; avoid direct writes into another service's domain collections.
- Database replica set is required for task transaction behavior even in local development.
- Version contracts (`/api/v1`, protobuf `v1`) and check compatibility in CI.
- Preserve an ADR for any new deployable, broker, Redis usage, database change, or auth change.

## Target, not current
The uploaded roadmap additionally proposes CDN/WAF/TLS, durable broker/Redis, notification worker, file object storage, OpenTelemetry dashboards, staged infrastructure, and production resilience. See [[Roadmap-and-Tracking]]; these must not be represented as already deployed.
