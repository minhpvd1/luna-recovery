---
name: codex-performance
description: Codex performance optimization. Use for faster Codex sessions. Triggers on slow, performance, speed, latency, faster, optimize Codex.
---

# Codex Performance

## Speed Tips
- Use --profile quick for fast tasks
- Keep AGENTS.md short (less parsing)
- Use cached web_search (not live)
- Disable unused MCP servers
- Use shell_snapshot feature

## Token Efficiency
- Commands over descriptions
- Skills over inline instructions
- Nested AGENTS.md over monolithic
- /clear between unrelated tasks

## Model Selection
- gpt-5.3-codex: Best for coding
- o4-mini: Fast, efficient
- Use --profile ci with smaller model

## Config
```toml
model_reasoning_effort = "medium"  # Not "high" for simple tasks
web_search = "cached"  # Not "live"
```