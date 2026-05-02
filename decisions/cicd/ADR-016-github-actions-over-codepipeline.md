# ADR-016: Use GitHub Actions Instead of AWS CodePipeline for CI/CD

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer, DevOps
**Project:** [Project name]

---

## Context

We need a CI/CD pipeline that:
- Runs tests on every pull request
- Builds a Docker image and pushes to ECR on merge to main
- Deploys to ECS with zero downtime
- Notifies the team of success or failure

Primary candidates: GitHub Actions and AWS CodePipeline + CodeBuild.

## Decision

We will use **GitHub Actions** for both CI (test runner) and CD (build + deploy to ECS).

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| AWS CodePipeline + CodeBuild | Tightly coupled to AWS console. Pipeline definition in YAML or CloudFormation is verbose. Harder to run locally. Community-maintained actions are richer than CodeBuild buildspecs. Switching VCS (e.g., GitLab) would require full pipeline rewrite. |
| GitLab CI | We use GitHub for source control. Adds an unnecessary second platform. |
| CircleCI / Buildkite | Additional SaaS vendor to manage and pay for. GitHub Actions is included in the GitHub plan we already use. |
| Jenkins | Requires infrastructure to run and maintain. Significant operational overhead for a small team. |

## Consequences

### Positive
- Workflow files live in the repo alongside code — reviewed in PRs, versioned in git
- GitHub Actions marketplace has battle-tested actions for ECR login, ECS deploy, and AWS credential management
- Free for public repos; private repos get 2,000 minutes/month on free plan
- Runs tests on every PR without additional configuration
- Secrets stored in GitHub — no need to manage a separate secrets system for CI
- Easy to run workflow steps locally with `act` (local GitHub Actions runner)

### Negative
- GitHub Actions runners are GitHub's infrastructure — a GitHub outage blocks deployments
- Pipeline definition is in `.github/workflows/` — not visible in AWS console alongside other AWS resources
- IAM credentials must be stored in GitHub Secrets (use OIDC to avoid long-lived keys)

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Long-lived AWS credentials in GitHub Secrets | Use GitHub OIDC + IAM Identity Provider to generate short-lived tokens — no access keys stored |
| GitHub outage blocks production deploy | Maintain `scripts/deploy.sh` as a manual fallback for emergency deploys |
| Workflow file accidentally deleted | Branch protection rules require PR review; workflow files are tracked in git history |
