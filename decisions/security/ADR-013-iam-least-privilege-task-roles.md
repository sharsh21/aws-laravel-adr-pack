# ADR-013: Use Separate Least-Privilege IAM Roles per ECS Task

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer, DevOps
**Project:** [Project name]

---

## Context

ECS tasks require IAM permissions to call AWS services (S3, SQS, SES, SSM). There are two approaches:
1. Attach a broad IAM role shared across all services
2. Create a separate, scoped IAM role per ECS task type

Additionally, ECS has two role types:
- **Task Execution Role** — used by ECS agent to pull images and write logs
- **Task Role** — used by the application code at runtime

## Decision

We will create **separate IAM Task Roles** for the web app and worker services, each granting only the permissions that service actually uses. The Task Execution Role is shared but scoped to specific SSM paths and log groups.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| One broad IAM role for all ECS tasks | Violates least privilege. A compromised container gets access to all AWS resources the role covers. If the worker gets RCE'd, it should not be able to access admin-level APIs. |
| EC2 instance role (shared by all containers on host) | Fargate has no EC2 host role concept — each task gets its own role. Even if it did, sharing roles across tasks is a blast radius concern. |
| Access keys in environment variables | Keys can leak via logs, error messages, or environment inspection. IAM roles eliminate the need for long-lived credentials entirely. |

## Consequences

### Positive
- Compromised container has a limited blast radius — it can only access what its role permits
- No long-lived access keys to rotate, leak, or manage
- CloudTrail logs show which task assumed which role and what it accessed
- IAM policy changes are auditable and reviewable in code (Terraform)
- AWS credential rotation happens automatically (STS tokens expire every hour)

### Negative
- More IAM resources to maintain (2 task roles + 1 execution role vs. 1 shared role)
- Easy to accidentally forget a permission during initial setup — causes runtime errors
- Policy debugging requires checking both the task role and execution role

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Over-permissive policies due to laziness | Review IAM policies in Terraform PRs; use AWS IAM Access Analyzer to detect unused permissions |
| Task role grants `*` on resources | Never use wildcard resources in task role policies except for SQS (where queue URL is dynamic) |
| Missing permission discovered in production | Use IAM Access Analyzer with CloudTrail to generate least-privilege policies from actual usage |

## Policy Summary

**Web App Task Role allows:**
- `s3:PutObject`, `s3:GetObject`, `s3:DeleteObject` on app bucket only
- `sqs:SendMessage` on app queue only
- `ses:SendEmail`, `ses:SendRawEmail`
- `logs:CreateLogStream`, `logs:PutLogEvents`

**Worker Task Role allows:**
- All of the above
- `sqs:ReceiveMessage`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes`
