---
name: nodejs-typescript-backend
description: Use when building Node.js backends with TypeScript, Express, Fastify, or NestJS.
---

# Nodejs Typescript Backend

## Rules
1. Enable TypeScript `strict`; use ESM consistently; target a current LTS Node version.
2. Validate all input with Zod; derive types from schemas.
3. Structure by feature: routes, controllers, services, repositories. Keep handlers thin.
4. Use async/await with centralized error handling middleware; never leave unhandled promise rejections.
5. Load and validate environment config at startup; fail fast on missing variables.
6. Use helmet, CORS allowlist, and rate limiting for Express/Fastify apps.
7. Do not block the event loop: move CPU-heavy work to workers or queues.
8. Handle graceful shutdown (SIGTERM): stop accepting requests, finish in-flight work, close DB connections.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
