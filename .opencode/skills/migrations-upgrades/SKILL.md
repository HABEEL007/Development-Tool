---
name: migrations-upgrades
description: Use when upgrading dependencies, frameworks, or migrating databases and code.
---

# Migrations Upgrades

## Rules
1. Read the official changelog and migration guide before changing anything.
2. Work on a branch; upgrade one major dependency at a time.
3. Ensure tests pass before starting so regressions are attributable.
4. Fix deprecations and breaking changes incrementally; rerun tests at each step.
5. DB migrations: backward-compatible steps (add column, backfill, switch code, then drop), always with a downgrade path.
6. Back up data and test migrations on a copy of production data first.
7. Check transitive dependency and runtime-version compatibility (Python/Node).
8. Document breaking changes and the rollback plan.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
