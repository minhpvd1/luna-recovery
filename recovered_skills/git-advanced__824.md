---
name: git-advanced
description: Advanced git operations. Use for complex git scenarios. Triggers on git bisect, git worktree, git subtree, git rebase interactive, git reflog, recover commits.
---

# Advanced Git

## Bisect (find bug)
```bash
git bisect start
git bisect bad HEAD
git bisect good v1.0
# Test each commit, mark good/bad
git bisect good  # or git bisect bad
```

## Worktree (parallel branches)
```bash
git worktree add ../feature-branch feature
# Work on feature without switching
git worktree remove ../feature-branch
```

## Reflog (recover lost commits)
```bash
git reflog
git reset --hard HEAD@{2}  # recover
```

## Interactive Rebase
```bash
git rebase -i HEAD~5
# pick/squash/reword/edit/drop
```

## Subtree (monorepo)
```bash
git subtree add --prefix=libs/util https://github.com/util.git main
```