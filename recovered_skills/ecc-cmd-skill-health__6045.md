---
name: ecc-cmd-skill-health
description: >
  Show skill portfolio health dashboard — charts, analytics, success rates,
  failure patterns. Triggers on 'skill health', 'skill dashboard', 'skill stats'.
version: 1.1.0
lifecycle: active
tags: [skills, health, dashboard, analytics]
related_skills: [skill-stocktake, luna-upgrade, capability-assessment]
tier: 3
priority: 50
pinned: false---

# Skill Health Dashboard

Shows a comprehensive health dashboard for all skills in the portfolio.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: ecc cmd skill health


## Dashboard Output

```
SKILL HEALTH DASHBOARD — 2026-06-16
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total: 195 skills | Active: 193 | Stale: 2

TOP 10 MOST USED
  brainstorm      ████████████████████  847 uses
  luna-cosmic     ███████████████████   712 uses
  simulate        ██████████████████    634 uses
  ...

HEALTH BY CATEGORY
  software-dev    ████████████████░░░░  80% healthy
  devops          █████████████████░░░  85% healthy
  creative        ████████████████░░░░  80% healthy
  research        ████████████████████  95% healthy

FAILURE PATTERNS
  ⚠️ timeout errors: 12 skills affected
  ⚠️ missing deps: 3 skills affected
  ⚠️ stale references: 2 skills affected

PENDING AMENDMENTS
  📝 5 skills have pending improvements
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Metrics Tracked

| Metric | Source | Weight |
|--------|--------|--------|
| Use count | SKILL-USAGE.json | 30% |
| Success rate | session logs | 25% |
| Reference freshness | file mtime | 15% |
| Cross-ref completeness | SKILL.md scan | 15% |
| Pitfall coverage | SKILL.md scan | 15% |

## Health Score Formula

```
health = (use_count_norm × 0.3) + (success_rate × 0.25) + 
         (ref_freshness × 0.15) + (cross_ref_completeness × 0.15) + 
         (pitfall_coverage × 0.15)
```

- 80-100% = Healthy ✅
- 60-79% = Warning ⚠️
- Below 60% = Critical ❌

## Implementation

```python
#!/usr/bin/env python3
"""Skill health dashboard generator."""
import json, os
from pathlib import Path
from datetime import datetime, timedelta

SKILLS_DIR = Path.home() / ".hermes/skills"
USAGE_FILE = Path.home() / ".hermes/skills/SKILL-USAGE.json"

def load_usage():
    if USAGE_FILE.exists():
        return json.loads(USAGE_FILE.read_text())
    return {}

def skill_health(skill_path, usage_data):
    name = skill_path.parent.name
    content = skill_path.read_text(errors='ignore')
    
    # Use count
    uses = usage_data.get(name, {}).get("count", 0)
    
    # Cross-ref completeness
    has_crossrefs = "
## Examples

```bash
# Trigger: skill_view(name='ecc-cmd-skill-health')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References" in content or "## Cross-References" in content
    has_pitfalls = "## Pitfall" in content or "## ⚠️" in content
    has_verification = "## Verif" in content or "## ✅" in content
    
    score = 0
    score += min(30, uses / 10)  # use count (max 30)
    score += 25 if has_crossrefs else 0  # cross-refs (25)
    score += 15 if has_pitfalls else 0  # pitfalls (15)
    score += 15 if has_verification else 0  # verification (15)
    score += 15  # freshness (default 15)
    
    return {"name": name, "uses": uses, "score": score}

def generate_dashboard():
    usage = load_usage()
    skills = list(SKILLS_DIR.rglob("SKILL.md"))
    
    scores = [skill_health(s, usage) for s in skills]
    scores.sort(key=lambda x: x["score"], reverse=True)
    
    total = len(scores)
    healthy = sum(1 for s in scores if s["score"] >= 80)
    warning = sum(1 for s in scores if 60 <= s["score"] < 80)
    critical = sum(1 for s in scores if s["score"] < 60)
    
    print(f"Total: {total} | Healthy: {healthy} | Warning: {warning} | Critical: {critical}")
    print(f"Health rate: {healthy*100//total}%")

if __name__ == "__main__":
    generate_dashboard()
```

## Pitfalls

1. **Stale usage data** — SKILL-USAGE.json may not reflect recent sessions. Re-read after each session.
2. **Success rate needs session logs** — if session logs are compressed/deleted, success rate defaults to 100% (misleading).
3. **Health ≠ quality** — a skill can be "healthy" (used often, no failures) but still have thin content. Health dashboard complements, doesn't replace, content audit.
4. **Category grouping** — skills without proper category paths get grouped under "root". Fix by moving to correct category.
5. **Frequency bias** — brainstorm/luna-cosmic always top because they're used every session. Normalize by expected usage.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Check usage file exists
test -f ~/.hermes/skills/SKILL-USAGE.json && echo "✅ usage data: found" || echo "⚠️ usage data: missing"

# Count skills
find ~/.hermes/skills -name "SKILL.md" | wc -l
echo "Skills counted"

# Quick health check
python3 -c "
from pathlib import Path
skills = list(Path.home().joinpath('.hermes/skills').rglob('SKILL.md'))
print(f'✅ {len(skills)} skills in portfolio')
"
```

## Cross-References

- skill-stocktake — detailed skill quality audit
- luna-upgrade — upgrade pipeline (health feeds into upgrade decisions)
- capability-assessment — system-wide capability scoring

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

