---
name: observability-monitoring
description: Use when adding monitoring, metrics, tracing, dashboards, or alerts to a service.
---

# Observability Monitoring

## Rules
1. Cover the golden signals: latency, traffic, errors, saturation.
2. Expose Prometheus-style metrics (request count, duration histogram, error count, queue depth, job outcomes).
3. Add distributed tracing (OpenTelemetry) with a propagated trace id that also appears in logs.
4. Create dashboards per service and alerts on symptoms users feel (error rate, p95 latency), not every internal blip.
5. Every alert has a clear action and a runbook link; delete alerts nobody acts on.
6. Add uptime checks against real user paths, not only `/health`.
7. Avoid high-cardinality labels (user ids, raw URLs) in metrics.
8. Track business and model metrics too (jobs processed, inference latency, accuracy drift).

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
