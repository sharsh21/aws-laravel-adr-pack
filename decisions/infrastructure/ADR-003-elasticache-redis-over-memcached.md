# ADR-003: Use ElastiCache Redis Over Memcached

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer
**Project:** [Project name]

---

## Context

Laravel requires an in-memory data store for:
- Application cache (`CACHE_DRIVER`)
- Session storage (`SESSION_DRIVER`)
- Queue management (`QUEUE_CONNECTION` — though SQS is used for production queues)
- Rate limiting and atomic locks (`Cache::lock()`)

We are choosing between ElastiCache Redis and ElastiCache Memcached.

## Decision

We will use **ElastiCache Redis 7** as the shared in-memory store for cache, sessions, and locks.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| ElastiCache Memcached | No persistence, no pub/sub, no atomic operations (needed for `Cache::lock()`), no data structures beyond key-value. Cannot use for sessions safely across deploys. |
| Redis on EC2 (self-managed) | Requires manual failover, backup management, and patching. ElastiCache handles this. |
| DynamoDB for sessions | Higher latency (~5–10ms vs <1ms). More complex Laravel configuration. Costs more for high-frequency session reads. |
| Database (MySQL) for sessions | Works but adds load to the primary database. Not appropriate for high-traffic session reads. |

## Consequences

### Positive
- Single data store handles cache, sessions, locks, and rate limiting — simplifies architecture
- `Cache::lock()` works correctly across multiple ECS tasks (uses Redis `SET NX`)
- Session data survives ECS task restarts (stored externally, not in container)
- Redis data structures (lists, sets, sorted sets) available for future features
- Encryption at rest and in transit supported
- ElastiCache handles patching, backup, and failover

### Negative
- Single point of failure if Redis cluster goes down (cache and sessions lost)
- Adds ~$15–50/month to infrastructure cost vs no Redis
- Redis connection must be available before Laravel boots — affects cold start

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Redis outage breaks sessions | Set `SESSION_DRIVER=cookie` as fallback during Redis maintenance windows; use cookie encryption |
| Memory exhaustion evicts active sessions | Set `maxmemory-policy=volatile-lru`; monitor `FreeableMemory` CloudWatch metric |
| Network latency from private subnet | Deploy ElastiCache in same AZ as primary ECS tasks; use cluster mode with replicas for reads |
