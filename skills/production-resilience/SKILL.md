---
name: production-resilience
description: >-
  Engineering principles for production survivability: timeouts, retries,
  circuit breakers, backpressure, idempotency, data consistency, observability,
  schema evolution, and deployment safety. Synthesized from Release It! and
  Designing Data-Intensive Applications. Use this skill whenever building
  systems that call external services, handle failures, process queues or
  background jobs, manage data replication or consistency, or need to run
  reliably in production — even for tasks like "add error handling" or
  "set up logging".
when_to_use: >-
  Trigger when: adding error handling for external calls; designing retry,
  timeout, or circuit breaker logic; working with queues, streams, or
  background jobs; defining data consistency, replication, or partitioning
  strategy; adding observability, metrics, or health checks; designing for
  deployment, rollback, or graceful degradation; handling idempotency or
  schema evolution.
---

# Production Resilience

Principles for building systems that survive real-world conditions: slow dependencies, filled queues, missed caches, cascading timeouts, bad retries, and prolonged degradation. These rules cover both the stability patterns that keep systems running (Release It!) and the data semantics that keep them correct (Designing Data-Intensive Applications).

## Core Principles

These are the most important rules. When in doubt, optimize for these first.

1. **Every outbound call must have an explicit timeout.** Hidden library defaults are not a strategy. Timeouts must be intentional because a missing timeout turns a dependency failure into a cascading system failure.
2. **Handlers must tolerate retries.** Commands, jobs, events, and client requests will be retried when delivery is uncertain. Prefer deduplication keys, request IDs, natural idempotency, or monotonic state transitions. Never assume exactly-once delivery unless the design proves it.
3. **Unbounded queues are forbidden.** Every system must have an overload strategy: reject, defer, shed, or degrade intentionally. Unbounded acceptance leads to memory exhaustion, cascading latency, and unrecoverable states.
4. **Be explicit about consistency.** State whether reads are read-after-write or eventually consistent. State staleness tolerance. State conflict resolution strategy. Accidental eventual consistency is a bug; intentional eventual consistency is a design choice.
5. **Identify the source of truth.** For every important dataset: who owns it, what's derived, how it replicates, how it repairs. Do not let caches, projections, or denormalized copies quietly become authoritative.
6. **Observability is part of the design, not an afterthought.** Emit structured logs at boundaries and failure points. Measure latency, error rate, queue depth, retry count, and dependency health. Health checks must reflect real ability to serve.

## Stability Mindset

Assume every dependency can be slow, unavailable, or wrong. Every queue can fill. Every cache can miss, stampede, or disappear. Every timeout can cascade. Every caller can retry badly. Every degraded state can last longer than expected. Design for production reality, not the happy path.

## Dependency Protection

- Timeouts must be intentional, not hidden library defaults.
- Retry only where the operation is safe or idempotent. Bound retry count and total retry time.
- Use jitter and backoff to avoid retry storms. Do not retry validation errors or permanent failures.
- Use circuit breakers for unhealthy dependencies — they prevent wasting resources on calls that will fail.
- Isolate risky or slow dependencies with bulkheads and separate resource pools.
- Do not hold locks or scarce resources across slow remote calls.

## Load, Capacity, and Backpressure

- Every system must have an overload strategy: reject, defer, queue, shed, or degrade.
- Monitor queue length, age, throughput, and failure rate.
- Define poison-message and dead-letter handling.
- Protect scarce resources with rate limits or admission control.
- Preserve core functions and shed low-value work first.

## Resource Management

- Budget threads, database connections, sockets, file descriptors, memory, and external quotas.
- Release resources deterministically. Use streaming or pagination for large payloads.
- Guard memory-heavy operations. Avoid hidden N+1 loading and unbounded batch processing.

## Data Consistency

- Be explicit about read-after-write expectations, staleness tolerance, and conflict resolution.
- Use strong consistency only where the product requires it. Use eventual consistency intentionally.
- Document when a write is accepted, durable, visible, and applied. Make atomicity scope honest.

## Idempotency and Replay

- Design processing to survive restart and replay.
- Prefer deduplication keys, request IDs, natural idempotency, or monotonic state transitions.
- Avoid side effects that cannot be safely repeated or repaired.
- Never assume exactly-once delivery unless the system boundary truly provides it.

## Ordering

