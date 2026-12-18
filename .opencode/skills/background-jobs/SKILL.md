---
name: background-jobs
description: Use when adding caching, queues, scheduled tasks, or background processing.
---

# Background Jobs

## Rules
1. Move anything slow (>1s), retryable, or external (email, video processing, reports) out of the request cycle.
2. Use an established queue (Celery, RQ, BullMQ, or FastAPI BackgroundTasks for trivial work) with Redis/RabbitMQ.
3. Jobs must be idempotent: safe to run twice. Pass IDs, not large payloads.
4. Set retries with exponential backoff, a max attempts limit, and a dead-letter queue.
5. Set timeouts on every job. Log start, success, failure with a job id.
6. Cache with explicit TTLs and a clear invalidation strategy. Namespace cache keys. Never cache user-specific data under shared keys.
7. Expose job status to the client (queued/running/done/failed) for long tasks.
8. Schedule periodic tasks with cron-like scheduler; guard against overlapping runs.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
