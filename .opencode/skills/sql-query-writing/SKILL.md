---
name: sql-query-writing
description: Use when writing, reviewing, or optimizing SQL queries.
---

# Sql Query Writing

## Rules
1. Select explicit columns, not `SELECT *`, in application code.
2. Always parameterize; never interpolate user input into SQL.
3. Use `JOIN` with explicit conditions; prefer CTEs for readability and window functions for ranking/running totals.
4. Filter early with `WHERE`, and make sure filtered/joined columns are indexed.
5. Check plans with `EXPLAIN ANALYZE` before and after optimizing.
6. Be careful with `NULL` semantics, `COUNT(*)` vs `COUNT(col)`, and timezone-aware timestamps.
7. Use transactions for multi-statement changes; run risky `UPDATE`/`DELETE` as a `SELECT` first and with a `WHERE` clause.
8. Paginate with keyset pagination for large tables instead of big `OFFSET`s.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
