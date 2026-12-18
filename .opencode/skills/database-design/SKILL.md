---
name: database-design
description: Use when designing schemas and queries for PostgreSQL, including JSONB and migrations.
---

# Database Design

## Rules
1. Normalize first (3NF); denormalize only for measured performance needs.
2. Every table: primary key, `created_at`, `updated_at`. Use UUID or bigserial consistently.
3. Enforce integrity in the database: foreign keys, NOT NULL, UNIQUE, CHECK constraints.
4. Index foreign keys and columns used in WHERE/JOIN/ORDER BY. Verify with `EXPLAIN ANALYZE`. Do not over-index write-heavy tables.
5. Use JSONB for genuinely flexible/semi-structured data only; keep queryable fields as real columns; add GIN indexes for JSONB queries.
6. Use `numeric` for money, `timestamptz` for time, `text` over arbitrary `varchar(n)`.
7. All schema changes via versioned migrations (Alembic/Prisma). Never edit the DB by hand.
8. Avoid N+1 queries: use joins or eager loading. Paginate large reads.
9. Prefer soft delete only when audit/restore is required.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
