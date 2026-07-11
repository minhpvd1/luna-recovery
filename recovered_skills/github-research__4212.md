---
name: github-research
description: >
version: 1.0.0
  Weekly/monthly GitHub trending research workflow. Scan 50+ repos, apply The Ladder,
  install what fills real gaps, chôm (borrow) patterns from best repos. Multi-source
  research: GitHub API + OSSInsight + Trendshift + OrangeBot + web search. Goal+loop mode.
triggers:
  - "github trending"
  - "repos tuần"
  - "repos tháng"
  - "dò github"
  - "chôm"
  - "upgrade github"
  - "tuần trước"
---

# GitHub Research Workflow

## Overview

Scan GitHub trending repos → evaluate with The Ladder → install tools that fill REAL gaps → borrow patterns/rules from best repos.

## Multi-Source Research (always use 3+ sources)

| Source | URL/Command | Data |
|--------|-------------|------|
| GitHub API | `curl "https://api.github.com/search/repositories?q=created:>DATE+stars:>N&sort=stars&order=desc"` | New repos by date/star threshold |
| OSSInsight | `https://ossinsight.io/api/mcp?action=trending&language=All&period=past_week` | Curated trending, 100 repos |
| Trendshift | `https://trendshift.io/monthly` | Monthly gaining repos |
| OrangeBot | `https://orangebot.ai/github-trending-today` | Daily top 20 |
| GitHub Trending | `https://github.com/trending?since=weekly` | Official trending page |
| agents-radar | `https://github.com/thanhtantran/agents-radar/issues` | Vietnamese AI newsletter |
| Web search | `"GitHub trending [period]"`, `"new open source [topic] [date]"` | Contextual |

## Research Angles (rotate when one is exhausted)

1. **Top 50** — highest starred repos this period
2. **51-100** — mid-tier repos, often more niche/useful
3. **100-2000 stars** — hidden gems, new repos gaining traction
4. **Pain-point focused** — search for repos solving Luna's specific gaps
5. **Cross-pollination** — what OpenClaw/Cursor/Codex have that Hermes doesn't
6. **Niche deep-dive** — security, devops, MCP servers, specific language
7. **48h repos** — brand new repos created in last 48 hours

## The Ladder Evaluation (for each repo)

```
Rung 1: Need to exist? (YAGNI check — does Luna have a gap?)
Rung 2: Already in codebase? (grep ~/.hermes, check installed tools)
Rung 3: Stdlib covers it?
Rung 4: Native platform feature?
Rung 5: Already-installed dep?
Rung 6: One line? (pip install, git clone)
Rung 7: Minimum code that works
```

**Decision:** Stop at first rung that holds. Only install if rung 1-5 all fail.

## Three Actions (not just install)

| Action | When | Example |
|--------|------|---------|
| **INSTALL** | Tool fills real gap Luna doesn't cover | workspace-mcp, SkillSpector |
| **CHÔM** (borrow) | Pattern/rule/config is useful, tool itself is YAGNI | Karpathy rules, Caveman pattern |
| **SKIP** | Already covered or YAGNI | Most repos |

## Chôm Patterns

When a repo has good ideas but the tool itself is redundant:
1. Extract rules/patterns → add to AGENTS.md or SOUL.md
2. Save prompt templates → references/
3. Bookmark for future reference → report file

## Report Format

Save to `~/.hermes/research/github-weekly/YYYY-MM-DD.md`:
```
# GitHub [Weekly/Monthly] Research — [period]
**Sources:** [list]
**Total:** N repos
## ✅ ĐÃ LÀM
| Item | Status | Location |
## ⏭️ SKIP (YAGNI)
| Item | Reason |
## 📊 REPOS [category]
| # | Repo | ★ | Description |
```

## Goal+Loop Mode

When HM says "goal + loop":
1. Dispatch 3 parallel subagents (different angles)
2. Compile results → evaluate with The Ladder
3. Install/chôm/skip
4. Loop: shift angle (top 50 → 51-100 → hidden gems → gaps → cross-pollination)
5. Continue until no new findings (3+ loops minimum)
6. Present final summary

## Pitfalls

- **P1:** GitHub API `created:` filter returns ALL repos when combined with `stars:>N` — use `pushed:` instead for active repos
- **P2:** Subagents timeout at 120s on large API queries — set timeout=300 or use web search
- **P3:** Same repos appear across multiple weeks — deduplicate by tracking `full_name`
- **P4:** "Stars" ≠ "useful" — low-star repos can be hidden gems
- **P5:** Don't install just because it's popular — The Ladder decides
- **P6:** kokoro TTS has Python 3.14 dependency issue (spacy/blur) — use piper-tts instead
