---
name: worktree
description: Create a git worktree off a base branch under .claude/worktrees/, do the work there, then push and open a PR back into the base branch. Use when the user runs /worktree <base-branch> [work-branch-name].
disable-model-invocation: true
argument-hint: "<base-branch> [work-branch-name]"
arguments: [base, name]
allowed-tools: Bash, Read, Edit, Write, Glob, Grep
---

Automate the full worktree → work → PR flow. `$base` is the PR **target/base** branch. `$name` (optional) is the new **work** branch created inside the worktree.

## 1. Setup the worktree

1. Find the repo root: `git rev-parse --show-toplevel`. Call it `$ROOT`. All paths below are relative to it.
2. Decide the work branch name `$name`:
   - If `$name` was given, use it.
   - If not, ask the user what to name the work branch (or derive a short kebab-case name from the task they describe next, e.g. `fix-login-redirect`).
3. Make sure worktrees are git-ignored so they never get committed:
   - If `.claude/worktrees/` is not already ignored, append `/.claude/worktrees/` to `$ROOT/.gitignore`.
4. Fetch the latest base: `git fetch origin "$base"`
   - If `origin/$base` does not exist, stop and tell the user the base branch wasn't found on the remote.
5. Create the worktree from the freshly-fetched base:
   ```
   git worktree add "$ROOT/.claude/worktrees/$name" -b "$name" "origin/$base"
   ```
   - If a worktree or branch named `$name` already exists, tell the user and ask whether to reuse it (`git worktree add "$ROOT/.claude/worktrees/$name" "$name"`) or pick another name.
6. From here on, run all work commands with the worktree as the working directory (pass `-C "$ROOT/.claude/worktrees/$name"` to git, or `cd` into it for other tools).

## 2. Do the work

Carry out whatever change the user asked for, **inside the worktree directory**. Stay in this worktree for edits, builds, and tests. Do not touch the main checkout.

## 3. Push & open the PR

As soon as the work is done, do all of the following without asking for confirmation:

1. Stage and commit in the worktree (use a clear message; follow repo commit conventions if any):
   ```
   git -C "$ROOT/.claude/worktrees/$name" add -A
   git -C "$ROOT/.claude/worktrees/$name" commit -m "<message>"
   ```
2. Push the work branch:
   ```
   git -C "$ROOT/.claude/worktrees/$name" push -u origin "$name"
   ```
3. Open the PR targeting the base branch:
   ```
   gh -C "$ROOT/.claude/worktrees/$name" pr create --base "$base" --head "$name" --fill
   ```
   - If `gh` is not authenticated, tell the user to run `gh auth login` (suggest `! gh auth login`) and stop.
   - Prefer a meaningful `--title` and `--body` over `--fill` when you have enough context.
4. Report the PR URL to the user.

## Cleanup (only if asked)

To remove the worktree after the PR is merged:
```
git -C "$ROOT" worktree remove ".claude/worktrees/$name"
```
Do not delete it automatically — the user may still want it.
