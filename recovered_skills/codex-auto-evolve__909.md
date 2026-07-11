---
name: codex-auto-evolve
description: Auto-evolve Codex setup using codex exec. Use to automatically improve AGENTS.md, skills, and config based on session results. Triggers on evolve, improve, upgrade, auto-improve, self-improve.
---

# Codex Auto-Evolution

## Pattern: Learn from Sessions
1. After each Codex session, review what worked/didn't
2. Update AGENTS.md with new rules
3. Create skills for repeated workflows
4. Update config for better performance

## Evolution Script
```bash
# Review recent sessions
codex exec "analyze recent Codex sessions and suggest improvements"
```

## What to Evolve
- AGENTS.md: Add rules for repeated mistakes
- Skills: Create for recurring workflows
- Config: Optimize settings based on usage
- Hooks: Add for common patterns

## Rules
- Don't change config without testing
- Backup before major changes
- Verify after each evolution
- Track what changed and why
