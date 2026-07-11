---
name: ecc-cmd-feature-dev
description: >
  Guided feature development with codebase understanding — explore existing
  patterns, implement following conventions, and verify integration.
  Triggers on 'implement feature', 'add feature', 'new feature', 'build feature'.
version: 1.1.0
lifecycle: active
tags: [feature, development, codebase, tdd, implementation]
related_skills: [systematic-debugging, orchestration, test-driven-development]
tier: 3
priority: 50
pinned: false---

# Feature Development Workflow

A structured feature-development workflow that emphasizes understanding existing code before writing new code.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: ecc cmd feature dev


## Phases

```
Discovery → Exploration → Clarify → Design → Implement → Review → Summary
```

### Phase 1: Discovery

Read the feature request carefully. Extract:
- **Requirements** — what must work
- **Constraints** — what must NOT break
- **Acceptance criteria** — how to verify success
- **Ambiguities** — what needs clarification

### Phase 2: Codebase Exploration

```bash
# Find related files
rg -l "related_term" --type py  # or js, ts, etc.

# Trace execution paths
rg "function_name" -n --context 3

# Understand project structure
tree -L 2 -I 'node_modules|__pycache__|.git' --dirsfirst

# Check existing patterns
rg "similar_feature" -n --context 5
```

Key questions:
- How are similar features structured?
- What conventions does the codebase follow?
- Where are the integration points?
- What testing patterns are used?

### Phase 3: Clarifying Questions

Present findings from exploration. Ask:
1. "I found [pattern X] in the codebase. Should the new feature follow the same pattern?"
2. "The existing [module Y] handles [similar thing]. Should I extend it or create new?"
3. "Edge case: what happens when [scenario Z]?"

Wait for user response before proceeding.

### Phase 4: Architecture Design

```
FEATURE: [name]
├── Files to create: [list]
├── Files to modify: [list]
├── New dependencies: [list]
├── Tests needed: [list]
└── Integration points: [list]
```

Get approval before implementing.

### Phase 5: Implementation

Follow TDD cycle:
1. Write failing test
2. Implement minimal code
3. Verify test passes
4. Refactor if needed
5. Repeat

```bash
# Python
pytest tests/test_new_feature.py -v

# Node.js
npm test -- --grep "new feature"

# General
make test
```

### Phase 6: Quality Review

```bash
# Lint
ruff check .  # Python
eslint .       # JS/TS

# Type check
mypy .         # Python
tsc --noEmit   # TypeScript

# Security
bandit -r . -ll  # Python
npm audit         # Node.js
```

### Phase 7: Summary

```
FEATURE SUMMARY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ Created: [files]
✅ Modified: [files]
✅ Tests: [N/N passing]
⚠️ Follow-up: [items]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Pitfalls

1. **Skip exploration, regret later** — the #1 cause of rework. Spend 30% of time exploring, 70% implementing. Not the reverse.
2. **"Simple" features are dangerous** — simple features often have the most hidden assumptions. ALWAYS explore first.
3. **Big bang implementation** — don't write 500 lines then test. Write 50 lines, test, write 50 more.
4. **Ignore existing patterns** — "I'll just do it differently" creates inconsistency. Follow the codebase's conventions even if you disagree.
5. **No acceptance criteria** — if you can't describe "done" in one sentence, you don't understand the feature yet.
6. **Test the happy path only** — edge cases are where bugs live. Test: empty input, null, very large input, concurrent access, network failure.
7. **Coupling to internals** — depend on interfaces, not implementations. Feature should work even if underlying module changes internals.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Skill validation
grep -q "name: ecc-cmd-feature-dev" ~/.hermes/skills/software-development/ecc-cmd-feature-dev/SKILL.md && echo "✅ skill: valid"

# Check related skills exist
for skill in systematic-debugging orchestration test-driven-development; do
    find ~/.hermes/skills -name "SKILL.md" -path "*/$skill/*" > /dev/null && echo "✅ $skill: found" || echo "⚠️ $skill: missing"
done
```


## Examples

```bash
# Trigger: skill_view(name='ecc-cmd-feature-dev')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- systematic-debugging — when implementation fails, debug systematically
- orchestration — routing decisions (Direct vs File-Orch mode)
- test-driven-development — TDD cycle for implementation phase
- verify-before-edit — verify file state before modifying
