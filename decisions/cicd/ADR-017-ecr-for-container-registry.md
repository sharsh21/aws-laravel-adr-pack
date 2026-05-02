# ADR-017: Use Amazon ECR as the Container Registry

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer, DevOps
**Project:** [Project name]

---

## Context

Docker images built in CI/CD need to be stored in a registry accessible to ECS Fargate. Options include AWS ECR, Docker Hub, GitHub Container Registry, and self-hosted registries.

## Decision

We will use **Amazon ECR (Elastic Container Registry)** as the Docker image registry.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| Docker Hub | Rate limits on image pulls (100 pulls/6h unauthenticated, 200 authenticated on free plan). ECS pulling from Docker Hub counts against these limits. Requires credentials in ECS. |
| GitHub Container Registry (ghcr.io) | Works, but adds GitHub credentials to ECS task execution role. Another authentication system to manage alongside AWS IAM. |
| Self-hosted registry | Operational overhead. Requires HA setup. Not worth it when ECR is managed. |

## Consequences

### Positive
- ECS pulls from ECR using the Task Execution IAM role — no credentials needed in the container or ECS config
- No rate limits for pulls within the same AWS account
- Image scanning on push detects known CVEs automatically
- ECR lifecycle policies automatically delete old images (keep last 10)
- Data transfer from ECR to ECS in the same region is free
- Private by default — images cannot be pulled without IAM authorization

### Negative
- $0.10/GB/month storage cost (a typical Laravel image is 200–400MB — negligible)
- ECR images are region-specific — multi-region deployments need cross-region replication configured
- Must log in to ECR before pushing (`aws ecr get-login-password | docker login`)

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Old images accumulate and cost money | ECR lifecycle policy: keep only last 10 images by count |
| Image with critical CVE deployed to production | Enable ECR scan on push; add a CI step to fail the pipeline if HIGH/CRITICAL CVEs are found |
| ECR unavailable during deploy | ECS caches the last pulled image on Fargate — running tasks are unaffected; new task starts may fail |
