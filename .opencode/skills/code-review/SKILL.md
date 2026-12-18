---
name: code-review
description: Use when reviewing code, a diff, or a pull request.
---

# Code Review

## Rules
1. Review in order: correctness, security, tests, design, performance, readability, style.
2. Check edge cases: null/empty, boundaries, concurrency, failure paths, large inputs.
3. Confirm tests cover the change and actually assert behavior.
4. Flag security issues (input validation, auth, secrets) per the security-review skill.
5. Check for breaking changes to APIs, schemas, and config.
6. Be specific: cite file and line, explain why, propose a fix.
7. Label comments: **Blocker**, **Suggestion**, **Nit**. Separate must-fix from preference.
8. Note what was not reviewed. Do not approve code you did not read.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
