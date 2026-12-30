# Architecture and Capacity Planning Playbook

Use this document to turn a broad scale goal into an architecture that can be tested. It is a decision aid, not a reference design that fits every product.

## 1. Turn user counts into workload

"500,000 users" is not a capacity specification. Establish, at minimum:

| Input | Questions to answer |
| --- | --- |
| User activity | Are these registered, monthly active, daily active, or simultaneous users? What does a typical active session do? |
| Traffic | Average and peak requests/second per endpoint? Peak-to-average ratio and burst length? |
| Data mix | Read/write ratio, query shapes, payload sizes, uploads, background jobs, and growth per month? |
| Latency | p50/p95/p99 objectives for critical user journeys, including dependencies? |
| Availability | SLO per critical journey, maintenance expectations, and acceptable degraded modes? |
| Recovery | RTO, RPO, backup retention, regional requirements, and restore procedure? |
| Constraints | Data residency, privacy/compliance obligations, budget, team expertise, and cloud/provider limits? |

Use observed product analytics when available. Model several realistic scenarios (normal, peak, burst, and growth); make assumptions visible. Derive a workload model from user journeys instead of dividing an arbitrary user count by server capacity.

## 2. Start simple, scale with evidence

A common starting point is a stateless web/API tier, one transactional primary database, object storage for files, and managed delivery/edge services. Add a queue for work that should not block user requests. This is a starting hypothesis only; workload and product constraints may call for another design.

Prefer horizontal scaling of stateless application instances where the platform supports it. Keep session state in an appropriate shared store or use a carefully designed stateless session. Use health/readiness probes and graceful shutdown. Avoid relying on local instance disks for durable user data.

Scale in measured steps:

1. Establish baseline telemetry and load tests for key journeys.
2. Fix inefficient queries, missing/incorrect indexes, excessive payloads, N+1 access, and unbounded work.
3. Tune connection pools, concurrency, caching, and queue workers against measured limits.
4. Add replicas, partitioning/sharding, regional topology, or service boundaries only after defining consistency, failure, and operational trade-offs.
5. Re-run load, soak, and dependency-failure tests after each significant change.

No finite test proves that an app will never crash. Record test workload, duration, environment, bottlenecks, observed error rate, saturation, and the tested headroom.

## 3. Select data stores by workload

Maintain a clear system of record for each entity. Decide from query patterns, transactions, consistency, data shape, growth, retention, latency, availability, recovery, access controls, expertise, and cost. Keep database count low until a concrete need justifies more.

When adding a secondary store (for example search, cache, analytics, or document/blob storage), define:

- Which store is authoritative; how data is copied and how stale it may be.
- Whether updates are transactional, asynchronous, replayable, and idempotent.
- How the secondary store is rebuilt after loss and how long recovery takes.
- Backup/restore responsibilities, encryption, roles, network boundaries, monitoring, ownership, and cost.
- What the application does when this store is unavailable.

Avoid non-atomic dual writes to separate systems. Where appropriate, use a transactional outbox, CDC, or another documented delivery mechanism and test duplicates, ordering, retries, and replay.

## 4. Design for controlled failure

For each critical request path, map dependencies and decide what happens during their timeout or outage. Set bounded timeouts and resource limits. Retries must be limited, safe to repeat or protected by idempotency, and use backoff/jitter. Apply backpressure instead of accepting work indefinitely. Define queue saturation behavior and dead-letter/replay ownership.

Use graceful degradation only when it preserves correctness and privacy. Do not serve stale or incomplete data as if it were current without an explicit product decision. Distinguish liveness from readiness; avoid health checks that amplify dependency failures.

## 5. Validate and operate

- Load test with realistic identity, data distributions, request mix, and ramp-up. Protect production data and third parties; use a controlled environment.
- Run soak tests to reveal leaks, queue growth, token/session churn, connection exhaustion, and scheduled-task contention.
- Inject dependency slowness or failure in a safe test environment and confirm timeouts, alerting, graceful degradation, and recovery.
- Monitor request rate, errors, latency distributions, saturation, queue age, database pool/query behavior, cache behavior, and dependency health. Use trace correlation and avoid logging secrets or unnecessary personal data.
- Set actionable alerts with runbooks and owners; verify backup restoration and deployment rollback procedures.
- Revisit SLOs, forecasts, cost, and capacity after real traffic changes. Autoscaling is not a substitute for limits, load testing, database capacity planning, or incident response.
