# ADR-010: Run Queue Workers as a Separate ECS Service

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer, DevOps
**Project:** [Project name]

---

## Context

Laravel queue workers need to run continuously alongside the web application. There are two approaches:
1. **Combined container** — run Supervisor inside the web container to manage both NGINX/PHP-FPM and queue workers
2. **Separate ECS service** — run the web app and queue workers as distinct ECS services with different task definitions

## Decision

We will run queue workers as a **separate ECS Fargate service** with its own task definition, distinct from the web application service.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| Supervisor inside the web container | Web and worker share CPU/memory — a job spike starves the web server. Cannot scale workers independently of web instances. A stuck worker can affect web container health checks. |
| Lambda + SQS trigger | Good for short, stateless jobs but has a 15-minute execution limit. Poorly suited for long-running jobs (report generation, file processing). Requires significant refactoring of queue jobs. |
| EC2 instance for workers only | Operational overhead. Cannot scale automatically. Overkill when Fargate handles it. |

## Consequences

### Positive
- Web and worker containers scale independently — traffic spike only adds web instances, not workers
- Worker CPU/memory can be sized differently from the web container (workers often need more memory)
- A crashing worker does not affect web container health checks or ALB routing
- Deployments update web and worker independently — can roll back one without affecting the other
- CloudWatch metrics are separate — easy to identify if lag is a web or worker problem

### Negative
- Two ECS services to monitor, update, and deploy instead of one
- Both services share the same Docker image — a new image triggers two separate rolling deploys
- Slight additional cost for a second Fargate service (minimal — ~$5–15/month for a small worker)

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Deployment order matters (migrations run before workers restart) | CI/CD pipeline: run migrations → update app service → update worker service in sequence |
| Worker count insufficient for job burst | Configure Auto Scaling on the worker service based on SQS `ApproximateNumberOfMessagesVisible` |
| Worker silently stops processing | Set up CloudWatch alarm on SQS queue depth growing without shrinking for > 5 minutes |
