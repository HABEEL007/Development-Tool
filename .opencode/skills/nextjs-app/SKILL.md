---
name: nextjs-app
description: Use when building or editing Next.js (App Router) projects: routing, server/client components, data fetching, caching.
---

# Nextjs App

## Rules
1. Default to Server Components; add `"use client"` only for state, effects, or browser APIs, and push it to the smallest leaf component.
2. Use the file conventions: `page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`, route handlers in `route.ts`.
3. Fetch data on the server (async components) and be explicit about caching and revalidation (`revalidate`, tags, `no-store`).
4. Use Server Actions or route handlers for mutations; validate input with Zod and check auth inside each one.
5. Never import server-only code (DB, secrets) into client components. Use `server-only` to enforce.
6. Use `next/image`, `next/font`, and `metadata` for performance and SEO.
7. Only `NEXT_PUBLIC_` env vars reach the browser; everything else stays server-side.
8. Use `Suspense` and streaming for slow sections instead of blocking the whole page.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
