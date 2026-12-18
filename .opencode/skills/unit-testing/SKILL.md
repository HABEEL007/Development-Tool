---
name: unit-testing
description: Use when writing unit tests with pytest or Vitest/Jest.
---

# Unit Testing

## Rules
1. Test behavior, not implementation details. One logical assertion focus per test.
2. Structure: Arrange, Act, Assert. Name tests `test_<unit>_<scenario>_<expected>`.
3. Cover happy path, edge cases (empty, null, boundaries), and error paths.
4. Tests are independent, deterministic, and fast. No order dependence, no real network or time.
5. Mock only external boundaries (HTTP, DB, clock). Prefer fakes over deep mocks.
6. Use fixtures and parametrization (`pytest.mark.parametrize`, `test.each`) to avoid duplication.
7. Every bug fix gets a regression test that fails before the fix.
8. Run the full suite and report results; do not claim tests pass without running them.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
