---
name: git-tricks
description: Advanced git operations and tricks. Use for complex git scenarios. Triggers on git rebase, cherry-pick, stash, bisect, worktree, squash, amend, reflog.
---

# Git Tricks

## Interactive Rebase
- git rebase -i HEAD~5 (squash last 5 commits)
- Change 'pick' to 'squash' for combining

## Cherry-pick
- git cherry-pick <commit> (apply specific commit)
- git cherry-pick A..B (apply range)

## Stash
- git stash push -m 'description'
- git stash pop (apply and remove)
- git stash list (see all)

## Bisect
- git bisect start
- git bisect bad (current is broken)
- git bisect good <commit> (this one works)
- Binary search for bug introduction

## Worktree
- git worktree add ../branch-name branch-name
- Work on multiple branches simultaneously

## Reflog
- git reflog (see all HEAD movements)
- git reset HEAD@{2} (recover lost commits)