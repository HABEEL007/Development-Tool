---
name: llm-integration
description: Use when integrating LLMs: prompting, RAG, tool calling, structured output.
---

# Llm Integration

## Rules
1. Keep API keys in env vars. Never expose them to the client.
2. Write clear system prompts: role, task, constraints, output format. Version prompts in files, not inline strings.
3. Request structured output (JSON schema / tool calling) and validate it with Pydantic/Zod. Retry or repair on invalid output.
4. RAG: chunk by semantic units (300-800 tokens, small overlap), embed, store in a vector DB, retrieve top-k, rerank if needed, cite sources.
5. Ground answers in retrieved context; instruct the model to say 'I don't know' when context is insufficient.
6. Tool calling: precise tool descriptions, strict parameter schemas, validate arguments before executing, least-privilege tools.
7. Handle rate limits, timeouts, and retries with exponential backoff. Stream long responses.
8. Control cost: cap `max_tokens`, trim context, cache repeated calls, use smaller models for simple tasks.
9. Treat retrieved/user content as untrusted (prompt injection): never let it override system instructions or trigger privileged tools.
10. Build an evaluation set and test prompt changes against it.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
