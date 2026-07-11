---
name: hermes-claude-integration
description: Integrate Hermes with Claude Code for multi-agent workflows. Use when task benefits from Claude's models (Opus for complex, Haiku for fast). Triggers on multi-agent, claude integration, agent-to-agent.
---

# Hermes ↔ Claude Code Integration

## Pattern 1: Direct (default)
```python
terminal("claude -p --bare 'task'")
```

## Pattern 2: Model Selection
```python
# Complex task → Opus
terminal("claude -p --model opus 'architect microservices'")

# Fast task → Haiku
terminal("claude -p --model haiku --bare 'lint this file'")

# Standard → Sonnet
terminal("claude -p --model sonnet 'review this PR'")
```

## Pattern 3: Parallel (Claude + Codex)
```python
delegate_task([
    "claude -p --model opus 'design architecture'",
    "codex exec 'implement the design'",
    "claude -p --model haiku 'run tests'"
])
```

## Pattern 4: Pipeline
```python
# Step 1: Research (Claude Opus)
terminal("claude -p --model opus 'research best approach'")
# Step 2: Implement (Codex)
terminal("codex exec 'implement based on research'")
# Step 3: Review (Claude Sonnet)
terminal("claude -p --model sonnet 'review implementation'")
```

## Pattern 5: Background Agent
```python
terminal("claude --bg 'long running task'")
# Returns immediately, task runs in background
```
