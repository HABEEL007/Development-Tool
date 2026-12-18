---
name: git-advanced
description: Use for advanced Git tasks: rebasing, resolving conflicts, undoing mistakes, bisecting, cleaning history.
---

# Git Advanced

## Rules
1. Check `git status` and current branch before any history-changing command.
2. Never rewrite shared history (force-push to `main` or shared branches). Use `--force-with-lease` only on your own branch.
3. Undo safely: `git restore` for files, `git revert` for pushed commits, `git reset --soft` for local commits.
4. Recover lost work with `git reflog` before assuming it is gone.
5. Resolve conflicts by understanding both sides, then run tests before continuing the rebase/merge.
6. Use `git bisect` to find the commit that introduced a bug.
7. Use `git stash` and worktrees to switch context without losing changes.
8. If a secret was committed, rotate it first; history rewriting is secondary.

## Done when
The rules above are followed, the result has been run or verified where possible, and any unverified part is stated.
