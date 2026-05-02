# ADR-014: Place All Compute and Data Resources in Private Subnets

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer, DevOps
**Project:** [Project name]

---

## Context

AWS VPC allows resources to be placed in public subnets (internet-routable) or private subnets (no direct internet access, outbound via NAT Gateway). We need to decide the network placement of ECS tasks, RDS, ElastiCache, and other resources.

## Decision

All compute (ECS Fargate tasks) and data resources (RDS, ElastiCache) will be placed in **private subnets**. Only the ALB will be in public subnets. Outbound internet access from private subnets goes through a NAT Gateway.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| All resources in public subnets | ECS tasks and databases become directly internet-addressable. Even with security groups, this is unnecessary attack surface. Any misconfigured security group could expose the database. |
| No NAT Gateway (fully isolated) | ECS tasks cannot pull Docker images, call AWS APIs, or send SES emails without internet access. Results in broken application behavior. Use VPC endpoints to reduce NAT traffic. |
| VPN-only access with no NAT | Too restrictive for a SaaS application that needs outbound webhooks, third-party API calls, etc. |

## Consequences

### Positive
- ECS tasks and databases are not reachable from the internet directly — reduces attack surface significantly
- RDS and ElastiCache have no path to the internet — cannot be directly targeted
- Security group rules are simpler: ALB SG allows 0.0.0.0/0; App SG allows only ALB SG
- Meets common compliance baselines (SOC 2, HIPAA networking controls)

### Negative
- NAT Gateway costs ~$32/month + $0.045/GB processed — significant cost for data-heavy workloads
- Adds one network hop for outbound traffic (private → NAT → internet)
- VPC endpoints must be created for S3 and DynamoDB to avoid routing S3 traffic through NAT

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| NAT Gateway becomes cost driver | Add VPC Gateway Endpoints for S3 and DynamoDB (free); add Interface Endpoints for ECR if image pulls are frequent |
| Security group misconfiguration exposes RDS | RDS SG only allows inbound from App SG (not 0.0.0.0/0); enforced in Terraform |
| ECS tasks cannot reach internet in emergency | NAT Gateway is highly available; if it fails, ECS tasks continue processing in-memory but lose outbound connectivity |
