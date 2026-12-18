---
name: linux-shell-scripting
description: Use when writing shell scripts or commands for Linux servers (bash) or Windows (PowerShell).
---

# Linux Shell Scripting

## Rules
1. Bash scripts start with `#!/usr/bin/env bash` and `set -euo pipefail`; quote all variables (`"$var"`).
2. Use functions, `local` variables, and clear usage/help output; check required tools exist (`command -v`).
3. Use `trap` for cleanup; use `mktemp` for temp files; never `rm -rf` with an unchecked variable.
4. PowerShell: use `$ErrorActionPreference = 'Stop'`, approved verbs, and `Join-Path` for paths; note the execution policy.
5. Keep Windows vs Linux path and line-ending differences in mind (CRLF vs LF).
6. Make scripts idempotent and safe to re-run; support a `--dry-run` for destructive actions.
7. Run `shellcheck` on bash scripts.
8. State what the script does and what it changes before running destructive commands.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
