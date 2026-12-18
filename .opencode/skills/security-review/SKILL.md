---
name: security-review
description: Use when reviewing endpoints, file uploads, authentication, authorization, input handling, secrets, or dependencies for OWASP and security issues.
---

# Security Review

## Rules
1. Validate and sanitize all untrusted inputs (query params, bodies, headers, file names, MIME types, and sizes) on the server using strict allowlists.
2. Enforce authentication and server-side object-level authorization (IDOR checks) on every protected route; never trust client-supplied user IDs or roles.
3. Prevent injection (SQL, NoSQL, command, template, XSS): use parameterized queries/ORMs, avoid shell interpolation, and sanitize/escape untrusted HTML.
4. For file uploads, verify file size limits, actual magic bytes/content type, generate safe random storage names, and never serve uploads directly as executable or inline HTML.
5. Keep secrets, API keys, and tokens out of source code, logs, client bundles, and error responses; load them from environment variables or a secret manager.
6. Use secure defaults: `HttpOnly`, `Secure`, `SameSite` cookies; strict CORS allowlists (no `*` with credentials); CSRF protection on cookie-authenticated mutations.
7. Set security headers (`Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `Strict-Transport-Security`) and rate-limit auth, upload, and expensive endpoints.
8. Hash passwords with Argon2id or bcrypt (never MD5/SHA-1/plain SHA-256) and verify JWT signatures/algorithms and `exp` claims explicitly.
9. Return generic error messages to callers without stack traces, SQL errors, or internal paths; log full details server-side with sensitive fields redacted.
10. Flag vulnerable or outdated dependencies and unsafe deserialization (`pickle`, `eval`, `yaml.load` without `SafeLoader`).

## Done when
The rules above are followed, concrete findings or fixes are listed with severity and remediation, and any unverified part is stated.
