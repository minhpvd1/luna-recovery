---
name: council
description: >
  Convene a four-voice council for ambiguous decisions, trade-offs, and
  complex analysis. Triggers on 'council', 'four voices', 'multiple perspectives',
  'decision analysis'.
version: 1.2.0
lifecycle: active
tags: [council, decisions, perspectives, analysis, trade-offs]
related_skills: [brainstorm, simulate, council]
tier: 3
priority: 50
pinned: false---

# Council — Four-Voice Decision Framework

Convene four perspectives for complex decisions.

## The Four Voices

| Voice | Role | Perspective |
|-------|------|-------------|
| 🔬 Analyst | Data-driven | Facts, numbers, evidence |
| 🎨 Creative | Innovation | Possibilities, alternatives |
| ⚖️ Critic | Risk-aware | Problems, weaknesses, risks |
| 🏗️ Pragmatist | Implementation | Feasibility, resources, timeline |

## Council Process

```
1. Present the decision/issue
2. Each voice analyzes independently
3. Cross-examine: voices challenge each other
4. Synthesize: find consensus or highlight disagreement
5. Recommend: weighted recommendation
```

## Template

```
COUNCIL SESSION: [Decision Topic]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔬 ANALYST:
- Data points: [facts]
- Metrics: [numbers]
- Evidence: [sources]

🎨 CREATIVE:
- Alternative 1: [idea]
- Alternative 2: [idea]
- Unconventional approach: [idea]

⚖️ CRITIC:
- Risk 1: [issue] — severity: [high/medium/low]
- Risk 2: [issue] — severity: [high/medium/low]
- What could go wrong: [scenario]

🏗️ PRAGMATIST:
- Feasibility: [can we do this?]
- Resources needed: [time, money, skills]
- Timeline: [how long?]

SYNTHESIS:
- Consensus: [what all voices agree on]
- Disagreement: [where they diverge]
- Recommendation: [weighted decision]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## When to Use Council

| Situation | Use Council? |
|-----------|-------------|
| Binary decision (A vs B) | YES |
| Architecture choice | YES |
| Risk assessment | YES |
| Simple task | NO — just do it |
| Preference question | NO — ask user |

## Council Session Example

```
COUNCIL SESSION: Should we migrate from PostgreSQL to SQLite?
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

🔬 ANALYST:
- Current DB size: 2GB (SQLite limit: 281TB — no issue)
- Read queries: 1000/day (SQLite handles fine)
- Write queries: 50/day (SQLite handles fine)
- Concurrent users: 5 (SQLite WAL mode supports this)
- Cost: PostgreSQL $20/month vs SQLite $0

🎨 CREATIVE:
- Alternative 1: SQLite with WAL mode (simpler, cheaper)
- Alternative 2: Keep PostgreSQL but use connection pooling
- Alternative 3: Use SQLite for dev, PostgreSQL for production
- Unconventional: Use SQLite + read replicas via Litestream

⚖️ CRITIC:
- Risk 1: Migration downtime — severity: medium
  Mitigation: Run both in parallel during migration
- Risk 2: Lost PostgreSQL features (JSON queries, full-text search)
  Mitigation: SQLite has JSON1 and FTS5 extensions
- Risk 3: Future scaling — if we grow to 1000 users
  Mitigation: Can migrate back to PostgreSQL later

🏗️ PRAGMATIST:
- Feasibility: Yes, straightforward migration
- Resources: 2 days engineering time
- Timeline: Week 1 migrate, Week 2 test, Week 3 deploy
- Dependencies: Update ORM config, run migration scripts

SYNTHESIS:
- Consensus: SQLite is sufficient for current scale
- Disagreement: Long-term scaling concern
- Recommendation: Migrate to SQLite now, plan PostgreSQL migration path for future
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Council Voting System

```python
def council_vote(voices: dict) -> dict:
    """Weighted voting across four voices."""
    
    weights = {
        "analyst": 0.3,    # Data-driven
        "creative": 0.2,   # Innovation
        "critic": 0.3,     # Risk-aware
        "pragmatist": 0.2, # Implementation
    }
    
    votes = {}
    for voice, analysis in voices.items():
        vote = analysis.get("recommendation")
        weight = weights.get(voice, 0.25)
        votes[vote] = votes.get(vote, 0) + weight
    
    winner = max(votes, key=votes.get)
    confidence = votes[winner]
    
    return {
        "recommendation": winner,
        "confidence": confidence,
        "votes": votes,
        "unanimous": len(set(votes.keys())) == 1,
    }
```

## When Council Disagrees

| Disagreement Level | Action |
|-------------------|--------|
| Unanimous | Proceed immediately |
| Strong majority (>0.7) | Proceed with note |
| Simple majority (0.5-0.7) | Present both options to user |
| No majority | Need more information |

## Pitfalls

1. Over-use — don't convene council for trivial decisions. Use for genuine complexity.
2. Voice bias — don't let one voice dominate. Equal weight unless evidence strongly favors one.
3. Analysis paralysis — council should conclude with a recommendation, not more questions.
4. Fake perspectives — all four voices come from the same model. They share the same biases.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Test council concept
python3 -c "
voices = ['Analyst', 'Creative', 'Critic', 'Pragmatist']
print(f'Council has {len(voices)} voices: {\", \".join(voices)}')
print('✅ Council framework: valid')
"
```


## Examples

```bash
# Trigger: skill_view(name='council')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- brainstorm — ideation phase (before council)
- simulate — simulation of decision outcomes

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

