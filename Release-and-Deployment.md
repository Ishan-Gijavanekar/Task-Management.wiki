# Release and deployment

## Current vs target
The repository includes service Dockerfiles and a **local** Compose stack. Do **not** assume production Kubernetes/IaC, backups, disaster recovery or canary deployment have been implemented.

## Proposed environments
- **Local:** Docker Compose and separately launched webapp.
- **Staging (to build):** reproducible IaC, non-production secrets, production-like auth, observability, backup and restore testing.
- **Production (to build):** secrets manager, TLS, autoscaling/rollbacks as appropriate, monitored SLOs and support escalation.

## Release checklist
- [ ] Release scope and linked issues finalized
- [ ] All CI and contract checks green at immutable commit SHA
- [ ] Data/index migration and backfill reviewed, verified on staging
- [ ] Secrets/config validated without exposing sensitive values
- [ ] Auth, tenant isolation, task mutation and frontend E2E accepted
- [ ] Dependency failure, graceful shutdown and health probes tested
- [ ] Load/performance checks and capacity risks reviewed
- [ ] Dashboards, alerts and on-call contacts verified
- [ ] Backup restore exercised and RTO/RPO documented
- [ ] Rollback version and command/process documented
- [ ] Release notes and known limitations published
- [ ] Go/no-go approved by named owner

## Release record (copy for each release)
```md
# Release vX.Y.Z — YYYY-MM-DD
Source SHA:
Images/digests:
Environment:
Owner / approver:
Changes / issue links:
Schema and index changes:
Verification evidence (CI, E2E, load):
Metrics baseline / observation window:
Rollback target and procedure:
Known issues / follow-ups:
```

Use [GitHub Releases](https://github.com/Ishan-Gijavanekar/Task-Management/releases) for finalized release notes. Preserve the release record in the repository or issue as a permanent link.
