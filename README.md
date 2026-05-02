# Laravel + AWS Architecture Decision Records (ADR) Pack

**19 production-tested ADRs for Laravel applications on AWS.**

Stop re-explaining the same architecture decisions to every client, new hire, or auditor. These are the decisions every Laravel + AWS project makes — documented clearly, with context, trade-offs, and risk mitigations already written.

---

## What's included

19 ADRs across 4 categories:

### Infrastructure (6 ADRs)
| ADR | Decision |
|-----|---------|
| ADR-001 | ECS Fargate vs EC2 |
| ADR-002 | RDS MySQL vs Aurora |
| ADR-003 | ElastiCache Redis vs Memcached |
| ADR-004 | S3 + CloudFront for file storage |
| ADR-005 | Single-region, multi-AZ architecture |
| ADR-006 | Terraform vs CloudFormation |

### Laravel (5 ADRs)
| ADR | Decision |
|-----|---------|
| ADR-007 | SQS vs Redis for queue driver |
| ADR-008 | Amazon SES for transactional email |
| ADR-009 | Sanctum vs Passport for API auth |
| ADR-010 | Separate ECS service for queue workers |
| ADR-011 | Vite vs Laravel Mix for asset bundling |

### Security (4 ADRs)
| ADR | Decision |
|-----|---------|
| ADR-012 | SSM Parameter Store for secrets |
| ADR-013 | Least-privilege IAM roles per ECS task |
| ADR-014 | Compute in private subnets |
| ADR-015 | SSL termination at ALB via ACM |

### CI/CD (4 ADRs)
| ADR | Decision |
|-----|---------|
| ADR-016 | GitHub Actions vs AWS CodePipeline |
| ADR-017 | Amazon ECR as container registry |
| ADR-018 | Rolling deploy with circuit breaker |
| ADR-019 | Multi-stage Docker builds |

---

## How to use

### Option 1 — Copy into your project

```bash
cp -r decisions/ your-laravel-project/docs/decisions/
```

Then open each ADR, update the placeholders (`[Project name]`, `YYYY-MM-DD`), and change any decisions that don't match your project.

### Option 2 — Use in Notion

1. Open any `.md` file
2. Copy the content
3. Paste into a Notion page (auto-formats from markdown)
4. Create a Notion database with ADR Title, Status, Category, and Date properties
5. Link each ADR page into the database

### Option 3 — GitHub Wiki or Docs site

Drop the `decisions/` folder into your repo. The `INDEX.md` provides a linked table of all ADRs.

---

## Each ADR includes

- **Context** — the situation and constraints that forced a decision
- **Decision** — clearly stated in one or two sentences
- **Alternatives Considered** — what else was evaluated and why it was rejected
- **Consequences** — positive outcomes, negative trade-offs
- **Risks & Mitigations** — what can go wrong and how to prevent it

---

## Creating new ADRs

Use `template.md` as your starting point:

```bash
cp template.md decisions/your-category/ADR-020-your-decision.md
```

Follow the numbering sequence and add the new ADR to `decisions/INDEX.md`.

---

## ADR philosophy

An ADR is written **at the time of the decision**, not after. Its value is in capturing *why* — the context that justified the choice at that moment. As the project evolves, ADRs may be superseded (not deleted — mark them `Superseded by ADR-XXX` and create a new one).

---

## License

MIT
