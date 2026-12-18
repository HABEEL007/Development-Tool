---
name: microservices
description: Use when designing or modifying services that communicate with each other.
---

# Microservices

## Rules
1. Split by business capability with clear ownership. Do not split prematurely; start with a modular monolith if unsure.
2. Each service owns its data; no shared database tables across services.
3. Define explicit contracts (OpenAPI/protobuf) and version them. Backward-compatible changes only.
4. Prefer async messaging (events) for decoupling, sync HTTP/gRPC for queries needing immediate answers.
5. Every network call needs a timeout, retry with backoff, and circuit breaker.
6. Add a `/health` and `/ready` endpoint to every service.
7. Propagate a correlation/request id through all services and logs.
8. Each service is independently deployable, configurable via env, and has its own tests.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
