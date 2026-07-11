---
name: kanban
description: >
  Multi-agent Kanban board for Hermes — orchestrator decomposition, worker lifecycle,
  task routing, and collaboration patterns. Use when routing work through kanban boards,
  decomposing tasks for multi-agent execution, or managing worker profiles. Triggers on
  'kanban', 'task board', 'multi-agent', 'decompose task', 'route work'.
version: 1.0.1
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [kanban, multi-agent, orchestration, routing, collaboration, workflow]
    related_skills: [hermes-agent, orchestration]
lifecycle: active
tier: 3
priority: 50
pinned: false---

# Kanban — Multi-Agent Work Queue

Durable SQLite board for multi-profile / multi-worker collaboration. Two roles: **orchestrator** (decompose + route) and **worker** (execute + report).

## When to Use

- Multiple specialists needed (research + analysis + writing)
- Work should survive crash/restart (long-running, recurring)
- Human-in-the-loop at any step
- Multiple subtasks can run in parallel
- Review/iteration expected
- Audit trail matters

## Quick Reference

```bash
# CLI verbs
hermes kanban init           # Initialize board
hermes kanban create "title" --assignee profile-name
hermes kanban list           # Show tasks
hermes kanban show <id>      # Task details
hermes kanban complete <id> --summary "..."
hermes kanban block <id> "reason"
hermes kanban unblock <id>
hermes kanban archive <id>
hermes kanban tail <id>      # Watch task progress
```

## Orchestrator Role

Decompose goals into task graphs. Key rules:

1. **Discover available profiles first** — `hermes profile list` or ask user
2. **Sketch task graph before creating** — show to user for correction
3. **Use parent links for dependencies** — `parents=[t1, t2]` gates promotion
4. **Run independent lanes in parallel** — no parent links = dispatcher fans out
5. **Never invent profile names** — dispatcher silently drops unknown assignees

### Decomposition Pattern

```
User request → Extract lanes → Map to profiles → Create cards with dependencies → Report graph
```

Fan-out + fan-in: N research cards (no parents) + 1 synthesis card (parents=[all research])

### Goal-Mode Cards

For open-ended work that needs multiple turns:
```python
kanban_create(
    title="Translate docs to French",
    body="Acceptance: every page translated, no English left.",
    assignee="translator-profile",
    goal_mode=True,
    goal_max_turns=15,
)
```

## Worker Role

Execute assigned tasks. Lifecycle: orient → work → heartbeat → block/complete.

### Workspace Types

| Kind | What it is | How to work |
|------|-----------|-------------|
| `scratch` | Fresh tmp dir | Read/write freely; GC'd when archived |
| `dir:<path>` | Shared persistent dir | Other runs read what you write |
| `worktree` | Git worktree | Commit work here |

### Good Handoff Shapes

```python
# Coding task
kanban_complete(
    summary="shipped rate limiter — 14 tests pass",
    metadata={"changed_files": ["rate_limiter.py"], "tests_passed": 14},
)

# Research task
kanban_complete(
    summary="3 libraries reviewed; vLLM wins on throughput",
    metadata={"recommendation": "vLLM", "sources_read": 12},
)

# Review task that needs human eyes
kanban_comment(body="review-required handoff: " + json.dumps({...}))
kanban_block(reason="review-required: needs eyes on auth choice")
```

### Block Reasons That Get Answered Fast

Bad: `"stuck"` — no context.
Good: `"Rate limit key choice: IP (simple, NAT-unsafe) or user_id (requires auth)?"`

### Heartbeats

Good: `"epoch 12/50, loss 0.31"`, `"scanned 1.2M/2.4M rows"`
Bad: `"still working"`, empty notes, sub-second intervals.

## Common Pitfalls

1. **Inventing profile names** — dispatcher silently drops unknown assignees
2. **Bundling independent lanes** — if user asks for 2 things, create 2 cards
3. **Over-linking** — "finally check X" may be parallel if X is static config
4. **Forgetting dependency links** — use `parents=[...]` on create, not link after
5. **Calling `delegate_task` for kanban** — `delegate_task` is for short subtasks; `kanban_create` is for cross-agent handoffs
6. **Calling `clarify` as worker** — there's no live user. Use `kanban_block` instead
7. **Claiming phantom card ids** — only pass ids from successful `kanban_create` returns
8. **Completing unfinished work** — block instead of complete when work needs review




## Examples

```bash
# Trigger: skill_view(name='kanban')
# Category: devops
# Follow numbered steps, verify after each major step
```

## Cross-References

- docker-management
- system-resilience
- maintenance

## Pitfalls

- Backup trước khi thay đổi production
- Test trên staging trước khi apply production
- Kiểm tra permissions trước khi chạy commands

## Verification

1. Output matches expected format
2. No errors in execution
3. User requirements met

## Pitfalls

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

