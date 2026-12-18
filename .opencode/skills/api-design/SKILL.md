---
name: api-design
description: Use when designing or implementing REST APIs with FastAPI or Express.
---

# Api Design

## Rules
1. Resource-based plural nouns (`/users/{id}`), correct verbs (GET read, POST create, PUT/PATCH update, DELETE remove).
2. Return correct status codes: 200, 201, 204, 400, 401, 403, 404, 409, 422, 429, 500.
3. Validate requests and responses with Pydantic (FastAPI) or Zod (Express). Define explicit response models; never return raw DB rows.
4. Consistent error shape: `{ "error": { "code": "...", "message": "...", "details": [] } }`.
5. Paginate every list endpoint (limit/offset or cursor) with a maximum page size.
6. Version the API (`/api/v1`). Never break existing contracts silently.
7. Keep route handlers thin: business logic goes in a service layer, data access in a repository layer.
8. Use dependency injection (FastAPI `Depends`) for DB sessions, auth, and config.
9. Make writes idempotent where retries are likely. Use async I/O for network and DB calls.
10. Keep OpenAPI docs accurate with tags, summaries, and examples.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
