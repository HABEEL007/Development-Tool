---
name: design-patterns
description: Use when choosing a structure for a recurring design problem.
---

# Design Patterns

## Rules
1. Use a pattern only to solve a real problem present now. Simplicity beats cleverness.
2. Common fits: Factory (object creation varies), Strategy (swappable algorithms), Observer/pub-sub (event notification), Repository (data access), Adapter (wrap third-party APIs), Dependency Injection (testability).
3. Prefer composition over inheritance.
4. Follow SOLID where it reduces coupling; do not create interfaces with a single implementation by default.
5. Name the pattern in a brief comment or docstring so readers recognize it.
6. Match the idioms of the language (Pythonic functions and modules over Java-style class hierarchies).

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
