---
name: auth-patterns
description: Use when implementing authentication and authorization: JWT, OAuth, sessions, RBAC.
---

# Auth Patterns

## Rules
1. Hash passwords with argon2 or bcrypt. Never store or log plaintext.
2. Access tokens short-lived (5-15 min); refresh tokens rotated, stored httpOnly+Secure+SameSite cookies, revocable server-side.
3. Verify token signature, `exp`, `iss`, `aud`, and pin the algorithm.
4. Authorization is separate from authentication: enforce roles/permissions server-side on every endpoint (RBAC with a permissions map).
5. Check resource ownership on every access (prevent IDOR).
6. Use established OAuth/OIDC libraries and the authorization code flow with PKCE. Never implement crypto yourself.
7. Rate limit and lock out repeated failed logins. Use generic messages ('invalid credentials').
8. Logout must invalidate refresh tokens. Re-authenticate for sensitive actions.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
