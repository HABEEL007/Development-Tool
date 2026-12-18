---
name: prompt-engineering
description: Use when designing, testing, or improving prompts for LLM features.
---

# Prompt Engineering

## Rules
1. State role, task, context, constraints, and exact output format; remove ambiguity.
2. Give 2-3 diverse examples (few-shot) for format-sensitive tasks, including an edge case.
3. Separate instructions from data using clear delimiters or XML tags; label untrusted input as data.
4. Ask for structured output (JSON schema) and validate; specify what to return when information is missing.
5. Break complex tasks into steps or chained prompts; let the model reason before the final answer when accuracy matters.
6. Be positive and specific ('answer in 3 bullet points') rather than only listing prohibitions.
7. Keep a test set of real inputs; change one thing at a time and compare results.
8. Version prompts in files with change notes.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
