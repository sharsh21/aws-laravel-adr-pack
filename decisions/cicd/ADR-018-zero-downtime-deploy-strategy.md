# ADR-018: Use ECS Rolling Deploy with Circuit Breaker for Zero-Downtime Deployments

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer, DevOps
**Project:** [Project name]

---

## Context

Deploying new versions of the application must not cause downtime. ECS supports several deployment strategies:
- **Rolling update** — gradually replaces old tasks with new ones
- **Blue/Green (CodeDeploy)** — runs old and new version simultaneously, shifts traffic via weighted ALB rules
- **Canary** — sends a small % of traffic to new version first

We also need automatic rollback if a deployment goes wrong.

## Decision

We will use **ECS Rolling Update** deployment with the **ECS Deployment Circuit Breaker** enabled (which triggers automatic rollback on failure). Database migrations run as a one-off ECS task before the rolling deploy begins.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| Blue/Green via AWS CodeDeploy | Requires CodeDeploy integration, additional IAM roles, and a separate CodeDeploy deployment group. Doubles the running tasks during deployment (cost). The complexity is not justified for our traffic level. |
| Canary deployment | Requires traffic splitting at ALB level and monitoring to determine when to shift 100%. Significant tooling overhead. Appropriate for high-traffic consumer apps, not our current stage. |
| Recreate (stop all, start new) | Causes downtime. Unacceptable. |

## Consequences

### Positive
- ECS handles the rolling replace automatically — no custom orchestration
- ALB health checks ensure traffic only goes to healthy new tasks before old ones are stopped
- Circuit breaker auto-rolls back if new tasks fail health checks — zero manual intervention
- Migration task runs before deploy — if migration fails, deploy is aborted before any app code changes
- No additional cost vs. normal operation (unlike Blue/Green which doubles running tasks)

### Negative
- During a rolling deploy, both old and new versions run simultaneously for a few minutes — migrations must be backward-compatible (additive only; no destructive column changes)
- Rollback only reverts ECS to the previous task definition — does not auto-rollback database migrations
- Rolling deploy is slower than Recreate for large fleets (not a concern at our scale)

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Breaking migration runs alongside old code | Follow expand-contract pattern: add columns in one deploy, remove old ones in a later deploy |
| Circuit breaker triggers false rollback | Tune health check thresholds and startup grace periods; ensure `/health` endpoint is fast and not DB-dependent |
| Migration partially applied when deploy fails | Write idempotent migrations; use transactions in migrations where possible |

## Deployment Order (enforced in CI/CD pipeline)

1. Build and push Docker image to ECR
2. Run migration as one-off ECS task → fail pipeline if exit code ≠ 0
3. Update App ECS service task definition → wait for stability
4. Update Worker ECS service task definition → wait for stability
