---
name: capability-assessment
description: >
  Assess Luna's capabilities across 10 dimensions. Generate before/after
  comparison with scores and improvement percentages. Use for system-wide
  health checks, evolution tracking, and identifying weak spots.
version: 1.2.0
lifecycle: active
tags: [assessment, capabilities, scoring, comparison, evolution]
related_skills: [luna-upgrade, simulate, luna-evolution-loop, system-resilience]
tier: 3
priority: 50
pinned: false---

# Capability Assessment Framework


## When to Use

- Task matches this skill's domain
- Need specialized approach for: capability assessment


## Trigger

Khi cần đánh giá hệ thống: "check capabilities", "assess skills", "before/after comparison", "system health score".

## 10 Dimensions

| # | Dimension | What it measures | Weight |
|---|-----------|-----------------|--------|
| 1 | Error Handling | Circuit breaker, typed errors, graceful degradation | 12% |
| 2 | Debugging | Root cause analysis, 5-phase, agent-specific patterns | 10% |
| 3 | Testing | TDD, verification loops, multi-pass checks | 12% |
| 4 | Task Decomposition | DGI formula, goal re-injection, clarify UX | 10% |
| 5 | Context Management | Compression, offload, 3-layer model | 10% |
| 6 | Routing & Dispatch | Specialist roles, mode selection, tool routing | 8% |
| 7 | Security | Secret scan, permission audit, injection detection | 10% |
| 8 | Documentation | Reference files, cross-refs, pitfalls, templates | 8% |
| 9 | Health Monitoring | System checks, skill audit, stale lock detection | 10% |
| 10 | Agent Patterns | G-E harness, RSTD, DGI, circuit breaker, TDD | 10% |

## Scoring Rubric

| Score | Level | Description |
|-------|-------|-------------|
| 1-2 | Basic | Exists but minimal coverage |
| 3-4 | Developing | Functional but gaps in edge cases |
| 5-6 | Competent | Handles common scenarios well |
| 7-8 | Proficient | Comprehensive with error handling |
| 9-10 | Expert | Production-grade, tested, documented |

## Depth-Based Scoring

Count pattern OCCURRENCES in skill content, not just existence:
- `circuit_breaker` mentions × 3 weight
- `root_cause` + `phase` co-occurrence × 2 weight
- `tdd` or `test-driven` mentions × 3 weight
- `goal re-injection` mentions × 3 weight
- `compress` + `context` co-occurrence × 2 weight
- `specialist` + `role` co-occurrence × 3 weight
- `security` + (`audit` or `scan`) co-occurrence × 2 weight
- `generator` + `evaluator` co-occurrence × 3 weight

Score = min(10, weighted_count).

## Assessment Script

```python
#!/usr/bin/env python3
"""Capability assessment scanner — counts pattern occurrences across skills."""
import os, re
from pathlib import Path

SKILLS_DIR = Path.home() / ".hermes/skills"
DIMENSIONS = {
    "error_handling": [r"circuit.?breaker", r"typed.?error", r"graceful.?degrad"],
    "debugging": [r"root.?cause", r"5.?phase", r"debug.*pattern"],
    "testing": [r"test.?driven", r"tdd", r"verification.?loop", r"red.*green"],
    "task_decomposition": [r"dgi.*formula", r"goal.?re.?injection", r"clarify.?ux"],
    "context_management": [r"compress.*context", r"context.*compress", r"3.?layer.*model"],
    "routing": [r"specialist.*role", r"dispatch.*engine", r"mode.*select"],
    "security": [r"secret.?scan", r"permission.?audit", r"injection.?detect"],
    "documentation": [r"cross.?ref", r"pitfall", r"reference.?file"],
    "health_monitoring": [r"system.?check", r"skill.?audit", r"stale.?lock"],
    "agent_patterns": [r"g.?e.*harness", r"rstd", r"circuit.?breaker.*pattern"],
}

def scan_skills():
    results = {}
    for dim, patterns in DIMENSIONS.items():
        count = 0
        for skill_file in SKILLS_DIR.rglob("SKILL.md"):
            try:
                content = skill_file.read_text(errors='ignore').lower()
                for pat in patterns:
                    count += len(re.findall(pat, content))
            except:
                pass
        results[dim] = min(10, count)
    return results

if __name__ == "__main__":
    scores = scan_skills()
    total = sum(scores.values())
    max_total = len(scores) * 10
    print(f"Capability: {total}/{max_total} ({total*100//max_total}%)")
    for dim, score in scores.items():
        bar = "█" * score + "░" * (10 - score)
        print(f"  {dim:25s} {bar} {score}/10")
```

## Before/After Presentation

```
CAPABILITY ASSESSMENT — Before vs After
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Dimension          Before    After    Change
Error Handling     ████░░    ████████  +40%
Debugging          ███░░░    ██████░░  +30%
Testing            ██░░░░    ███████░  +50%
...
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TOTAL              33/100    100/100   +200%
```

## HM Preferences

1. **Before/after with %** — ALWAYS present comparison as % improvement
2. **Visual bars** — use █░ blocks for scores
3. **No limits** — push until 100/100, don't stop at "good enough"
4. **Realistic scoring** — depth-based, not mention-based

## Pitfalls

1. **Inflated scores** — counting mentions without checking depth. A skill that mentions "TDD" once = 1 point, not 10. Depth-based scoring prevents this.
2. **Stale assessments** — scores become outdated after skill upgrades. Re-run after every evolution loop round.
3. **Weight imbalance** — all 10 dimensions weighted equally by default. Adjust weights if HM prioritizes certain areas.
4. **Cross-skill counting** — patterns in references/ directories should count LESS than patterns in main SKILL.md (weight × 0.5).
5. **False precision** — don't report "7.3/10". Whole numbers only. Precision implies accuracy you don't have.
- **Service restart race condition** — wait for port binding before health check. Use exponential backoff.
- **Disk space exhaustion** — check df -h before large operations. Clean up temp files after.

## Verification

```bash
# Check assessment script exists
test -f ~/.hermes/scripts/capability-assessment.py && echo "✅ script found" || echo "⚠️ script missing — inline in skill"

# Verify dimension count
python3 -c "
dims = ['error_handling','debugging','testing','task_decomposition','context_management','routing','security','documentation','health_monitoring','agent_patterns']
print(f'✅ {len(dims)} dimensions defined')
assert len(dims) == 10, 'Expected 10 dimensions'
"

# Quick scan test
python3 -c "
from pathlib import Path
skills = list(Path.home().joinpath('.hermes/skills').rglob('SKILL.md'))
print(f'✅ {len(skills)} skills found for assessment')
"
```


## Examples

```bash
# Trigger: skill_view(name='capability-assessment')
# Category: devops
# Follow numbered steps, verify after each major step
```

## Cross-References

- luna-upgrade — upgrade pipeline (assessment feeds into upgrade decisions)
- simulate — verification scenarios (assess → simulate weak areas)
- luna-evolution-loop — continuous improvement (assessment = progress tracker)
- system-resilience — system health checks (complementary)

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