- Do not assume global order in distributed systems.
- Require only the minimum ordering the business logic needs.
- Define ordering scope: per key, stream, partition, aggregate, tenant, or account.
- Use versions, sequence numbers, or conflict policies where out-of-order updates matter.

## Events, Logs, and Streams

- Distinguish commands (request action) from events (state facts that happened) from materialized views.
- Logs and streams are durable histories, not merely transport pipes.
- Consumers must tolerate lag, duplicates, restart, and replay.
- Derived projections should be rebuildable. Event payloads need stable identifiers, correlation metadata, and versioning.

## Schema Evolution

- Schemas and contracts will change — plan for it from the start.
- Prefer backward- and forward-compatible changes.
- Keep old readers and writers in mind during rollout.
- Do not reuse fields, statuses, or enum values with new meanings.

## Partitioning and Service Boundaries

- Partition by a domain-relevant key that supports consistency and common access patterns.
- Be explicit about hot-key risk, skew, and cross-partition operations.
- Service boundaries should reflect data ownership and update semantics.
- Do not split one tightly consistent business concept across services casually.
- Contracts must encode identifiers, versions, failure semantics, and compatibility expectations.

## Distributed Coordination

- Use local transactions where they solve real consistency problems cleanly.
- Avoid distributed transactions by default.
- Prefer outbox, idempotent consumers, sagas/process managers, and compensating workflows.
- Derived data must be repairable, rebuildable, or re-syncable. Monitor derivation lag.

## Input Safety

- Treat all external input as untrusted. Validate syntax, shape, and business plausibility.
- Normalize and sanitize once at the correct boundary.
- Do not let malformed data poison caches, queues, projections, or downstream systems.

## Observability

- Emit meaningful structured logs at boundaries and failure points.
- Include correlation IDs, operation names, dependency names, and relevant identifiers. Do not log secrets.
- Avoid log spam loops during retry storms.
- Measure latency, throughput, error rate, saturation, queue depth, retries, timeouts, circuit-breaker state, and dependency health.
- Health checks and readiness checks must reflect real ability to serve.

## Deployment and Operations

- Startup must fail fast on missing critical configuration.
- Readiness must report whether the service can actually serve. Liveness must not mask deadlocks.
- Migrations and one-time jobs must be deliberate, observable, and recoverable.
- Keep deployment, rollback, and local validation steps reproducible.

## APIs and Caching

- Make failure modes explicit in API contracts. Let callers distinguish retryable, recoverable, and permanent failures.
- Version long-lived contracts. Document idempotency expectations.
- Treat cache as an optimization unless explicitly authoritative. Plan for misses, stale data, dogpiles, and outages.

## Background Work

- Background jobs must be restart-safe. Handlers must tolerate duplicate delivery.
- Failure and retry policy must be explicit. Poison work items must not loop forever.
- Long-running jobs need progress tracking, timeout, and cancellation strategy.

## Testing

- Test timeout behavior, retry boundaries, and idempotency.
- Test degraded dependency scenarios and overload/rate limiting where practical.
- Test duplicate delivery handling, out-of-order events, and replay safety.
- Test conflict resolution and optimistic concurrency behavior.
- Test schema compatibility when contracts evolve.
- Test startup and readiness failure modes.
- Test background job restart, duplicate execution, poison-message, and cancellation behavior.

## Anti-Patterns

Do not generate or preserve these unless explicitly required:

- Exactly-once wishful thinking
- Non-idempotent handlers under retry or redelivery
- Many writable copies with no source-of-truth ownership
- Stale-read or conflict behavior treated as incidental
- Changing contract meanings without versioning
- Projections that cannot be repaired or rebuilt
- Unbounded queues, buffers, batches, or resource pools
- Outbound calls with no explicit timeout
- Nested retries at multiple layers
- Retries on non-idempotent or permanent failures
- Health checks that stay green while serving dependencies are broken
- Caches treated as always available and always correct

## Deep References

For detailed book-specific rules, read these files when you need deeper guidance:

- **Release It!** — stability patterns, circuit breakers, bulkheads, deployment patterns, operational visibility, cache rules, background work: see [references/release-it.md](references/release-it.md)
- **Designing Data-Intensive Applications** — data models, replication, partitioning, consistency trade-offs, stream processing, schema evolution, distributed transactions: see [references/designing-data-intensive-applications.md](references/designing-data-intensive-applications.md)
