# ADR-012: Use SSM Parameter Store for Application Secrets

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer, DevOps
**Project:** [Project name]

---

## Context

Laravel applications require secrets at runtime: database credentials, API keys, encryption keys, third-party tokens. These must not be stored in source code or plaintext environment variables in the task definition.

Options evaluated:
- **SSM Parameter Store** — AWS managed, SecureString type encrypted with KMS, free tier available
- **AWS Secrets Manager** — AWS managed, supports automatic rotation, higher cost
- **Plaintext environment variables** in ECS task definition — visible in AWS console

## Decision

We will use **SSM Parameter Store with SecureString** for application configuration and secrets. Database passwords use **Secrets Manager** (only for RDS because it supports native rotation).

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| Plaintext ECS environment variables | Secrets visible in AWS Console, CloudTrail, and ECS task definition JSON. Anyone with ECS read access can see all secrets. |
| AWS Secrets Manager for all secrets | $0.40/secret/month × 20+ secrets = $8+/month. Parameter Store SecureString is free (standard tier). Secrets Manager is reserved for secrets that need rotation. |
| HashiCorp Vault | Significant operational overhead for our team size. Requires a Vault cluster. Not justified when SSM covers our needs. |
| Encrypted in S3 | More complex retrieval. No native ECS integration. |

## Consequences

### Positive
- SecureString parameters are encrypted at rest with KMS
- ECS task execution role fetches secrets at container startup — never exposed in task definition JSON
- Audit trail via CloudTrail — every secret access is logged
- Free for standard parameters (up to 10,000; 4KB each)
- Parameter hierarchy (`/app/production/APP_KEY`) allows per-environment secret namespacing
- Can be updated via AWS CLI without redeploying infrastructure

### Negative
- No automatic secret rotation (unlike Secrets Manager) — must rotate manually
- Standard parameters limited to 4KB — large certificates or keys need Secrets Manager or S3
- Fetching many parameters at startup adds ~100–500ms to ECS cold start

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Secret exposed via overly permissive IAM | Scope ECS task execution role to `ssm:GetParameter` on specific parameter ARN paths only (`/appname/production/*`) |
| Forgotten secret rotation | Document rotation schedule in runbook; add a quarterly reminder |
| Parameter fetch fails at startup | ECS container will fail to start and trigger circuit breaker — alerts on unhealthy task count |
