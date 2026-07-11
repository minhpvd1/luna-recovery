---
name: loop-detection
description: >
  Detect and break agent loops — repetitive tool calls, stuck patterns,
  infinite retries. Triggers on 'loop detection', 'stuck', 'repeating',
  'infinite loop'.
version: 1.1.0
lifecycle: active
tags: [loop, detection, stuck, retry, breaking]
related_skills: [error-recovery-contract, no-truncation, session-metrics]
tier: 3
priority: 50
pinned: false---

# Loop Detection — Break Agent Loops


## When to Use

- Task matches this skill's domain
- Need specialized approach for: loop detection


## The Problem

Agent tries the same thing repeatedly without progress. Wastes tokens, time, and user patience.

## Loop Patterns

| Pattern | Detection | Break Action |
|---------|-----------|--------------|
| Same tool call × 3+ | Track tool+args | Different approach |
| Edit-verify cycle × 5+ | Track file+changes | Ask user |
| Error-retry × 4+ | Track error type | Escalate |
| Read-write-read-write | Track operations | Consolidate |
| Search-refine-search | Track queries | Use best result |

## Detection Algorithm

```python
from collections import Counter

class LoopDetector:
    def __init__(self, window=5, threshold=3):
        self.history = []
        self.window = window
        self.threshold = threshold
    
    def check(self, tool_name: str, args: dict) -> dict:
        """Check if current call is a loop."""
        key = f"{tool_name}:{hash(str(sorted(args.items())))}"
        self.history.append(key)
        
        # Check recent window
        recent = self.history[-self.window:]
        counts = Counter(recent)
        
        most_common = counts.most_common(1)[0] if counts else (None, 0)
        
        if most_common[1] >= self.threshold:
            return {
                "loop_detected": True,
                "pattern": most_common[0],
                "count": most_common[1],
                "suggestion": "Try a different approach"
            }
        
        return {"loop_detected": False}
```

## Break Strategies

### 1. Different Approach
```
Attempt 1: rg "pattern" .
Attempt 2: rg "pattern" .  # same
Attempt 3: rg "pattern" .  # LOOP DETECTED
→ Break: try grep instead, or search differently
```

### 2. Ask User
```
Attempt 1: edit file.py "old" "new"  # fails
Attempt 2: edit file.py "old" "new"  # fails
Attempt 3: edit file.py "old" "new"  # LOOP DETECTED
→ Break: "I can't find 'old' in the file. Can you check the file content?"
```

### 3. Escalate
```
Attempt 1: npm install  # EACCES
Attempt 2: npm install  # EACCES
Attempt 3: npm install  # LOOP DETECTED
→ Break: escalate to user with diagnosis
```

### 4. Consolidate
```
Read file → edit → read → edit → read → edit  # LOOP
→ Break: make all edits at once, verify at end
```

## Integration

```python
# In advisory hooks (wrap_tool_call)
detector = LoopDetector(window=5, threshold=3)

def wrap_tool_call(tool_name, args):
    check = detector.check(tool_name, args)
    if check["loop_detected"]:
        return {
            "action": "break",
            "message": f"Loop detected: {check['pattern']} × {check['count']}",
            "suggestion": check["suggestion"]
        }
    return {"action": "proceed"}
```

## Detection Algorithm

```python
from collections import Counter

class LoopDetector:
    def __init__(self, window=5, threshold=3):
        self.history = []
        self.window = window
        self.threshold = threshold
    
    def check(self, tool_name: str, args: dict) -> dict:
        key = f"{tool_name}:{hash(str(sorted(args.items())))}"
        self.history.append(key)
        
        recent = self.history[-self.window:]
        counts = Counter(recent)
        most_common = counts.most_common(1)[0] if counts else (None, 0)
        
        if most_common[1] >= self.threshold:
            return {
                "loop_detected": True,
                "pattern": most_common[0],
                "count": most_common[1],
            }
        return {"loop_detected": False}
```

## Pitfalls

1. **False positives** — reading a file 3 times is normal if you're checking different parts. Use args-aware detection.
2. **Legitimate retries** — network timeouts deserve retries. Distinguish transient errors from stuck patterns.
3. **Window size** — too small = false positives. Too large = detects loops too late. 5 is usually right.
4. **Hash collisions** — different args that hash the same = false positive. Use string comparison, not hash.
5. **Breaking too early** — 3 same calls may be intentional (e.g., checking 3 different files with same tool). Check args.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Test loop detection
python3 -c "
from collections import Counter

history = ['tool:a', 'tool:a', 'tool:a']
counts = Counter(history[-3:])
most = counts.most_common(1)[0]
print(f'Pattern: {most[0]}, Count: {most[1]}')
print(f'Loop: {most[1] >= 3}')
"
```


## Examples

```bash
# Trigger: skill_view(name='loop-detection')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- error-recovery-contract — error handling (complementary)
- no-truncation — prevent truncation loops
- session-metrics — track tool call patterns
