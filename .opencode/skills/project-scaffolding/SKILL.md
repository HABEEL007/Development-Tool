---
name: project-scaffolding
description: Use when creating a new project or module from scratch.
---

# Project Scaffolding

## Rules
1. Confirm stack and requirements first; use the user's preferred stack from existing projects.
2. Standard layout: `src/`, `tests/`, `docs/`, config files, `.gitignore`, `.env.example`, `README.md`, `Dockerfile`.
3. Set up tooling immediately: formatter, linter, type checker, test runner, pre-commit hooks.
4. Pin dependencies (`requirements.txt`/`pyproject.toml` with lock, `package-lock.json`).
5. Initialize git with a first commit and a sensible `.gitignore`.
6. Include a working hello-world path and one passing test so setup is verified.
7. Provide complete files, not fragments, and the exact commands to install and run.
8. Run the setup commands yourself to confirm they work.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
