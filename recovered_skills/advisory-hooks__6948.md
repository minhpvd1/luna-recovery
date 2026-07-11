---
name: advisory-hooks
description: >
  Prompt-based hooks for safety checks, context injection, and validation.
  before_model, wrap_tool_call, after_model hook points. Triggers on
  'hooks', 'advisory hooks', 'wrap tool', 'before model'.
version: 1.2.0
lifecycle: active
tags: [hooks, advisory, safety, validation, injection]
related_skills: [safety-guard, gateguard, verify-before-edit]
tier: 3
priority: 50
pinned: false---

# Advisory Hooks — Prompt-Based Safety Hooks

Inject safety checks, context, and validation at key execution points.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: advisory hooks


## Hook Points

| Hook | When | Purpose |
|------|------|---------|
| before_model | Before LLM call | Inject context, check state |
| wrap_tool_call | Before/after tool | Validate args, check safety |
| after_model | After LLM call | Validate output, log |

## wrap_tool_call Hook

Called before every tool invocation. Use for:
- Block destructive commands (rm -rf /)
- Verify file exists before edit
- Check permissions before write
- Log tool calls for audit

Logic: Parse tool_name + args. If dangerous pattern matched, return blocked=True with reason. Otherwise return blocked=False.

## before_model Hook

Called before LLM inference. Use for:
- Inject system state into context
- Add relevant memory facts
- Check conversation length (consolidate if too long)

Logic: Get current state, prepend to messages array.

## after_model Hook

Called after LLM inference. Use for:
- Validate output doesn't contain secrets
- Check output format matches expectations
- Log response for quality tracking

Logic: Scan response for patterns (secrets, PII). Redact if found.

## Hook Registration

Hooks are registered in config.yaml under hooks: section. Each hook has name and enabled fields.

## Safety Patterns

| Pattern | Detection | Action |
|---------|-----------|--------|
| rm -rf / | Command contains destructive path | Block |
| Secret in output | Regex matches API key pattern | Redact |
| File not found | os.path.exists returns False | Block edit |
| Infinite loop | Same tool call 3+ times | Warn |

## Hook Implementation Examples

### wrap_tool_call — Destructive Command Blocker

```python
import re

DESTRUCTIVE_PATTERNS = [
    (r'rm\s+-rf\s+/', "Recursive delete of root"),
    (r'rm\s+-rf\s+~', "Recursive delete of home"),
    (r'rm\s+-rf\s+\*', "Recursive delete of all"),
    (r'DROP\s+TABLE', "Database table deletion"),
    (r'DROP\s+DATABASE', "Database deletion"),
    (r'TRUNCATE', "Table truncation"),
    (r'git\s+push\s+.*--force', "Force push"),
    (r'git\s+reset\s+--hard', "Hard reset"),
    (r'sudo\s+rm', "Root delete"),
    (r'chmod\s+777', "Dangerous permissions"),
]

def wrap_tool_call(tool_name: str, args: dict) -> dict:
    """Hook called before every tool invocation."""
    
    if tool_name in ("terminal", "bash"):
        cmd = args.get("command", "")
        
        for pattern, description in DESTRUCTIVE_PATTERNS:
            if re.search(pattern, cmd, re.IGNORECASE):
                return {
                    "blocked": True,
                    "reason": f"Destructive command detected: {description}",
                    "command": cmd,
                    "pattern": pattern,
                    "suggestion": "Use a safer alternative or ask user for confirmation"
                }
    
    # Allow the tool call
    return {"blocked": False}
```

### wrap_tool_call — File State Verifier

```python
import os
import hashlib

def verify_file_before_edit(filepath: str, old_string: str) -> dict:
    """Verify file state before editing."""
    
    if not os.path.exists(filepath):
        return {
            "blocked": True,
            "reason": f"File not found: {filepath}",
            "suggestion": "Check the file path and retry"
        }
    
    with open(filepath, 'r') as f:
        content = f.read()
    
    if old_string not in content:
        return {
            "blocked": True,
            "reason": f"old_string not found in {filepath}",
            "suggestion": "File may have changed. Re-read the file and retry."
        }
    
    content_hash = hashlib.sha256(content.encode()).hexdigest()[:16]
    return {"blocked": False, "hash": content_hash}
```

### before_model — Context Injector

```python
def before_model(messages: list) -> list:
    """Inject context before LLM call."""
    
    # Get system state
    state = {
        "disk_usage": get_disk_usage(),
        "memory_usage": get_memory_usage(),
        "git_status": get_git_status(),
    }
    
    # Inject as system message
    messages.insert(0, {
        "role": "system",
        "content": f"System state: {state}"
    })
    
    return messages
```

### after_model — Output Validator

```python
import re

SECRET_PATTERNS = [
    r'sk-[a-zA-Z0-9]{48}',      # OpenAI API key
    r'ghp_[a-zA-Z0-9]{36}',      # GitHub PAT
    r'AKIA[0-9A-Z]{16}',         # AWS access key
    r'xoxb-[a-zA-Z0-9-]+',       # Slack bot token
]

def after_model(response: str) -> str:
    """Validate model output."""
    
    for pattern in SECRET_PATTERNS:
        if re.search(pattern, response):
            # Redact the secret
            response = re.sub(pattern, '[REDACTED]', response)
    
    return response
```

## Hook Registration

```yaml
# In Hermes config.yaml
hooks:
  wrap_tool_call:
    - name: destructive_blocker
      enabled: true
    - name: file_verifier
      enabled: true
  before_model:
    - name: context_injector
      enabled: true
  after_model:
    - name: output_validator
      enabled: true
```

## Pitfalls

1. Performance — hooks add latency to every tool call. Keep logic fast (under 10ms).
2. False positives — over-aggressive blocking frustrates users. Be selective about what you block.
3. Hook order — hooks execute in registration order. Safety hooks should run first.
4. Bypass risk — users can disable hooks. Do not rely solely on hooks for critical safety.
5. Error handling — if a hook itself throws an error, the tool call should proceed (fail-open for availability).
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

Check that hook functions exist and are callable. Test with known-dangerous input to verify blocking works. Test with safe input to verify no false positives.


## Examples

```bash
# Trigger: skill_view(name='advisory-hooks')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- safety-guard — destructive operation prevention
- gateguard — fact-forcing gate (read before write)
- verify-before-edit — hash-anchored file verification

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

