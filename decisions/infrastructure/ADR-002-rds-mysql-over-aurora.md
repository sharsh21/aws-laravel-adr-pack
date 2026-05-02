# ADR-002: Use RDS MySQL Over Aurora for the Primary Database

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer, CTO
**Project:** [Project name]

---

## Context

We need a managed relational database for the Laravel application. AWS offers several MySQL-compatible options:
- **RDS MySQL** — managed MySQL, straightforward pricing, well-understood behavior
- **Aurora MySQL** — AWS-proprietary engine, claims up to 5× MySQL performance, higher cost
- **Aurora Serverless v2** — scales capacity automatically, pay-per-use

The application is in early-to-mid stage. Peak QPS is estimated at 500–2,000 reads and 100–300 writes. The team is familiar with MySQL but has no Aurora operational experience.

## Decision

We will use **RDS MySQL 8.0 with Multi-AZ** for production and a single-AZ instance for staging.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| Aurora MySQL | ~20–30% higher cost than RDS MySQL for our workload size. Aurora's performance advantages only materialize at high concurrency (>5,000 QPS). Not justified at current scale. |
| Aurora Serverless v2 | Unpredictable billing at consistent load. Minimum ACU capacity means it's not actually cheaper unless traffic is highly variable. |
| RDS PostgreSQL | Team is stronger on MySQL. Laravel Eloquent works equally well with both, but migration tooling and developer familiarity favor MySQL. |
| Self-managed MySQL on EC2 | Operational overhead (backups, patching, failover) not justified when RDS handles it. |

## Consequences

### Positive
- Predictable monthly cost — no surprise ACU charges
- Familiar MySQL 8.0 behavior with no Aurora-specific quirks
- Multi-AZ provides automatic failover in ~60–120 seconds with no data loss
- Automated backups with point-in-time recovery up to 35 days
- Performance Insights available for query analysis
- Deletion protection prevents accidental database drops

### Negative
- Storage autoscaling can only grow, never shrink — requires manual intervention to reduce allocated storage
- Failover takes 60–120 seconds; application must handle connection retries (Laravel does this via `DB_CONNECTION` retry logic)
- No read replica built-in (unlike Aurora's reader endpoint); must add replica manually if read scaling needed

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Failover causes connection errors | Configure `DB_CONNECT_TIMEOUT` and use Laravel's built-in retry on deadlock |
| Storage fills up unexpectedly | Enable RDS Storage Autoscaling with a sane maximum |
| Outgrowing RDS MySQL | Migration path to Aurora MySQL is well-documented and can be done with minimal downtime via a read replica promotion |
