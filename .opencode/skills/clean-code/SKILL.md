---
name: clean-code
description: Use for every coding task: naming, function design, readability, and structure.
---

# Clean Code

## Rules
1. Names reveal intent: `get_active_users`, not `proc` or `data2`. Booleans read as questions (`is_valid`).
2. Functions do one thing, ideally under ~30 lines, with at most 3-4 parameters.
3. No magic numbers or strings: use named constants or enums.
4. Early returns over deep nesting (max 3 levels).
5. Comments explain why, not what. Delete dead and commented-out code.
6. Do not repeat yourself, but do not abstract until the third repetition.
7. Follow the existing project's conventions and style over personal preference.
8. Keep files cohesive and small. Group by feature, not by file type, when the project allows.
9. Run the project's formatter and linter (ruff/black, eslint/prettier) before finishing.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
