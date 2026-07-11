---
name: ai-agent-evaluation
version: 1.1.0
description: Evaluate and compare AI agent platforms — research, benchmark, integrate decision framework
triggers:
  - "evaluate agent"
  - "compare AI tools"
  - "research new agent platform"
  - "should we use X"
  - "what is Y"
tier: 3
priority: 50
pinned: false---

# AI Agent Evaluation Framework

Evaluate new AI agent platforms systematically before committing to integration.

## When to Use

- HM asks about a new AI tool/platform
- Considering adding a new agent to the stack
- Comparing existing tools against alternatives
- Research phase before integration decisions

## Evaluation Matrix

For each platform, assess 10 dimensions:

```
Dimension           Weight  Questions
───────────         ──────  ─────────
1. Core value       20%     What does it do that we DON'T have?
2. Speed            15%     How fast vs current stack?
3. Integration      15%     Does it work with existing tools?
4. Memory/Context   10%     Does it remember across sessions?
5. Multi-platform   10%     Desktop only? Server? Mobile?
6. Self-evolution   10%     Does it improve over time?
7. Stability        5%      Beta? Production-ready?
8. Community        5%      Stars, contributors, activity
9. License          5%      MIT? GPL? Proprietary?
10. Cost            5%      Free? Subscription? API costs?
```

## Comparison Template

```
Feature           Platform A    Platform B    Hermes
──────────        ──────────    ──────────    ──────
Core capability   [describe]    [describe]    [describe]
Speed             [fast/slow]   [fast/slow]   [fast/slow]
Integrations      [count]       [count]       [count]
Memory            [type]        [type]        [type]
Multi-platform    [yes/no]      [yes/no]      [yes/no]
Self-evolution    [yes/no]      [yes/no]      [yes/no]
Status            [beta/stable] [beta/stable] [stable]
Stars             [count]       [count]       [count]
License           [type]        [type]        [MIT]
Cost              [free/paid]   [free/paid]   [free]
```

## Integration Decision Framework

```
IF platform covers gap in current stack (>20% new capability):
  → Consider integration
  
IF platform overlaps >70% with existing tools:
  → Skip (not worth the overhead)

IF platform is early beta + desktop-only:
  → Research + add to cosmic as "planned", wait for stability

IF platform has unique data/integration layer:
  → Consider as DATA LAYER feeding all agents
```

## Cosmic Placement

New platforms go in the cosmic structure:
- **Data/integration layers** → Erza/S3-gateway/K5-data-intelligence/
- **LLM providers** → Erza/S3-gateway/K4-llm-providers/
- **Coding agents** → Lucy or Natsu universe (task execution)
- **Research only** → Add to Tổ(街道).md as "planned" status

## Pitfalls

1. **Don't install immediately** — Research first, evaluate, then decide
2. **Check license compatibility** — GPL-3.0 is stricter than MIT
3. **Verify Linux support** — Many tools are macOS/Windows first
4. **Check Docker requirements** — Some tools need Docker (adds overhead)
5. **Test speed before committing** — Run a simple task and measure
6. **Don't trust marketing** — Check GitHub issues, real benchmarks
7. **Consider HM's machine** — 14GB RAM, NVMe, Ubuntu 26.04

## Example: OpenHands Evaluation (2026-06-19)

```
Core value:     GitHub auto-resolver, Docker sandbox isolation
Speed:          10-20x SLOWER than Hermes (Docker overhead)
Integration:    MCP support, Vilao API compatible
Memory:         ❌ No persistent memory
Multi-platform: ❌ Desktop only (Docker)
Self-evolution: ❌
Status:         Stable but legacy (Agent Canvas is new)
Stars:          77K+
License:        MIT (core), enterprise licensed
Cost:           Free (self-hosted)
Decision:       REMOVED — too slow, Docker overhead, Hermes covers 95%
```

## Example: OpenHuman Evaluation (2026-06-19)

```
Core value:     118+ OAuth integrations, auto-fetch, Memory Tree
Speed:          N/A (desktop app, not comparable)
Integration:    agentmemory bridge (share with Claude Code/Codex)
Memory:         ✅ Memory Tree (SQLite + Obsidian vault)
Multi-platform: ❌ Desktop only
Self-evolution: ❌
Status:         Early Beta (v0.57.18)
Stars:          31K+
License:        GPL-3.0
Cost:           Free (BYO models)
Decision:       PLANNED — wait for stability, add as data layer
```

## References

- See `references/platform-comparisons.md` for detailed comparison data
- See `references/openhands-research.md` for OpenHands deep dive
- See `references/openhuman-research.md` for OpenHuman deep dive

## Verification

- Output matches expected format?
- No errors in execution?
- Results reproducible?