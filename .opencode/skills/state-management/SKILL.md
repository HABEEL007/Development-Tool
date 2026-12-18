---
name: state-management
description: Use when deciding and implementing state: local, global, server cache, URL state.
---

# State Management

## Rules
1. Choose the lowest scope that works: local `useState` first, then lifted state, then context, then a store.
2. Server data belongs in React Query/TanStack Query (cache, refetch, invalidation), not in a global store.
3. Use Zustand for simple global client state; Redux Toolkit only if the project already uses it or needs its tooling.
4. Keep state minimal and derived values computed, never duplicated in state.
5. Put shareable UI state (filters, tabs, pagination) in the URL.
6. Never mutate state directly. Use immutable updates.
7. Use selectors to avoid unnecessary re-renders. Do not store whole objects when an id suffices.
8. Context is for low-frequency values (theme, auth), not fast-changing data.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
