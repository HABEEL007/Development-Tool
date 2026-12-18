---
name: third-party-api-integration
description: Use when calling external APIs and webhooks: payments, maps, messaging, SaaS tools.
---

# Third Party Api Integration

## Rules
1. Read the provider docs; check auth method, rate limits, pagination, and error formats before coding.
2. Wrap each provider in its own client module with typed requests/responses; keep the rest of the app independent of it.
3. Set timeouts, retries with backoff for idempotent calls, and respect `429`/`Retry-After`.
4. Store keys in env vars; use sandbox/test keys in non-production environments.
5. Webhooks: verify signatures, respond fast (2xx), process async, and be idempotent (dedupe by event id).
6. Log request ids and sanitized errors; never log secrets or full personal data.
7. Mock the provider in tests; add one contract or smoke test against the sandbox.
8. Plan for provider downtime: fallback, queue, or clear user-facing error.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
