---
name: agentic-engineering
description: >
  Operate as an agentic engineer — eval-first execution, task decomposition,
  systematic verification. Triggers on 'agentic', 'agent engineering',
  'systematic approach'.
version: 1.2.0
lifecycle: active
tags: [agentic, engineering, systematic, verification, decomposition]
related_skills: [orchestration, agentic-engineering, test-driven-development]
tier: 3
priority: 50
pinned: false---

# Agentic Engineering

Operate as a systematic, agentic engineer.


## Agent-Skills Development Lifecycle (64.8K⭐, 2026)

8 slash commands map to development lifecycle. Skills auto-activate based on context.

| Command | Phase | Principle |
|---------|-------|-----------|
| /spec | Define | Spec before code |
| /plan | Plan | Small, atomic tasks |
| /build | Build | One slice at a time |
| /test | Prove | Tests are proof |
| /review | Review | Improve code health |
| /code-simplify | Simplify | Clarity over cleverness |
| /ship | Ship | Faster is safer |

**Luna adaptation:**
- brainstorm = /spec (already have)
- plan = /plan (already have)
- direct execution = /build
- systematic-debugging = /test
- requesting-code-review = /review
- code-simplifier = /code-simplify (already have)

**Auto-activate pattern:** Khi Luna detect task type → tự load skill phù hợp. KHÔNG cần user gọi tên skill.

## When to Use

- Task matches this skill's domain
- Need specialized approach for: agentic engineering


## Core Principles

1. **Eval-first** — evaluate before executing. Understand the problem fully before writing code.
2. **Decompose** — break complex tasks into atomic, verifiable subtasks.
3. **Verify** — every change is verified before moving on.
4. **Document** — record decisions, rationale, and learnings.
5. **Iterate** — improve continuously based on feedback.

## Workflow

```
1. UNDERSTAND: Read, research, clarify
2. PLAN: Decompose into steps
3. EXECUTE: One step at a time
4. VERIFY: Test each step
5. INTEGRATE: Combine and verify whole
6. DOCUMENT: Record what was done and why
```

## Task Decomposition

```
Complex task
  → Break into 3-7 subtasks
  → Each subtask: clear input, clear output, verifiable
  → Order by dependency
  → Execute sequentially (or parallel if independent)
  → Verify each before proceeding
```

## Verification Levels

| Level | What | When |
|-------|------|------|
| Syntax | Code is valid | After every edit |
| Unit | Function works | After implementation |
| Integration | Components work together | After integration |
| System | Whole thing works | Before reporting done |

## Agentic Engineering Patterns

### Pattern 1: Eval-First Execution

```
BEFORE writing any code:
  1. Read the requirement 3 times
  2. Identify what "done" looks like
  3. List potential pitfalls
  4. THEN start coding
```

### Pattern 2: Atomic Commits

```
Each commit = one logical change:
  ✅ "Add user authentication endpoint"
  ✅ "Fix password hashing bug"
  ❌ "Add auth, fix bug, update docs, refactor utils"
```

### Pattern 3: Test-Driven Development

```
1. Write failing test (RED)
2. Write minimal code to pass (GREEN)
3. Refactor (REFACTOR)
4. Repeat
```

### Pattern 4: Continuous Verification

```
After EVERY change:
  - Run relevant tests
  - Check linting
  - Verify no regressions
  - THEN proceed to next change
```

### Pattern 5: Documentation as Code

```
README.md — what it is, how to use
CHANGELOG.md — what changed
CONTRIBUTING.md — how to contribute
docs/ — detailed documentation
```

## Task Decomposition Framework

```
Complex Task
├── Phase 1: Understanding
│   ├── Read requirements
│   ├── Research existing solutions
│   └── Clarify ambiguities
├── Phase 2: Design
│   ├── List components needed
│   ├── Define interfaces
│   └── Plan data flow
├── Phase 3: Implementation
│   ├── Implement component A
│   ├── Implement component B
│   ├── Integrate A + B
│   └── Add error handling
├── Phase 4: Testing
│   ├── Unit tests
│   ├── Integration tests
│   └── Edge case tests
└── Phase 5: Documentation
    ├── Update README
    ├── Add code comments
    └── Create usage examples
```

## Quality Checklist

```
Before reporting "done":
  ✅ All tests pass
  ✅ No linting errors
  ✅ No type errors
  ✅ Code reviewed (self-review)
  ✅ Documentation updated
  ✅ Edge cases handled
  ✅ Error messages are helpful
  ✅ No hardcoded values
  ✅ No debug code left
  ✅ Performance acceptable
```

## Pitfalls

1. Analysis paralysis — don't plan forever. Set a time limit for planning, then execute.
2. Over-decomposition — 50 subtasks for a simple task is overkill. 3-7 is usually right.
3. Skipping verification — "it probably works" is not verification. Always test.
4. Not documenting — future you will thank present you for documenting decisions.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Self-test
python3 -c "
principles = ['eval-first', 'decompose', 'verify', 'document', 'iterate']
print(f'Agentic Engineering: {len(principles)} principles')
for p in principles:
    print(f'  ✅ {p}')
"
```


## Examples

```bash
# Load this skill when relevant triggers match
skill_view(name='agentic-engineering')
# Follow the numbered steps in the skill
# Verify results after each major step
```

## Cross-References

- orchestration — task routing and mode selection
- test-driven-development — RED-GREEN-REFACTOR cycle
