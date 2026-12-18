---
name: ai-agents
description: Use when building agent workflows, automation pipelines, and multi-step LLM systems.
---

# Ai Agents

## Rules
1. Prefer a deterministic workflow with LLM steps over a free-roaming agent unless the path truly cannot be predefined.
2. Define each tool with a narrow purpose, typed schema, and clear description. Give the least privilege necessary.
3. Set hard limits: max steps, max tokens, timeouts, budget.
4. Require human confirmation for destructive or irreversible actions (delete, send, pay, deploy).
5. Keep explicit state/memory in code; log every step, tool call, and result for debugging.
6. Validate every tool output before feeding it back. Handle tool errors with retries and clear fallbacks.
7. Guard against prompt injection from fetched web pages, files, and emails.
8. Evaluate with scripted scenarios and track success rate before shipping.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
