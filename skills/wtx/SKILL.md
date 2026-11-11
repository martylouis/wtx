---
name: wtx
description: Create, list, move, and remove git worktrees with the `wtx` CLI, and sync gitignored config between them. Use whenever a task needs a git worktree.
---

# wtx

`wtx` manages the git worktrees of the current repo. Learn each command from `wtx help`; it is the source of truth. Use `wtx` for every worktree change, never `git worktree` directly.

## Rules

- The `wtx` binary cannot `cd` your shell. Commands that make or move a worktree print its path on stdout. Capture it: `dir="$(wtx new my-branch)"`, then run later commands with that directory as the working directory.
- Find a worktree with `wtx path NAME`. Without a TTY, an ambiguous or missing NAME exits 1 and lists the choices; pick one and run again.
- Read `wtx list` piped: the output is plain and header-less. A STATUS of `removable` or `squashed` means `wtx rm` is safe.
- Run `wtx new`, `wtx move`, and `wtx rm` with `-n` first when the result is not certain. Show the plan to the user before a destructive run.
- No TTY means no prompts: `wtx rm` needs `-y`. Use `-f` only when the user approves discarding a dirty worktree.

## Removing a worktree

1. From inside the worktree, run `wtx push` to save new gitignored config to the primary checkout. `rm` does not save it.
2. From the primary checkout, run `wtx rm NAME -n`, then `wtx rm NAME -y`.
3. The removal is done when `wtx list` no longer shows the worktree.
