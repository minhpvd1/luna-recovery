---
name: code-execution-evolution
description: >
  execute_code tool evolution — 2026 patterns for efficient code execution
  within agent loops. Triggers on 'execute code', 'code execution', 'run code'.
version: 1.2.0
lifecycle: active
tags: [code, execution, patterns, optimization, agent]
related_skills: [think-in-code, no-truncation, session-metrics]
tier: 3
priority: 50
pinned: false---

# Code Execution Evolution — 2026 Patterns

Evolved patterns for using execute_code efficiently within agent loops.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: code execution evolution


## Core Patterns

### Pattern 1: Batch Operations

Instead of multiple tool calls, batch into one execute_code:

```python
# BAD: 5 separate tool calls
# read_file("a.py")
# read_file("b.py")
# read_file("c.py")
# terminal("pytest")
# terminal("ruff check .")

# GOOD: 1 execute_code call
from hermes_tools import read_file, terminal

files = [read_file(f) for f in ["a.py", "b.py", "c.py"]]
test_result = terminal("pytest")
lint_result = terminal("ruff check .")

print(f"Files: {len(files)} read")
print(f"Tests: {test_result['exit_code']}")
print(f"Lint: {lint_result['exit_code']}")
```

### Pattern 2: Filtered Output

Reduce noise before returning to context:

```python
from hermes_tools import terminal

result = terminal("git log --oneline -50")
lines = result["output"].strip().split("\n")
# Filter for relevant commits
relevant = [l for l in lines if "feat" in l or "fix" in l]
print(f"Found {len(relevant)} relevant commits:")
for line in relevant[:10]:
    print(f"  {line}")
```

### Pattern 3: Conditional Chains

```python
from hermes_tools import terminal

# Check condition → branch
status = terminal("git status --porcelain")
if status["output"].strip():
    # Dirty working tree
    terminal("git add -A")
    terminal('git commit -m "auto-save"')
    print("✅ Committed changes")
else:
    print("✅ Clean working tree")
```

### Pattern 4: Data Processing

```python
import json
from hermes_tools import read_file

# Read and process data
data = read_file("data.json")
parsed = json.loads(data["content"])

# Transform
results = [item for item in parsed if item.get("active")]
grouped = {}
for r in results:
    cat = r.get("category", "unknown")
    grouped.setdefault(cat, []).append(r)

# Output summary
for cat, items in grouped.items():
    print(f"{cat}: {len(items)} items")
```

### Pattern 5: Retry Logic

```python
from hermes_tools import terminal
import time

def run_with_retry(cmd, max_attempts=3):
    for attempt in range(max_attempts):
        result = terminal(cmd)
        if result["exit_code"] == 0:
            return result
        if attempt < max_attempts - 1:
            time.sleep(2 ** attempt)
    return result

result = run_with_retry("curl -s https://api.example.com/data")
print(f"Exit: {result['exit_code']}")
```

## Token Savings

| Approach | Tokens |
|----------|--------|
| 5 separate tool calls | ~5000 |
| 1 execute_code with 5 ops | ~1500 |
| Savings | ~70% |

## Limits

| Limit | Value |
|-------|-------|
| Tool calls per script | 50 |
| Timeout | 5 minutes |
| stdout cap | 50KB |

## Pitfalls

1. 50 tool call limit — if script needs >50 calls, split into multiple execute_code.
2. 5 minute timeout — long operations may timeout. Use terminal background for long tasks.
3. Masking — token-like patterns in output may break masking. Use redaction if needed.
4. Error handling — if a tool call fails mid-script, execution continues. Add error checks.
- **Service restart race condition** — wait for port binding before health check. Use exponential backoff.
- **Disk space exhaustion** — check df -h before large operations. Clean up temp files after.

## Verification

```bash
# Test execute_code
python3 -c "
from hermes_tools import terminal
r = terminal('echo hello')
print(f'Test: {r[\"output\"].strip()}')
" 2>/dev/null && echo "✅ execute_code: working"
```


## Examples

```bash
# Load this skill when relevant triggers match
skill_view(name='code-execution-evolution')
# Follow the numbered steps in the skill
# Verify results after each major step
```

## Cross-References

- think-in-code — when to use execute_code
- no-truncation — prevent truncation in code execution
- session-metrics — track token savings

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

