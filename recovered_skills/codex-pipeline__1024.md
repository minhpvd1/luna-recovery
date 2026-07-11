---
name: codex-pipeline
description: Multi-step Codex pipelines. Use for tasks that need sequential steps with context preservation. Triggers on pipeline, multi-step, sequential, workflow, chain tasks.
---

# Codex Pipeline Patterns

## Research → Implement → Test
1. codex exec "research best approach for X"
2. codex exec resume --last "implement X based on research"
3. codex exec resume --last "run tests for X"

## Review → Fix → Verify
1. codex exec "review code for issues"
2. codex exec resume --last "fix all issues"
3. codex exec resume --last "verify fixes pass tests"

## Analyze → Plan → Execute
1. codex exec "analyze codebase structure"
2. codex exec resume --last "create refactoring plan"
3. codex exec resume --last "execute the plan"

## Key: resume --last
→ Preserves full context
→ Cheaper than fresh sessions
→ Model remembers previous work

## When to Use Pipeline
- Task needs multiple steps
- Each step depends on previous
- Context continuity matters
- Want to avoid re-loading f