---
name: context-mode
description: >
  Filter shell output noise from context and restore session state when
  context gets polluted. Triggers on 'context mode', 'filter noise',
  'clean context', 'restore context'.
version: 1.1.0
lifecycle: active
tags: [context, filter, noise, cleanup, restore]
related_skills: [context-compression-protocol, no-truncation, session-metrics]
tier: 3
priority: 50
pinned: false---

# Context Mode — Filter Noise


## When to Use

- Task matches this skill's domain
- Need specialized approach for: context mode


## Problem

Shell output, tool results, and verbose logs pollute context window. Agent loses track of important information.

## Noise Patterns

| Source | Noise Type | Filter |
|--------|-----------|--------|
| `ls` output | Long file listings | Keep first/last 10 lines |
| `npm install` | Dependency tree | Keep only errors |
| `git log` | Commit history | Keep last 5 commits |
| `docker logs` | Container spam | Keep last 20 lines |
| `pytest` output | Test results | Keep summary + failures |
| `pip install` | Download progress | Keep only errors |

## Filter Strategies

### Strategy 1: Pipe to Head

```bash
# Instead of
npm install  # 500 lines of output

# Use
npm install 2>&1 | tail -20
```

### Strategy 2: Grep for Errors

```bash
# Instead of
pytest  # 200 lines

# Use
pytest 2>&1 | grep -E "FAILED|ERROR|PASSED|===="
```

### Strategy 3: Summary Only

```bash
# Instead of
git log --oneline  # 100 commits

# Use
git log --oneline -10
```

## Context Restoration

When context is polluted:

```
1. Identify what's important (goals, decisions, current state)
2. Drop noise (intermediate output, verbose logs)
3. Reconstruct minimal context:
   - Current goal
   - Files being worked on
   - Last successful action
   - Current blocker (if any)
```

## Context Budget

| Content Type | Max Tokens | Strategy |
|--------------|-----------|----------|
| User messages | Unlimited | Keep all |
| Tool output | ~500 per call | Filter/summarize |
| Shell output | ~200 per call | Pipe to head/grep |
| File content | ~1000 per file | Read relevant sections |
| Error messages | ~300 per error | Keep full |

## Noise Filter Patterns

```python
def filter_shell_output(output: str, command: str) -> str:
    """Filter noisy shell output."""
    lines = output.strip().split('\n')
    
    # npm install: keep only errors
    if 'npm install' in command:
        errors = [l for l in lines if 'ERR!' in l or 'WARN' in l]
        return '\n'.join(errors[-10:]) if errors else '✅ npm install: OK'
    
    # git log: keep last 10
    if 'git log' in command:
        return '\n'.join(lines[:10])
    
    # pytest: keep summary
    if 'pytest' in command:
        summary = [l for l in lines if 'passed' in l or 'failed' in l or 'error' in l]
        return '\n'.join(summary[-5:])
    
    # Default: keep first 20 + last 10
    if len(lines) > 30:
        return '\n'.join(lines[:20] + ['...'] + lines[-10:])
    
    return output
```

## Context Budget

| Content Type | Max Tokens | Strategy |
|--------------|-----------|----------|
| User messages | Unlimited | Keep all |
| Tool output | ~500 | Filter/summarize |
| Shell output | ~200 | Pipe to head/grep |
| File content | ~1000 | Read sections |
| Error messages | ~300 | Keep full |

## Restoration Process

```
1. Identify important info (goals, decisions, state)
2. Drop noise (intermediate output, verbose logs)
3. Reconstruct minimal context
4. Verify completeness
```

## Pitfalls

1. **Don't filter too aggressively** — you might drop important error details. Keep errors in full.
2. **Don't lose file paths** — always keep full file paths in context. They're cheap tokens but critical reference.
3. **Summary ≠ original** — when you summarize, you lose detail. Only summarize after understanding.
4. **Context window is shared** — tool output + user messages + system prompt all share the same window. Budget accordingly.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Check current context size (approximate)
# This is a rough estimate based on recent messages
python3 -c "
# Approximate token count from recent conversation
# Each word ≈ 1.3 tokens
print('Context budget: ~200K tokens (model dependent)')
print('Rule of thumb: keep context < 50% of max for best results')
"
```


## Examples

```bash
# Trigger: skill_view(name='context-mode')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- context-compression-protocol — formal compression rules
- no-truncation — prevent truncation during writes
- session-metrics — track token usage

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

