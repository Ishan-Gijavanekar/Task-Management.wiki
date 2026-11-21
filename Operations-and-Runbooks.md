# Operations and runbooks

**Scope:** local diagnostics are actionable today; production recovery procedures require environment-specific approvals, account details and verified backup tooling before use.

## Incident triage sequence
1. Record environment, UTC time, affected endpoints, incident commander and request IDs.
2. Assess user impact, HTTP 5xx/4xx rate, latency, auth vs authorization errors.
3. Inspect gateway, user, task and MongoDB dependencies.
4. Check recent deployments/config changes before considering rollback.
5. Mitigate safely, communicate changes and preserve diagnostics without secrets.
6. Create incident review issue with root cause, detection gap and tracked actions.

## Local checks
```bash
docker compose ps
docker compose logs --tail=200 api-gateway
docker compose logs --tail=200 user-service
docker compose logs --tail=200 task-service
docker compose logs --tail=200 mongo
curl -i http://localhost:8088/livez
curl -i http://localhost:8088/readyz
curl -i http://localhost:8088/openapi.json
```

## Symptom guide
| Symptom | First checks | Safe initial response |
|---|---|---|
| Gateway 503/unready | Upstream logs, `readyz`, Mongo health | Restore dependency; avoid bypassing health check |
| Mongo transaction failures | `rs0` status and connection URI | Re-establish healthy replica-set connectivity |
| Authentication 401 | Token expiry, issuer/active key, cookie config | Reauthenticate; check key/config consistency |
| Workspace 403 | Membership/role/suspension and project visibility | Fix actual policy/membership; never bypass authorization |
| Update 409 | Task `version`, concurrent writes, idempotency key | Reload, compare state, resubmit intentionally |
| CI contract fails | OpenAPI delta and TS generation | Restore compatibility or approved versioning change |
| Slow task listing | Filter pattern, indexes, Mongo query execution | Investigate query plan before index changes |

## Future production runbooks (create and exercise)
- Database restore and point-in-time recovery; named operator, backup location, verified restore procedure, RTO/RPO.
- Revoke/rotate compromised JWT keys and sessions.
- Roll back service with schema compatibility check.
- Recover notification queue and DLQ without duplicates.
- Investigate rate-limit abuse, high error rate, saturation, trace gaps.

**Never use `docker compose down -v` during normal troubleshooting:** it can delete persisted local MongoDB data. Never copy real tokens, passwords or personally identifying payloads into public issues.
