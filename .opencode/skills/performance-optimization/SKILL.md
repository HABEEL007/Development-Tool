---
name: performance-optimization
description: Use when code or pages are slow or resource-heavy.
---

# Performance Optimization

## Rules
1. Measure first: profile (cProfile, py-spy, Chrome DevTools, Lighthouse) and find the real bottleneck. Never guess.
2. Set a baseline number and a target, then re-measure after each change.
3. Fix the biggest cost first: algorithmic complexity, then I/O (N+1 queries, missing indexes, chatty calls), then micro-optimizations.
4. Backend: cache, batch, paginate, use async for I/O, stream large responses.
5. Frontend: code-split, lazy-load, optimize images, avoid unnecessary re-renders, debounce handlers, virtualize long lists.
6. ML/CV: batch inference, use GPU/half precision, resize inputs, avoid per-frame reallocation.
7. Do not sacrifice readability for negligible gains. Report before/after numbers.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
