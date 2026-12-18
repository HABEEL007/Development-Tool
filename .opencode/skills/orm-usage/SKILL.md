---
name: orm-usage
description: Use when writing data access with SQLAlchemy or Prisma.
---

# Orm Usage

## Rules
1. Use one session per request, closed reliably (dependency or context manager). Never share sessions across threads/requests.
2. Wrap multi-step writes in a transaction; commit once, rollback on error.
3. Prevent N+1 with `selectinload`/`joinedload` (SQLAlchemy) or `include` (Prisma).
4. Select only needed columns for large reads. Use bulk operations for batch inserts/updates.
5. Keep models separate from API schemas (Pydantic/Zod). Never expose ORM models directly.
6. Use the ORM's parameter binding. Raw SQL only when necessary and always parameterized.
7. Generate migrations from model changes, then review the generated SQL before applying.
8. Use async engine/session when the app is async.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
