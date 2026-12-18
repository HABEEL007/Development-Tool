---
name: type-safety
description: Use when working with TypeScript or Python type hints.
---

# Type Safety

## Rules
1. TypeScript: `strict: true`. No `any`; use `unknown` and narrow, or generics.
2. Use union types and discriminated unions to model states instead of optional-field soup.
3. Derive types from schemas (`z.infer`) so runtime validation and types never drift.
4. Type external data at the boundary (API, JSON, env) and validate it at runtime.
5. Python: annotate all public functions; use `Optional`, `TypedDict`, `Protocol`, dataclasses/Pydantic models.
6. Run `mypy`/`pyright` or `tsc --noEmit` and fix errors rather than silencing them. Justify any `# type: ignore` or `@ts-expect-error` with a comment.
7. Avoid non-null assertions (`!`) and unchecked casts.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
