# Getting started

## Prerequisites
Git, Docker with Docker Compose, and (for manual development) suitable Go/Node.js versions per module `go.mod` and `webapp/package.json`.

## Start local backend

```bash
git clone https://github.com/Ishan-Gijavanekar/Task-Management.git
cd Task-Management
docker compose up --build -d
docker compose ps
```

The root Compose stack starts `mongo`, `user-service`, `task-service`, and `api-gateway`. MongoDB is initialized as a single-node replica set `rs0`; it must be healthy before services become ready. Only the API gateway is published to the host by root Compose.

```bash
curl http://localhost:8088/livez
curl http://localhost:8088/readyz
curl http://localhost:8088/openapi.json
```

| Endpoint | Location |
|---|---|
| Public API | `http://localhost:8088/api/v1` |
| Public OpenAPI | `http://localhost:8088/openapi.json` |
| User HTTP inside Compose | `user-service:8080` |
| Task HTTP inside Compose | `task-service:8081` |
| User / task internal gRPC | `50051` / `50052` |

## Start webapp separately

```bash
cd webapp
npm ci
npm run dev
```

Vite conventionally serves `http://localhost:5173`. The repository currently has a starter React page; task workflows are not yet implemented. A running webapp does not imply integrated auth or task UX.

## Day-to-day developer commands

```bash
# From each Go service directory
go test ./...
go test -race ./...

# From gateway-service
make contract
make types-check

# From webapp
npm run lint
npm run build

# From repository root
docker compose logs -f api-gateway
docker compose down
```

For running a Go service directly, copy its `.env.example` and follow its README. Do **not** put production secrets in local documentation, committed config, or shell history.

## Troubleshooting
- 503 on gateway readiness: inspect `docker compose ps`, gateway logs, upstream service logs, and MongoDB health.
- MongoDB selection timeouts: verify replica set initiation and URI; Compose uses `mongodb://mongo:27017/?replicaSet=rs0` within the network.
- 401/403: distinguish missing/expired credentials from workspace permission failures.
- 409 on task mutation: re-fetch current resource `version`; do not silently retry conflicting writes.

See [[Operations-and-Runbooks]] for diagnostic procedure.
