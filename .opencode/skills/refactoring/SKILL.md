---
name: refactoring
description: Use when restructuring existing code without changing behavior.
---

# Refactoring

## Rules
1. Do not refactor without tests. If none exist, write characterization tests first.
2. Change structure or behavior, never both in one commit.
3. Make small steps; run tests after each one.
4. Common moves: extract function, rename, inline, move, replace conditional with polymorphism, introduce parameter object.
5. Remove duplication and dead code, but keep public APIs stable unless asked.
6. Stay in scope: do not refactor unrelated files.
7. Report what changed and confirm behavior is unchanged (tests pass).

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
