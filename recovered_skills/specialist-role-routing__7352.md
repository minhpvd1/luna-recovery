---
name: specialist-role-routing
description: >
  Route each task to a specialist approach. Never use generic agent for
  specialized tasks. Match task type to expert methodology. Triggers on
  'specialist', 'role routing', 'task routing', 'expert approach'.
version: 1.2.0
lifecycle: active
tags: [routing, specialist, roles, dispatch, task]
related_skills: [dispatch-engine, orchestration, specialist-role-routing]
tier: 3
priority: 50
pinned: false---

# Specialist Role Routing

Route tasks to specialist approaches based on task type. Each task type has an expert methodology that produces better results than a generic approach.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: specialist role routing


## Role Matrix

| Task Type | Specialist Role | Approach | Key Tools |
|-----------|----------------|----------|-----------|
| Code review | Security Reviewer | OWASP checklist + auth review | security-review, agentshield |
| Bug fix | Debugger | 5-phase root cause analysis | systematic-debugging |
| Feature | Architect | Design-first, then implement | brainstorm, plan, tdd |
| Research | Researcher | Multi-source evidence chain | do, chom, deep-research |
| Writing | Editor | Structure + clarity + audience | humanizer, presentation-style |
| Data analysis | Analyst | Statistical rigor + visualization | jupyter, pandas |
| Deploy | SRE | Rollback plan + monitoring | docker, system-resilience |
| Debugging | Inspector | Systematic investigation | systematic-debugging, error-recovery |

## Routing Logic

Step 1: Classify the task. Read the user request and determine the task type. Common signals: keywords (review, fix, build, research, write, deploy), file types (code, docs, config), context (error messages, feature requests).

Step 2: Select specialist. Map task type to specialist role from the matrix above.

Step 3: Load specialist tools. Load the skills associated with the specialist role. These skills contain domain-specific patterns, checklists, and workflows.

Step 4: Execute with specialist methodology. Follow the specialist approach, not a generic workflow. Use domain-specific checks and validations.

## Benefits

Quality improvement: Specialist tools include domain-specific checks that generic approaches miss. Fewer mistakes: Each specialist has a checklist of common pitfalls for their domain. Faster execution: No wasted time on irrelevant checks. Consistency: Same approach for same task type across all sessions.

## Hybrid Tasks

Some tasks span multiple types. Example: "Fix this bug and add a test" is both debugging and feature development. In these cases, apply the primary specialist first (debugger for the fix), then the secondary (architect for the test design).

## Detailed Role Specifications

### Security Reviewer Role

```
INPUT: Code change (diff, PR, commit)
PROCESS:
  1. Check OWASP Top 10 patterns
  2. Scan for hardcoded secrets
  3. Validate input sanitization
  4. Check authentication/authorization
  5. Review error handling (no info leakage)
  6. Verify logging (no sensitive data logged)
OUTPUT: Security assessment with severity ratings
```

### Debugger Role

```
INPUT: Bug report (error message, steps to reproduce)
PROCESS:
  1. Reproduce the bug
  2. Identify root cause (5-phase analysis)
  3. Check for similar patterns in codebase
  4. Propose minimal fix
  5. Verify fix doesn't introduce regressions
OUTPUT: Root cause + fix + test
```

### Architect Role

```
INPUT: Feature request (requirements, constraints)
PROCESS:
  1. Clarify requirements (brainstorm)
  2. Research existing patterns
  3. Design solution (multiple options)
  4. Evaluate trade-offs
  5. Create implementation plan
OUTPUT: Design doc + implementation plan
```

### Researcher Role

```
INPUT: Research question
PROCESS:
  1. Define scope and keywords
  2. Search multiple sources (web, papers, code)
  3. Extract key findings
  4. Synthesize into structured answer
  5. Cite sources
OUTPUT: Research report with evidence chain
```

## Role Selection Algorithm

```python
def select_role(task_description: str, context: dict) -> str:
    """Select the best specialist role for a task."""
    
    # Keyword-based classification
    keywords = {
        "security_reviewer": ["review", "security", "vulnerability", "auth", "injection"],
        "debugger": ["bug", "error", "crash", "fail", "broken", "fix"],
        "architect": ["design", "architecture", "feature", "build", "create", "implement"],
        "researcher": ["research", "find", "compare", "analyze", "investigate"],
        "editor": ["write", "document", "explain", "describe", "summarize"],
        "analyst": ["data", "analyze", "metrics", "statistics", "visualize"],
        "sre": ["deploy", "release", "monitor", "scale", "infrastructure"],
    }
    
    task_lower = task_description.lower()
    scores = {}
    
    for role, role_keywords in keywords.items():
        score = sum(1 for kw in role_keywords if kw in task_lower)
        if score > 0:
            scores[role] = score
    
    if not scores:
        return "generalist"  # Default role
    
    return max(scores, key=scores.get)
```

## Hybrid Task Handling

When a task spans multiple roles:

```
Task: "Fix the security vulnerability in the auth module and add tests"

Primary role: Debugger (fix the vulnerability)
Secondary role: Security Reviewer (verify the fix is secure)
Tertiary role: Architect (design the test strategy)

Execution order:
  1. Debugger: identify and fix the vulnerability
  2. Security Reviewer: verify the fix is secure
  3. Architect: design test cases
  4. Implementer: write the tests
```

## Role Performance Metrics

| Metric | How to Measure |
|--------|---------------|
| Accuracy | Did the role produce correct output? |
| Completeness | Did the role cover all aspects? |
| Efficiency | How many tokens/steps did it take? |
| User satisfaction | Did the user approve the result? |

## Pitfalls

1. Over-routing — not every task needs a specialist. Simple tasks like reading a file or listing directories should use direct approach.
2. Wrong classification — misclassifying a task leads to wrong specialist. Take time to classify correctly before routing.
3. Rigidity — some tasks do not fit neatly into categories. Allow hybrid approaches when needed.
4. Tool overhead — loading specialist tools adds tokens to context. Only load tools that are actually needed for the task.
5. User preference — some users prefer certain approaches. Respect user preferences over default routing.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

Test routing with sample tasks of each type. Verify each task routes to the correct specialist. Test edge cases: ambiguous tasks, hybrid tasks, simple tasks that should not be over-routed.


## Examples

```bash
# Trigger: skill_view(name='specialist-role-routing')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- dispatch-engine — master dispatch framework
- orchestration — task routing and mode selection

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

