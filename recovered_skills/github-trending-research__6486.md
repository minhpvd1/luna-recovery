---

## When to Use

- ---
name: github-trending-research
description: >
  Scan GitHub trending repos (weekly/monthly), evaluate with The Ladder, install what fills real gaps.
  Triggers: "dò github", "github trending", "tuần trước", "tháng trước", "repos mới", "có gì mới trên github".
version: 1.0.0
---

## When to Use

- ---

# GitHub Trending Research

## When to use
- HM asks to scan GitHub trending (weekly, monthly, or by niche)
- Recurring "what's new" research sessions
- Evaluating external tools/repos for Luna's stack

## Workflow

### 1. Parallel Research (3 angles)
```
delegate_task × 3:
  - Angle A: Top trending (stars > 500, recent)
  - Angle B: Mid-tier (100-2000 stars, niche-specific)
  - Angle C: Niche (security/devops/MCP/specific domain)
```
Also: direct GitHub API + web_extract trending pages + web_search.

### 2. GitHub API Queries (copy-paste)
```
# Top repos active this week
curl "https://api.github.com/search/repositories?q=pushed:>YYYY-MM-DD+stars:>500&sort=stars&order=desc&per_page=50"

# New repos created in window
curl "https://api.github.com/search/repositories?q=created:>YYYY-MM-DD+created:<YYYY-MM-DD+stars:>100&sort=stars&order=desc&per_page=50"

# AI/agent specific
curl "https://api.github.com/search/repositories?q=agent+OR+llm+OR+mcp+pushed:>YYYY-MM-DD+stars:>200&sort=stars&order=desc&per_page=30"
```

### 3. Evaluate with The Ladder
For EACH repo found:
1. **Rung 1 (YAGNI):** Does Luna need this? If existing tool covers → skip
2. **Rung 2 (Already in codebase):** Check if Luna already has equivalent
3. **Rung 5 (Already-installed dep):** Check pip/npm/cargo installed
4. **Rung 6 (One line):** Can it be a single config/rule addition?
5. **Rung 7 (Minimum code):** Only then install

### 4. Save Report
```
~/.hermes/research/github-weekly/YYYY-MM-DD.md
```
Format: sources, total repos, installed items, skipped items with reasons, trends.

### 5. Install (if passes The Ladder)
- Skills: `git clone` into `~/.hermes/skills/<category>/`
- CLI tools: `pipx install` or `cargo install` or download binary
- MCP servers: add to Hermes config
- Reference only: `git clone` into `~/.hermes/research/github-weekly/parked/`

## Sources (ranked by reliability)
1. **GitHub trending page** — `web_extract("https://github.com/trending?since=weekly")` — most reliable
2. **OSSInsight API** — `web_extract("https://ossinsight.io/api/mcp?action=trending&language=All&period=past_week")` — good summaries
3. **Trendshift** — `web_extract("https://trendshift.io/monthly")` — monthly view
4. **GitHub Search API** — `terminal(curl ...)` — sometimes returns stale data with date filters
5. **Web search** — hit-or-miss for specific date ranges

## Pitfalls

### P1: GitHub API date filter unreliable
`created:>YYYY-MM-DD` sometimes returns old repos. The `pushed:` filter is more reliable for "active" repos. Use web sources (trending page, OSSInsight) as primary, API as supplement.

### P2: Subagent timeout on broad queries
GitHub API queries often timeout at 120s. Fix: limit to `per_page=30`, use `stars:>500` (not `>50`), and prefer web_extract of trending pages over raw API.

### P3: Dimishing returns on historical scans
Going back > 1 month yields almost nothing new. All worth-installing tools typically come from the most recent 2-4 weeks. Pattern: "golden window" — the 2-week period where the ecosystem produced breakthrough tools.

### P4: "Interesting" ≠ "Needed"
Most repos pass Rung 1 (interesting) but fail Rung 2 (already covered). Common false positives:
- Token efficiency tools → Luna has rtk + headroom
- Memory systems → Luna has memory system
- Security scanners → Luna has SkillSpector + cloudflare security-audit
- Design tools → Luna has taste-skill + design.md spec
- Scraping → Luna has Scrapling + Playwright
- Code intelligence → Luna has codebase-memory-mcp

### P5: HM wants thoroughness, not speed
HM said "ko có gì đáng chom hay cài thì tiếp lùi tiếp" — keep scanning until confident nothing new exists. Don't stop after 1 pass. Use goal+loop: 3+ loops minimum, different angles each loop.

### P6: Subagent timeout ≠ failure
Subagent timeout (120s) is common for broad GitHub API queries. Don't re-dispatch same query. Work with data from successful subagents + direct queries.

### P7: "Dò mạnh nhất" = DEEP, not broad
When HM says "mạnh nhất", "nghiên cứu mạnh nhất", "dò tối thượng" — switch from broad scanning to DEEP research:
1. **Luna's actual gaps** — what pain points exist? (TTS API dependency, browser sessions reset, memory compression, no Google Workspace)
2. **Hidden gems** — repos <500★ with exceptional quality
3. **Cross-pollination** — what do OpenClaw/Cursor/Codex have that Hermes doesn't?
Pattern: delegate 3 subagents (gaps + hidden gems + cross-pollination) instead of broad scan.

### P8: Chôm ≠ Install
When nothing to install, extract VALUE:
- Coding rules → add to AGENTS.md (Karpathy "Surgical Changes")
- Prompt patterns → save as template (Caveman terse output)
- Architecture patterns → reference only, don't implement
"Chôm" = borrow knowledge, not code.

### P9: mem0 is NOT local-first
mem0 (59.6K★) needs OpenAI API key for LLM + embeddings. Config accepts `provider: 'openai'` but `base_url` not supported (uses `site_url`). Skip if no OpenAI key. Luna's fact_store is sufficient.

### P10: kokoro fails on Python 3.14
kokoro depends on spacy → blis → Cython 3.0+. Python 3.14 breaks this chain. Use piper-tts (v1.4.2) instead — simpler, no spacy dependency, works on CPU.

### P11: workspace-mcp discovery
`pipx install workspace-mcp` (taylorwilsdon, 2.7K★) — Google Workspace MCP covering Gmail, Calendar, Drive, Docs, Sheets, Slides, Forms, Tasks, Chat. Needs Google OAuth credentials to activate. Install was clean on Python 3.14.

## Output format for HM
- Bảng with: Repo | ★ | Lang | Làm gì | Cài được?
- The Ladder verdict per repo: ✅ cài / ⚠️ note / ❌ skip + reason
- Top 5 recommendation with effort + impact
- Insight sentence at end

## Related
- Skill `do` — deep research pattern (single topic)
- Skill `deep-research` — 50+ source research
- Skill `web-intelligence` — unified search/scraping
# Verify: skill loaded successfully if this section appears.

## Example

```bash
# Load this skill for research tasks
skill_view(name='github-trending-research')
# Follow the research pipeline in the skill
```
