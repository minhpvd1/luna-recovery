---
name: github-ecosystem-scanner
description: >
version: 1.0.0
  Recurring GitHub ecosystem scanning — weekly/monthly sweeps of 50+ trending repos,
  evaluate with The Ladder, install what passes, park what's YAGNI. Goal+loop mode.
triggers:
  - "github trending"
  - "tuần này có gì mới"
  - "quét github"
  - "upgrade gì không"
  - "có tool mới không"
  - "github tuần"
  - "github tháng"
---

# GitHub Ecosystem Scanner

Recurring research workflow: scan → evaluate → install → report → park.

## Workflow (Goal + Loop mode)

```
HM: "quét github tuần/tháng đi"
→ Goal mode: self-execute, no asking
→ Loop: week by week backward until no new tools found
→ Report: ALL repos, no filter, let HM decide
→ Install: only what passes The Ladder
→ Park: YAGNI items → parked/ (not delete)
```

## Phase 1: Scan (parallel)

Dispatch 2-3 subagents in parallel:
- Subagent 1: GitHub API (created:>DATE+stars:>N)
- Subagent 2: Web search + OSSInsight + Trendshift
- Subagent 3: agents-radar newsletters (if available)

Direct queries:
```bash
# New repos with stars
curl -s "https://api.github.com/search/repositories?q=created:>DATE+stars:>100&sort=stars&order=desc&per_page=50"

# AI/agent specific
curl -s "https://api.github.com/search/repositories?q=agent+OR+llm+OR+mcp+pushed:>DATE+stars:>300&sort=stars&order=desc&per_page=30"
```

Sources (6+):
1. GitHub API (search repos)
2. OSSInsight trending API
3. Trendshift monthly
4. OrangeBot daily
5. agents-radar newsletters
6. Web search

Target: 50+ repos per period.

## Phase 2: Evaluate (The Ladder)

For EACH repo, apply The Ladder:

| Rung | Question | Action |
|------|----------|--------|
| 1 | Need to exist? | YAGNI → skip |
| 2 | Already have similar? | Skip (rtk vs headroom = pick one) |
| 3 | Stdlib/native covers it? | Skip |
| 4 | Already-installed dep? | Skip |
| 5 | One line? | Consider |
| 6 | Minimum code? | Install |

Categories:
- ✅ INSTALL — passes The Ladder, cài ngay
- ⏭️ SKIP — YAGNI, but noted
- 📚 REFERENCE — useful knowledge, no install needed
- 🅿️ PARK — might need later, move to parked/

## Phase 3: Install

Install methods (by tool type):

| Type | Method | Example |
|------|--------|---------|
| Python CLI | `pipx install TOOL` | Scrapling, headroom |
| Python (git) | `uv tool install git+URL` | SkillSpector |
| Rust binary | Download release tarball | rtk |
| Skill/Harness | `git clone → ~/.hermes/skills/CATEGORY/` | taste-skill, security-audit |
| Reference/Spec | `git clone → ~/.hermes/skills/CATEGORY/` | design.md spec |
| Docker | `docker compose up -d` | FreeLLMAPI |
| MCP server | Add to Hermes config | codebase-memory-mcp |

Post-install verify:
```bash
TOOL --version 2>&1 | head -1
TOOL --help 2>&1 | head -10
```

## Phase 4: Report

Save report to: `~/.hermes/research/github-weekly/YYYY-MM-DD.md`

Report format:
```markdown
# GitHub Weekly Research — PERIOD

**Sources:** N sources
**Total:** N repos
**Action:** N installed, N skipped

## ✅ Installed
| Tool | Version | Location |

## ⏭️ Skipped (YAGNI)
| Repo | ★ | Reason |

## 📊 Full List
| # | Repo | ★ | Lang | Description |
```

Present to HM: summary table + top 5 recommendations + "anh muốn cài cái nào?"

## Phase 5: Park

YAGNI items that might be useful later:
```bash
mkdir -p ~/.hermes/research/github-weekly/parked/
mv CLONED_REPO ~/.hermes/research/github-weekly/parked/
```

NOT delete. NOT install. Just park.

## Backward Scanning Pattern

When HM says "lùi tiếp":
1. Current week → previous week
2. If week has 0 new tools → try previous month
3. If month has 0 new tools → stop, report "all tools from N weeks ago"
4. Pattern: "golden window" = recent 2 weeks where tools worth installing appear

Key insight: Going back > 4 weeks usually yields 0 new installs. All breakthrough tools come from the most recent 2-3 weeks.

## Pitfalls

1. **GitHub API date filter unreliable** — `created:>DATE` sometimes returns old repos. Use `pushed:>DATE` + manual filter by created_at.
2. **Subagent timeout** — 120s default. If query is slow (large date range), subagent timeout. Use narrower ranges or direct terminal queries.
3. **Duplicate repos across weeks** — Same repo appears in multiple weeks. Deduplicate by full_name before presenting.
4. **Star count time-sensitive** — Stars change daily. Report as snapshot, not absolute.
5. **"ko giới hạn"** — HM wants ALL repos presented, not filtered. Present everything, let HM decide what to install.
6. **Verification for .md reports** — System asks for test/build. Ad-hoc verify: `test -f FILE && echo PASS`. No code to test for markdown.
