---
name: codebase-exploration
description: Use when starting work in an unfamiliar or large codebase.
---

# Codebase Exploration

## Rules
1. Read README, package/dependency files, and config first to learn stack and commands.
2. Map the structure: entry points, main modules, data flow, external services.
3. Search before assuming: grep for symbols, routes, and similar existing implementations.
4. Find and follow existing conventions (naming, error handling, testing) and match them.
5. Trace one real request/flow end to end before changing anything.
6. Read tests to learn intended behavior.
7. Summarize findings briefly (architecture, key files, risks) before proposing changes.
8. Never claim a file or function exists without opening it.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
