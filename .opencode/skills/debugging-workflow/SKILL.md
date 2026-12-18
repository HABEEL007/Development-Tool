---
name: debugging-workflow
description: Use when something is broken, failing, or behaving unexpectedly.
---

# Debugging Workflow

## Rules
1. Reproduce the problem first. If it cannot be reproduced, gather more information before changing code.
2. Read the full error and stack trace; identify the first frame in project code.
3. Form one hypothesis at a time, test it with a log, breakpoint, or minimal experiment.
4. Narrow down: bisect (git bisect, commenting out halves), isolate inputs, check recent changes.
5. Check the basics: versions, env vars, config, data, network, permissions.
6. Fix the root cause, not the symptom. Do not suppress errors to make them vanish.
7. Add a regression test, then remove temporary debug logging.
8. Summarize: cause, fix, and how it was verified.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
