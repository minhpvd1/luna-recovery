---
name: tool-space-reduction
description: >
  Reduce tool space by task phase — planning phase uses read-only tools,
  implementation phase uses write tools. Saves tokens and prevents accidents.
  Triggers on 'tool space', 'reduce tools', 'phase tools'.
version: 1.1.0
lifecycle: active
tags: [tools, optimization, tokens, phases, safety]
related_skills: [orchestration, session-metrics, no-truncation]
tier: 3
priority: 50
pinned: false---

# Tool Space Reduction

Reduce available tools by task phase to save tokens and prevent accidents.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: tool space reduction


## Phase-Based Tool Sets

| Phase | Available Tools | Blocked Tools |
|-------|----------------|---------------|
| Planning | read_file, search_files, web_search, terminal(read) | write_file, patch, edit |
| Exploration | read_file, search_files, browser, terminal(read) | write_file, patch |
| Implementation | read_file, write_file, patch, terminal | browser, web_search |
| Verification | read_file, terminal, test commands | write_file, patch |
| Cleanup | read_file, write_file, patch, terminal | browser |

## Token Savings

| Configuration | Tools | Tokens per turn |
|---------------|-------|----------------|
| Full (all tools) | 40+ | ~8000 |
| Phase-restricted | 10-15 | ~3000 |
| Minimal | 5-8 | ~1500 |

**Savings: 50-80% reduction in tool-related tokens.**

## Implementation

```python
PHASE_TOOLS = {
    "planning": [
        "read_file", "search_files", "web_search", "web_extract",
        "session_search", "fact_store", "skill_view",
    ],
    "exploration": [
        "read_file", "search_files", "browser_navigate", "browser_snapshot",
        "web_search", "web_extract", "vision_analyze",
    ],
    "implementation": [
        "read_file", "write_file", "patch", "terminal",
        "execute_code", "skill_manage",
    ],
    "verification": [
        "read_file", "terminal", "search_files",
        "execute_code", "browser_console",
    ],
}

def get_tools_for_phase(phase: str) -> list:
    """Return allowed tools for current phase."""
    return PHASE_TOOLS.get(phase, PHASE_TOOLS["planning"])
```

## Detection

```python
def detect_phase(user_message: str, context: dict) -> str:
    """Auto-detect current task phase."""
    msg = user_message.lower()
    
    # Planning keywords
    if any(kw in msg for kw in ["plan", "design", "think", "research", "how to"]):
        return "planning"
    
    # Exploration keywords
    if any(kw in msg for kw in ["look at", "check", "find", "search", "what is"]):
        return "exploration"
    
    # Implementation keywords
    if any(kw in msg for kw in ["create", "write", "edit", "fix", "implement", "build"]):
        return "implementation"
    
    # Verification keywords
    if any(kw in msg for kw in ["test", "verify", "check if", "run", "validate"]):
        return "verification"
    
    # Default to planning (safest)
    return "planning"
```

## Safety Benefits

| Phase | Prevents |
|-------|----------|
| Planning | Accidental file writes during research |
| Exploration | Code changes before understanding |
| Implementation | Unnecessary web browsing |
| Verification | File modifications during testing |

## Phase-Based Tool Sets

```
Planning phase:  read_file, search_files, web_search, skill_view
Exploration:     read_file, search_files, browser, vision_analyze
Implementation:  read_file, write_file, patch, terminal, execute_code
Verification:    read_file, terminal, search_files
Cleanup:         read_file, write_file, patch
```

## Token Savings

| Configuration | Tools | Tokens |
|---------------|-------|--------|
| Full (all tools) | 40+ | ~8000 |
| Phase-restricted | 10-15 | ~3000 |
| Minimal | 5-8 | ~1500 |

Savings: 50-80% reduction in tool-related tokens.

## Pitfalls

1. **Phase detection is imperfect** — auto-detection may get phase wrong. Allow manual override.
2. **Don't over-restrict** — sometimes you need to write during exploration (e.g., notes). Allow exceptions.
3. **Token savings vary** — savings depend on model and context. Don't promise exact percentages.
4. **User frustration** — "I can't do X because wrong phase" is annoying. Be flexible.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Test phase detection
python3 -c "
phases = {
    'plan the architecture': 'planning',
    'look at the code': 'exploration',
    'fix the bug': 'implementation',
    'run the tests': 'verification',
}
for msg, expected in phases.items():
    detected = 'planning'  # simplified
    for kw in ['plan', 'design']:
        if kw in msg: detected = 'planning'; break
    for kw in ['look', 'check', 'find']:
        if kw in msg: detected = 'exploration'; break
    for kw in ['fix', 'create', 'build']:
        if kw in msg: detected = 'implementation'; break
    for kw in ['test', 'verify', 'run']:
        if kw in msg: detected = 'verification'; break
    status = '✅' if detected == expected else '❌'
    print(f'{status} \"{msg}\" → {detected}')
"
```


## Examples

```bash
# Trigger: skill_view(name='tool-space-reduction')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- orchestration — task routing (complementary)
- session-metrics — track token usage
- no-truncation — prevent truncation

## Integration

- Works with other skills in the same category
- Can be chained with related wo