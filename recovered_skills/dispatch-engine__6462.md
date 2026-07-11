---
name: dispatch-engine
description: >
  Master dispatch framework — classify task, select approach, route to
  appropriate handler. Triggers on 'dispatch', 'classify task', 'route task'.
version: 1.2.0
lifecycle: active
tags: [dispatch, classify, route, framework, orchestration]
related_skills: [orchestration, specialist-role-routing, dispatch-engine]
tier: 3
priority: 50
pinned: false---

# Dispatch Engine — Master Task Router

Classify tasks and route to appropriate handlers.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: dispatch engine


## Classification Dimensions

| Dimension | Options |
|-----------|---------|
| Complexity | Simple / Medium / Complex |
| Type | Code / Research / Writing / Data / Config |
| Urgency | Low / Medium / High / Critical |
| Scope | Single file / Multiple files / Project-wide |

## Routing Matrix

```
Task arrives
  → STEP 0: SCAN EXISTING (skill library + tools + MCP)
     → Có skill/tool phù hợp? → DÙNG NGAY, KHÔNG tự tạo
     → Không có? → tiếp tục classify
  → Classify: complexity + type + urgency + scope
  → Select mode:
    Simple + Single file → Direct execution
    Medium + Multiple files → File orchestration
    Complex + Project-wide → Full orchestration
    High urgency → Fast path (skip planning)
  → Route to specialist
  → Execute
  → Verify
```

## Mode Selection

| Mode | When | Overhead |
|------|------|----------|
| Direct | Simple, single tool | Minimal |
| File-Orch | Medium, multi-file | Low |
| Full-Orch | Complex, multi-step | Medium |
| Parallel | Independent subtasks | High |

## Classification Rules

```python
def classify_task(task: str) -> dict:
    """Classify task by multiple dimensions."""
    complexity = "simple"
    if len(task) > 200 or "and" in task.lower():
        complexity = "complex"
    elif len(task) > 50:
        complexity = "medium"
    
    task_type = "unknown"
    keywords = {
        "code": ["code", "function", "class", "implement", "fix", "bug"],
        "research": ["research", "find", "search", "compare", "analyze"],
        "writing": ["write", "draft", "document", "explain"],
        "data": ["data", "csv", "json", "process", "transform"],
        "config": ["config", "setup", "install", "configure"],
    }
    for t, kws in keywords.items():
        if any(kw in task.lower() for kw in kws):
            task_type = t
            break
    
    return {"complexity": complexity, "type": task_type}
```

## Dispatch Rules

```python
def dispatch_task(task: dict) -> dict:
    """Dispatch task to appropriate handler."""
    
    # Step 1: Classify
    classification = classify_task(task)
    
    # Step 2: Select mode
    mode = select_mode(classification)
    
    # Step 3: Route to specialist
    specialist = select_specialist(classification)
    
    # Step 4: Execute
    result = execute_with_specialist(task, specialist, mode)
    
    # Step 5: Verify
    verification = verify_result(result, task)
    
    return {
        "classification": classification,
        "mode": mode,
        "specialist": specialist,
        "result": result,
        "verification": verification,
    }
```

## Mode Selection Rules

```
IF task.complexity == "simple" AND task.scope == "single_file":
    → MODE: Direct execution
    → Skip planning, execute directly

ELIF task.complexity == "medium" AND task.scope == "multiple_files":
    → MODE: File orchestration
    → Plan file changes, execute sequentially

ELIF task.complexity == "complex" AND task.scope == "project_wide":
    → MODE: Full orchestration
    → Full planning, phased execution

ELIF task.urgency == "high":
    → MODE: Fast path
    → Skip planning, execute immediately

ELSE:
    → MODE: Standard
    → Plan → Execute → Verify
```

## Classification Examples

```
"Fix the typo in README.md"
  → complexity: simple
  → type: writing
  → scope: single_file
  → mode: Direct

"Add authentication to the API"
  → complexity: complex
  → type: code
  → scope: multiple_files
  → mode: Full orchestration

"Research best database for our use case"
  → complexity: medium
  → type: research
  → scope: single_file
  → mode: File orchestration

"Production is down, fix it now!"
  → complexity: complex
  → type: code
  → urgency: high
  → mode: Fast path
```

## Error Handling in Dispatch

```python
def dispatch_with_error_handling(task: dict) -> dict:
    """Dispatch with automatic error recovery."""
    try:
        return dispatch_task(task)
    except ClassificationError:
        # Can't classify → use default specialist
        return execute_with_specialist(task, "generalist", "standard")
    except SpecialistError:
        # Specialist failed → try fallback
        return execute_with_fallback(task)
    except VerificationError:
        # Verification failed → retry with different approach
        return dispatch_task(task)  # Will be caught by loop detection
```

## Pitfalls

1. **KHÔNG tự tạo khi đã có** — Scan skills/tools/MCP TRƯỚC khi bắt tay vào. 210+ skills + 39 tools + 4 MCP = đủ cho MỌI task. CEO = điều phối + khai thác, KHÔNG phải coder tự tay. (HM feedback 2026-06-22)
2. Mis-classification — wrong classification leads to wrong approach. Verify classification before routing.
3. Over-engineering — simple tasks don't need full dispatch. Direct execution is often best.
4. Classification overhead — spending 30 seconds classifying a 10-second task is wasteful.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Test classification
python3 -c "
tasks = [
    ('Fix the login bug', 'code', 'medium'),
    ('Research AI models', 'research', 'medium'),
    ('Write README', 'writing', 'simple'),
]
for task, expected_type, _ in tasks:
    print(f'{task} → type={expected_type}')
"
```


## Examples

```bash
# Trigger: skill_view(name='dispatch-engine')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- orchestration — task routing and mode selection
- specialist-role-routing — specialist approach selection

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

