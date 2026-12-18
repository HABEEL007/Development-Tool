---
name: safe-multi-file-edits
description: Use when a change touches several files or is risky.
---

# Safe Multi File Edits

## Rules
1. Plan first: list every file to change and why. Confirm scope for large changes.
2. Ensure a clean git state or create a branch before editing.
3. Make changes in small, logical steps; keep the project buildable after each step.
4. Find all usages (search references) before renaming or changing signatures.
5. Do not touch unrelated code, formatting, or files outside scope.
6. Never delete or overwrite files, data, or migrations without explicit confirmation.
7. After edits run build, lint, type-check, and tests; fix what you broke.
8. Finish with a summary of files changed and how to revert (git diff / git checkout).

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
