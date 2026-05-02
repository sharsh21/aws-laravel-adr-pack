# ADR-005: Deploy Single-Region, Multi-AZ Instead of Multi-Region

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer, CTO
**Project:** [Project name]

---

## Context

We are designing the initial production AWS architecture. A key decision is whether to distribute the application across multiple AWS regions (e.g., us-east-1 + eu-west-1) or deploy in a single region with high availability across multiple Availability Zones.

Multi-region provides higher resilience against full region outages (which are rare but do occur). However, it introduces significant complexity in data synchronization, routing, and operational overhead.

The application SLA target is 99.9% uptime (8.7 hours downtime/year). Our users are primarily in [region, e.g. North America].

## Decision

We will deploy in a **single AWS region** (`us-east-1`) spread across **2 Availability Zones** with Multi-AZ RDS and cross-AZ ECS task distribution.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| Multi-region active-active | Requires cross-region database replication with conflict resolution. Latency of writes to multiple regions. Significantly higher cost and engineering complexity. Not justified by current SLA requirement. |
| Multi-region active-passive | Standby region adds cost even when idle. Failover involves DNS propagation delays and data lag. Adds complexity without value at current stage. |
| Single AZ | No resilience against AZ outage (happens several times per year on AWS). Unacceptable for production. |

## Consequences

### Positive
- Significantly simpler architecture — no cross-region data replication
- Single region = no cross-region data transfer costs
- ECS tasks in 2 AZs survive an AZ outage with no manual intervention
- RDS Multi-AZ provides automatic failover (~60–120s) within the region
- Meets 99.9% uptime SLA (AWS single-region uptime has historically exceeded 99.95%)
- Can expand to multi-region later without restructuring the single-region architecture

### Negative
- A full region outage (rare — AWS has had ~2 in 10 years) would take the application offline
- Users distant from `us-east-1` experience higher latency for API calls (CloudFront mitigates this for static assets)

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Full region outage | Implement database snapshots to S3 (cross-region copy enabled). Document a runbook to restore in a secondary region within 4 hours. |
| AZ outage affects ECS capacity | Ensure Auto Scaling min count is distributed across both AZs in the ECS service `placement_constraints` |
| RDS failover causes brief downtime | Application must handle connection retries; set `DB_CONNECT_TIMEOUT=5` |
