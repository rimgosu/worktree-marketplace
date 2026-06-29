# worktree-tools

Claude Code marketplace with `worktree-plugin` — automates the git worktree → work → PR flow.

## Install

```
/plugin marketplace add <your-github-user>/<this-repo>
/plugin install worktree-plugin@worktree-tools
```

(For local testing before pushing: `/plugin marketplace add ./worktree-marketplace`)

## Usage

```
/worktree <base-branch> [work-branch-name]
```

- `<base-branch>` — the branch the PR targets (the PR base).
- `[work-branch-name]` — optional; the new branch created inside the worktree. If omitted, Claude asks or derives one.

Flow: pulls `<base-branch>`, creates a worktree under `.claude/worktrees/<work-branch>`, you do the work there, then it pushes and opens a PR from `<work-branch>` into `<base-branch>`.

## Requirements

- `git` 2.x with worktree support
- `gh` CLI, authenticated (`gh auth login`)
