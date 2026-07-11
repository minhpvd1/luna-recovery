---
name: workflow-patterns
description: Common Codex workflow patterns. Use for workflow inspiration. Triggers on workflow, pattern, how to, best approach, workflow example.
---

# Workflow Patterns

## 1. Just Do It (Simple)
```
codex "fix the typo in README.md"
```

## 2. Plan First (Medium)
```
codex
> /plan
> Add user authentication with JWT
> [review plan]
> go
```

## 3. Research + Implement (Complex)
```
codex
> $deep-research "best auth library for Next.js"
> [review findings]
> implement the best option
```

## 4. Review + Fix
```
codex
> /review src/auth.ts
> fix all issues found
```

## 5. Multi-Agent
```
codex
> implement frontend and backend for user dashboard
> [spawns subagents for parallel work]
```