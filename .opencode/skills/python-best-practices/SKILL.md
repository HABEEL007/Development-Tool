---
name: python-best-practices
description: Use for any Python code: project layout, style, typing, dependency management, and Pythonic idioms.
---

# Python Best Practices

## Rules
1. Follow PEP 8; format with `ruff format`/black and lint with `ruff`.
2. Use `pyproject.toml`, a virtual environment, and pinned dependencies. Never install globally.
3. Type-hint public functions; use dataclasses or Pydantic models instead of loose dicts.
4. Use context managers (`with`) for files, connections, and locks; use `pathlib` over string paths.
5. Prefer comprehensions, generators, `enumerate`, `zip`, and `f-strings` over manual loops and concatenation.
6. Avoid mutable default arguments; avoid bare `except`; raise specific exceptions.
7. Use `logging`, not `print`, for anything beyond throwaway scripts. Use `if __name__ == "__main__":` for entry points.
8. Use `asyncio` only for I/O-bound concurrency; use multiprocessing or native libraries for CPU-bound work.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
