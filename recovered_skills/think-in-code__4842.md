---
name: think-in-code
description: >
  Use execute_code for complex logic — multi-step calculations, data
  transformation, conditional branching. Triggers on 'think in code',
  'execute_code', 'complex logic', 'multi-step'.
version: 1.1.0
lifecycle: active
tags: [code, execution, logic, calculation, data]
related_skills: [code-execution-evolution, orchestration]
tier: 3
priority: 50
pinned: false---

# Think in Code

Use `execute_code` for complex logic that exceeds simple tool calls.

## When to Think in Code

| Situation | Why Code |
|-----------|----------|
| Multi-step calculation | Math across 5+ steps |
| Data transformation | Filter, map, reduce |
| Conditional branching | if/else logic |
| Loop processing | Iterate over collections |
| File processing | Read, transform, write |
| API chaining | Multiple calls with dependencies |

## When NOT to Think in Code

| Situation | Why Not |
|-----------|---------|
| Simple read/write | Use `read_file`/`write_file` |
| Single command | Use `terminal` |
| Web search | Use `web_search` |
| File edit | Use `patch` |

## Patterns

### Pattern 1: Data Pipeline

```python
from hermes_tools import terminal, read_file

# Read data
data = read_file("data.csv")
lines = data["content"].split("\n")

# Transform
results = []
for line in lines[1:]:  # skip header
    parts = line.split(",")
    if len(parts) >= 3:
        results.append({
            "name": parts[0],
            "value": float(parts[1]),
            "category": parts[2],
        })

# Aggregate
by_category = {}
for r in results:
    cat = r["category"]
    by_category.setdefault(cat, []).append(r["value"])

for cat, values in by_category.items():
    print(f"{cat}: avg={sum(values)/len(values):.1f}, count={len(values)}")
```

### Pattern 2: Conditional Processing

```python
from hermes_tools import terminal

# Check multiple conditions
result = terminal("git status --porcelain")
files = result["output"].strip().split("\n")

if not files or files == [""]:
    print("✅ Clean working tree")
else:
    modified = [f for f in files if f.startswith(" M")]
    added = [f for f in files if f.startswith("A")]
    untracked = [f for f in files if f.startswith("??")]
    
    print(f"Modified: {len(modified)}")
    print(f"Added: {len(added)}")
    print(f"Untracked: {len(untracked)}")
    
    if modified:
        print("\nModified files:")
        for f in modified:
            print(f"  {f[3:]}")
```

### Pattern 3: Multi-Step Verification

```python
from hermes_tools import terminal

checks = [
    ("git --version", "Git installed"),
    ("node --version", "Node installed"),
    ("python3 --version", "Python installed"),
    ("docker info", "Docker running"),
]

results = []
for cmd, desc in checks:
    r = terminal(cmd)
    status = "✅" if r["exit_code"] == 0 else "❌"
    results.append(f"{status} {desc}")

print("\n".join(results))
```

## execute_code Limits

| Limit | Value |
|-------|-------|
| Tool calls per script | 50 |
| Timeout | 5 minutes |
| stdout cap | 50KB |

## When to Use execute_code

| Situation | Why Code |
|-----------|----------|
| Multi-step calculation | Math across 5+ steps |
| Data transformation | Filter, map, reduce |
| Conditional branching | if/else logic |
| Loop processing | Iterate over collections |
| File processing | Read, transform, write |
| API chaining | Multiple calls with dependencies |

## Pitfalls

1. **Don't use for simple tasks** — `read_file` + `patch` is faster than `execute_code` for simple edits.
2. **50 tool call limit** — execute_code has a 50 tool call limit per script. Split large operations.
3. **5 minute timeout** — long-running operations may timeout. Use `terminal` background for long tasks.
4. **Import from hermes_tools** — use `from hermes_tools import ...` for tool access within execute_code.
5. **Print results** — always `print()` your results. The last printed output is what gets returned.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Test execute_code works
python3 -c "
from hermes_tools import terminal
r = terminal('echo hello')
print(f'Test result: {r[\"output\"].strip()}')
" 2>/dev/null && echo "✅ execute_code: working" || echo "⚠️ execute_code: not available"
```


## Examples

```bash
# Load this skill when relevant triggers match
skill_view(name='think-in-code')
# Follow the numbered steps in the skill
# Verify results after each major step
```

## Cross-References

- code-execution-evolution — advanced execute_code patterns
- orchestration — task routing (when to use code vs other tools)

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

