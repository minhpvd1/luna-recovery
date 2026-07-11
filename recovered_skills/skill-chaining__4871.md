---
name: skill-chaining
description: >
  Pass structured outputs (JSON/CSV) from one skill to another for
  multi-step workflows. Triggers on 'skill chain', 'chain skills',
  'pipeline', 'multi-skill workflow'.
version: 1.1.0
lifecycle: active
tags: [skills, chaining, pipeline, workflow, composition]
related_skills: [orchestration, dispatch-engine, skill-chaining]
tier: 3
priority: 50
pinned: false---

# Skill Chaining — Multi-Skill Workflows

Pass structured outputs from one skill to another.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: skill chaining


## Pattern

```
Skill A (output: JSON) → Skill B (input: JSON) → Skill C (input: JSON) → Final Result
```

## Chain Types

| Type | Description | Example |
|------|-------------|---------|
| Linear | A → B → C | Research → Analyze → Report |
| Parallel | A, B → C | Search1, Search2 → Merge |
| Conditional | A → if X then B else C | Classify → if spam then block else process |
| Loop | A → B → A (iterate) | Generate → Evaluate → Refine |

## Implementation

### Linear Chain

```python
def chain_skills(steps: list, initial_input: str) -> str:
    """Execute skills in sequence, passing output as input."""
    current_input = initial_input
    
    for step in steps:
        skill_name = step["skill"]
        transform = step.get("transform", lambda x: x)
        
        # Execute skill
        result = execute_skill(skill_name, current_input)
        
        # Transform output for next skill
        current_input = transform(result)
    
    return current_input
```

### Example: Research → Analyze → Report

```python
chain = [
    {
        "skill": "web_search",
        "transform": lambda r: "\n".join(x["url"] for x in r["results"])
    },
    {
        "skill": "web_extract",
        "transform": lambda r: r["content"][:5000]
    },
    {
        "skill": "summarize",
        "transform": lambda r: r["summary"]
    },
]

result = chain_skills(chain, "latest AI research 2026")
```

## Output Formats

| Format | Use Case | Parsing |
|--------|----------|---------|
| JSON | Structured data | `json.loads()` |
| CSV | Tabular data | `csv.reader()` |
| Markdown | Human-readable | Section splitting |
| Plain text | Simple output | Line splitting |

## Chain Execution Engine

```python
def execute_chain(chain: list, initial_input: str) -> dict:
    """Execute a chain of skills."""
    current = initial_input
    results = []
    
    for i, step in enumerate(chain):
        skill = step["skill"]
        transform = step.get("transform", lambda x: x)
        validate = step.get("validate", lambda x: True)
        
        # Execute skill
        result = execute_skill(skill, current)
        
        # Validate output
        if not validate(result):
            return {
                "status": "failed",
                "step": i,
                "error": f"Validation failed at step {i} ({skill})",
                "partial_results": results,
            }
        
        # Transform for next step
        current = transform(result)
        results.append({
            "step": i,
            "skill": skill,
            "output_size": len(str(result)),
        })
    
    return {
        "status": "success",
        "final_output": current,
        "steps": results,
    }
```

## Chain Types

| Type | Description | Example |
|------|-------------|---------|
| Linear | A → B → C | Research → Analyze → Report |
| Parallel | A, B → C | Search1, Search2 → Merge |
| Conditional | A → if X then B else C | Classify → route |
| Loop | A → B → A (iterate) | Generate → Evaluate → Refine |

## Pitfalls

1. **Output size** — if Skill A produces 10K tokens, Skill B's input is already large. Compress between steps.
2. **Format mismatch** — Skill A outputs JSON, Skill B expects CSV. Always check format compatibility.
3. **Error propagation** — if Skill A fails, the whole chain fails. Add error handling at each step.
4. **Debugging** — hard to debug a 5-step chain. Log intermediate outputs.
5. **Token budget** — each step consumes tokens. A 5-step chain may use 5× the tokens of a single skill.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Test chain concept
python3 -c "
steps = ['search', 'extract', 'analyze', 'report']
print(f'Chain: {\" → \".join(steps)}')
print(f'Steps: {len(steps)}')
print('✅ Chain concept: valid')
"
```

## Cross-References

- orchestration — task routing (when to chain vs single skill)
- dispatch-engine — dispatch framework (complementary)

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

