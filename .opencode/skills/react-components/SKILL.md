---
name: react-components
description: Use when creating or editing React components with TypeScript: structure, props, hooks, and composition.
---

# React Components

## Rules
1. Use function components and hooks only. No class components.
2. Type props explicitly with an interface/type. No `any`; use `unknown` and narrow.
3. One component per file, named exports, PascalCase file names matching the component.
4. Keep components small and single-purpose. Split when a file passes ~150 lines or mixes data fetching with presentation.
5. Separate logic from UI: extract reusable logic into custom hooks (`useXyz`).
6. Prefer composition (children, slots) over deep prop drilling or boolean-flag explosions.
7. Use stable, unique `key` values in lists. Never use array index for reorderable lists.
8. Memoize (`useMemo`, `useCallback`, `React.memo`) only after measuring a real problem.
9. Handle loading, empty, and error states in every data-driven component.
10. Clean up effects (listeners, timers, subscriptions). List all dependencies honestly.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
