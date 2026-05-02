# ADR-006: Use Terraform for Infrastructure as Code Instead of CloudFormation

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer, DevOps
**Project:** [Project name]

---

## Context

We need an Infrastructure as Code (IaC) tool to provision and manage AWS resources reproducibly. The primary candidates are:
- **Terraform** — HashiCorp open-source IaC, provider-agnostic, HCL syntax
- **AWS CloudFormation** — AWS-native, JSON/YAML, no external tooling required
- **AWS CDK** — CloudFormation under the hood, written in TypeScript/Python

The team has prior experience with Terraform. We may add non-AWS services (e.g., Cloudflare, Datadog) in the future.

## Decision

We will use **Terraform** with an S3 backend for state and DynamoDB for state locking.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| AWS CloudFormation | AWS-only. Verbose YAML/JSON syntax. Rollback behavior on failure can leave stacks in inconsistent states. No easy way to manage non-AWS resources. |
| AWS CDK | Generates CloudFormation under the hood — inherits CF limitations. Requires a full TypeScript/Python runtime to run infrastructure changes. |
| Pulumi | Smaller community and ecosystem than Terraform. Less documentation and fewer examples available. |

## Consequences

### Positive
- Single tool manages AWS + potential future providers (Cloudflare DNS, Datadog monitors, etc.)
- `terraform plan` shows exact diff before any change — safer than CF change sets
- Mature module ecosystem (Terraform Registry) with well-maintained community modules
- HCL is readable and concise compared to CloudFormation YAML
- State stored in S3 — auditable, versioned, and recoverable
- DynamoDB state locking prevents concurrent modifications

### Negative
- Terraform state can drift if resources are modified outside Terraform (requires `terraform import` or `terraform refresh`)
- Requires Terraform CLI to be installed and configured in CI/CD
- HashiCorp changed license to BSL 1.1 in 2023 — OpenTofu is a drop-in fork if licensing becomes a concern
- Does not have native AWS rollback on failure (unlike CloudFormation)

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| State file corruption | S3 versioning enabled on state bucket; restore from previous version if needed |
| License concern with BSL | OpenTofu is a compatible fork maintained by the Linux Foundation — migration is a drop-in replacement |
| Drift from manual console changes | Enforce IaC-only policy via IAM: restrict console access to read-only for production resources |
| Accidental `terraform destroy` | Enable `prevent_destroy = true` on critical resources (RDS, S3 buckets, ECS cluster) |
