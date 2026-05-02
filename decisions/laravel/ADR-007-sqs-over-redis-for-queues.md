# ADR-007: Use SQS Instead of Redis for Laravel Queue Driver

**Date:** YYYY-MM-DD
**Status:** Accepted
**Deciders:** Lead Engineer
**Project:** [Project name]

---

## Context

Laravel supports multiple queue drivers. We already use ElastiCache Redis for caching and sessions. The question is whether to reuse Redis as the queue driver or use Amazon SQS.

Queue requirements:
- Process background jobs (emails, notifications, report generation)
- Handle occasional bursts without losing jobs
- Survive application restarts and deployments without job loss
- At-least-once delivery guarantee

## Decision

We will use **Amazon SQS** as the queue driver (`QUEUE_CONNECTION=sqs`) for all production queues.

## Alternatives Considered

| Option | Why rejected |
|--------|-------------|
| Redis queue driver | Redis queues are not durable by default — an unexpected Redis restart or eviction can cause job loss. Redis is also a single point of failure for both caching AND queuing if used for both. Keeping concerns separate is safer. |
| Database queue driver | Uses MySQL as a queue — adds polling load to the primary database. Does not scale well with high job volume. |
| Beanstalkd | Requires a separate service to manage and monitor. Not natively managed by AWS. |

## Consequences

### Positive
- SQS is fully managed — no capacity planning, patching, or failover to handle
- Messages are durably stored across multiple AZs — job loss on infrastructure failure is impossible
- Built-in dead-letter queue (DLQ) for failed jobs after max retries
- Scales to virtually unlimited throughput
- Decouples queue health from Redis health — a Redis outage does not affect queue processing
- SQS is extremely cheap (~$0.40 per million requests; most apps spend < $5/month)

### Negative
- SQS standard queues offer at-least-once delivery — jobs can occasionally be processed twice (design jobs to be idempotent)
- No job priority support in standard SQS (use separate queues for high/low priority)
- FIFO queues support ordering and exactly-once, but cost more and have lower throughput
- Slightly more Terraform setup than Redis queues (IAM policy, queue URL environment variable)

### Risks & Mitigations
| Risk | Mitigation |
|------|-----------|
| Duplicate job execution | Make all jobs implement `ShouldBeUnique` or design them to be idempotent |
| Long-running jobs exceed visibility timeout | Set `QUEUE_TIMEOUT` and SQS `VisibilityTimeout` to job max duration + 30s buffer |
| DLQ fills with permanently failing jobs | Set up CloudWatch alarm on DLQ `ApproximateNumberOfMessagesVisible`; alert on-call |
| SQS IAM permissions too broad | Grant ECS task role only `sqs:SendMessage`, `sqs:ReceiveMessage`, `sqs:DeleteMessage` on specific queue ARNs |
