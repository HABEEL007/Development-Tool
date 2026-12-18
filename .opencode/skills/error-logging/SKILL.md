---
name: error-logging
description: Use when adding error handling, logging, and monitoring.
---

# Error Logging

## Rules
1. Catch specific exceptions, not bare `except:`/`catch(e)`. Never swallow errors silently.
2. Handle errors at the right layer; use a global exception handler for the API to produce consistent responses.
3. Use structured logging (JSON) with levels: DEBUG, INFO, WARNING, ERROR, CRITICAL.
4. Include context in logs: request id, user id (not PII), operation, duration.
5. Never log secrets, tokens, passwords, or full personal data.
6. Define custom exception classes for domain errors; map them to HTTP status codes in one place.
7. Log stack traces server-side only. Clients get a generic message and an error id.
8. Add health checks and alerts for error-rate and latency in production.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
