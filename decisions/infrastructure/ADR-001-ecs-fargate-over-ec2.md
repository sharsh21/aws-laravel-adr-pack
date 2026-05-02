# ADR-001: Use ECS Fargate Instead of EC2 for Application Hosting

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer, DevOps
**Project:** [Project name]

---

## Context

We need to host a containerized Laravel application on AWS. The two primary compute options are:
- **EC2** — virtual machines we provision, patch, and manage
- **ECS Fargate** — serverless containers where AWS manages the underlying infrastructure

The team has limited dedicated DevOps capacity. The application workload is variable, with traffic spikes at certain times of day. We want to avoid operational overhead that doesn't contribute to product development.

## Decision

We will use **ECS Fargate** to run all application containers (web, queue worker, scheduler).

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| EC2 Auto Scaling Group | Requires OS patching, AMI management, SSH key rotation, and manual capacity planning. Overhead not justified for our team size. |
| Kubernetes (EKS) | Powerful but operationally complex. Overkill for a single Laravel application without a dedicated platform team. |
| Elastic Beanstalk | Limited control over networking, IAM, and deployment strategy. Hard to reproduce environment exactly. |
| App Runner | Simpler than Fargate but less control over VPC networking, security groups, and scaling behavior. |

## Consequences

### Positive
- No EC2 instances to patch, reboot, or manage
- Pay only for actual container run time (CPU + memory per second)
- Scales horizontally in ~30 seconds with no pre-warming
- Each task runs in an isolated network namespace — no shared kernel risk
- Deployment rollback is built-in via ECS deployment circuit breaker
- Works natively with ECR, CloudWatch Logs, IAM task roles, and ALB

### Negative
- Slightly higher per-unit cost than equivalent EC2 Reserved Instances for sustained, predictable workloads
- Cold start latency (~10–30s) when scaling from zero — acceptable for our use case
- Cannot SSH into containers directly; debugging requires CloudWatch Logs or ECS Exec

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Cold starts during traffic spikes | Keep minimum desired count ≥ 1 at all times; use ALB slow-start |
| Cost unpredictability at scale | Set Auto Scaling max capacity; configure AWS Budgets alert |
| Debugging production issues without SSH | Enable ECS Exec for authorized engineers; ensure all errors log to CloudWatch |
