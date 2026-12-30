# Production Readiness Checklist

Use with the app's actual threat model, requirements, and deployment environment. Mark items **N/A** with a reason; do not mark controls complete without evidence.

## Requirements and ownership

- [ ] Critical user journeys, data classification, tenant boundaries, and external dependencies are documented.
- [ ] Availability and latency SLOs, workload assumptions, RTO/RPO, retention, and supported regions are defined and approved.
- [ ] Service, data, security, and incident-response owners are identified.
- [ ] Architecture decisions, important trade-offs, and known limitations are recorded.

## Application and data security

- [ ] Authentication is appropriate to risk; session lifecycle, recovery, revocation, and MFA requirements are addressed.
- [ ] Authorization is enforced server-side for every protected operation and resource; tenant isolation is tested.
- [ ] Inputs, files, pagination, and request sizes are validated and bounded; database access is parameterized.
- [ ] CSRF, XSS, injection, SSRF, path traversal, CORS, abuse/rate limiting, and security headers have been considered for the actual stack and routes.
- [ ] Secrets are stored in an approved secret manager, rotated as needed, and absent from repository, client bundle, and logs.
- [ ] Data collection is minimized; encryption, retention, deletion, auditability, and privacy obligations are addressed.
- [ ] Service and database identities follow least privilege; network access is restricted.
- [ ] Dependencies are pinned/managed, reviewed for known risk, and updated through an owned process.

## Reliability and scale

- [ ] Scale target is described as workload (concurrency, requests/second, read/write mix, payload, burst, growth), not just account count.
- [ ] Load/soak results state test conditions, achieved throughput, latency percentiles, error rate, saturation, and bottlenecks.
- [ ] Timeouts, cancellation, bounded retries, backpressure, pool limits, request limits, and queue limits are set.
- [ ] Background jobs have idempotency/deduplication, retry/dead-letter handling, replay ownership, and queue-age monitoring.
- [ ] Caches have documented scope, expiry/invalidation, privacy-safe keying, and cache-loss behavior.
- [ ] Database migration, connection behavior, backup, restore, and failure-mode plans have been tested.
- [ ] Multi-store data ownership, consistency/freshness, synchronization, rebuild, and outage behavior are documented.
- [ ] Graceful degradation preserves correctness; no component is represented as highly available without an explicit failure-domain design.

## Delivery and operations

- [ ] Automated formatting, lint, type checks, unit/integration/e2e tests, and security checks run in CI as appropriate.
- [ ] Builds are reproducible; production artifacts and configuration are separated from development settings.
- [ ] Deployments use reviewed changes, staged rollout or an equivalent safe strategy, and a tested rollback/roll-forward path.
- [ ] Health/readiness checks, graceful shutdown, and startup behavior match the runtime platform.
- [ ] Metrics, structured logs, and traces cover critical paths with correlation while excluding secrets and unnecessary sensitive data.
- [ ] Dashboards and actionable alerts cover SLOs, errors, latency, saturation, queue age, database, and dependencies.
- [ ] On-call and incident runbooks cover common failures, escalation, communication, and evidence preservation.
- [ ] Backups have retention/access controls and a successful restore exercise with measured RTO/RPO.
- [ ] Capacity and cost thresholds, quotas, scaling limits, and provider/service limits are known.

## Release decision

Record the reviewer, date, evidence links, unresolved risks, compensating controls, and explicit go/no-go owner. A checklist cannot establish that an application is secure or guarantee a particular availability level; continue monitoring and testing after release.
