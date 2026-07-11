---
name: ecc-cmd-learn
description: >
  Extract reusable patterns from the current session and save as skills.
  Triggers on 'learn', 'extract pattern', 'save as skill', 'what did we learn'.
version: 1.1.0
lifecycle: active
tags: [learning, extraction, patterns, skills]
related_skills: [continuous-learning-v2, hermes-evolve, skill_manage]
tier: 3
priority: 50
pinned: false---

# /learn — Extract Reusable Patterns

Analyze the current session and extract any patterns worth saving as skills.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: ecc cmd learn


## Trigger

Run `/learn` at any point during a session when you've solved a non-trivial problem.

## What to Extract

### 1. Error Resolution Patterns

```
ERROR: [what error occurred]
ROOT CAUSE: [why it happened]
FIX: [what fixed it]
REUSABLE: [yes/no — would this help in similar situations?]
```

### 2. Workflow Patterns

```
WORKFLOW: [name]
STEPS: [numbered list]
TOOLS USED: [list]
TIME TAKEN: [estimate]
REUSABLE: [yes/no]
```

### 3. Configuration Patterns

```
CONFIG: [what was configured]
BEFORE: [old state]
AFTER: [new state]
COMMANDS: [exact commands used]
REUSABLE: [yes/no]
```

### 4. Integration Patterns

```
INTEGRATION: [what connected to what]
METHOD: [API/CLI/MCP/file/etc]
GOTCHAS: [issues encountered]
REUSABLE: [yes/no]
```

## Extraction Process

```
1. Scan session for:
   - Errors encountered and resolved
   - Multi-step workflows (>3 steps)
   - Configuration changes
   - Tool combinations that worked well
   - Patterns that would save time next time

2. For each pattern found:
   - Is it specific to this session or reusable?
   - Does a similar skill already exist?
   - Is the pattern stable (not a one-off)?

3. If reusable and no existing skill covers it:
   - Create skill with skill_manage(action='create')
   - Include: trigger, steps, pitfalls, verification
   - Add cross-references to related skills

4. If existing skill could be improved:
   - Patch with skill_manage(action='patch')
   - Add new pitfalls or patterns discovered
```

## Quality Thresholds

| Criterion | Threshold |
|-----------|-----------|
| Steps in workflow | ≥ 3 steps |
| Tools used | ≥ 2 different tools |
| Error encountered | ≥ 1 non-obvious fix |
| Time saved next time | ≥ 5 minutes |
| Reusability | Would use again in similar context |

## Example Output

```markdown
## Pattern Extracted: Fix npm EACCES error

**Trigger:** npm install fails with EACCES permission error
**Root Cause:** npm global directory owned by root
**Fix:**
```bash
mkdir -p ~/.npm-global
npm config set prefix '~/.npm-global'
export PATH=~/.npm-global/bin:$PATH
```
**Pitfalls:** Don't use `sudo npm install -g` — creates root-owned files
**Saved as:** skill `npm-eacces-fix`
```

## Extraction Criteria

| Criterion | Threshold |
|-----------|-----------|
| Steps in workflow | ≥ 3 steps |
| Tools used | ≥ 2 different tools |
| Error encountered | ≥ 1 non-obvious fix |
| Time saved next time | ≥ 5 minutes |
| Reusability | Would use again in similar context |

## Output Example

```
Pattern Extracted: Fix npm EACCES error
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Trigger: npm install fails with EACCES
Root Cause: npm global directory owned by root
Fix: mkdir ~/.npm-global && npm config set prefix '~/.npm-global'
Pitfall: Don't use sudo npm install -g
Saved as: skill npm-eacces-fix
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Pitfalls

1. **Don't extract trivial patterns** — `ls` to list files is not a pattern. Only extract non-obvious, multi-step, or error-resolution patterns.
2. **Check existing skills first** — before creating a new skill, search existing skills for overlap. Use `skill_manage(action='patch')` to improve existing skills.
3. **Session-specific vs reusable** — "I ran command X on this specific file" is not reusable. "How to fix error Y" is reusable.
4. **Don't over-extract** — 2-3 patterns per session is normal. 10+ patterns means you're extracting too aggressively.
5. **Verify before saving** — test the pattern actually works before saving as skill. Unverified patterns are worse than no patterns.
6. **Include pitfalls** — the most valuable part of a skill is the pitfalls section. What went wrong? What should you avoid?
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Check skill count before/after
echo "Skills before: $(find ~/.hermes/skills -name 'SKILL.md' | wc -l)"
# ... run /learn ...
echo "Skills after: $(find ~/.hermes/skills -name 'SKILL.md' | wc -l)"

# Verify new skill exists
ls ~/.hermes/skills/*/[pattern-name]/SKILL.md 2>/dev/null && echo "✅ Pattern saved" || echo "⚠️ No new pattern"
```

## Cross-References

- continuous-learning-v2 — automatic instinct generation (complementary)
- hermes-evolve — auto-evolve skills using DSPy
- skill_manage — the tool used to create/patch skills
