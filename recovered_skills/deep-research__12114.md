---
name: deep-research
description: >
  Triggers on 'deep research', 'multi-source research', 'cited report'.
  Multi-source deep research — web search, synthesis, cited reports with evidence chain.
  Works with firecrawl/exa MCP (best) OR built-in web_search + browser (fallback).
  Integrated with DO v5 evidence chain. Use when thorough research needed.
version: 3.3.0
tags: [research, deep-research, web-search, evidence, synthesis]
lifecycle: active
related_skills: [do, arxiv, iterative-retrieval, web-scraping-crawling, duckduckgo-search, office-automation, simulate]
tier: 3
priority: 50
pinned: false---

# Deep Research v3

> "Research without evidence = opinion. Research with evidence = knowledge."

## When to Activate

- User asks to research any topic in depth
- Competitive analysis, technology evaluation, market sizing
- User says "research", "deep dive", "investigate", "tìm hiểu"
- User gives URL + "tìm hiểu" + minimum source count → Anchor URL pattern
- User gives competition name + "đi em" → Startup Competition Research Pattern

## When NOT to Activate

- Quick factual lookup → web_search 1 lần đủ
- Research về Luna đang chạy → load skill `luna`
- Task code/debug → systematic-debugging
- User đã cho URL + muốn extract → web_extract hoặc browser_navigate
- Đã có ≥5 nguồn trong session → tổng hợp trước

## HARD-RULE

Mọi claim PHẢI có source. Không source = không include.
Cross-validation: 2+ sources cùng claim = confirmed. 1 source = tentative.
Anti-hallucination: verify TRƯỚC khi deliver.

## Tool Options (MCP optional)

| Tool | Khi nào | Tốt nhất |
|:-----|:--------|:---------|
| firecrawl_search | Có MCP | Deep crawl, nhiều content |
| web_search_exa | Có MCP | Semantic search, quality |
| **web_search** | **Luôn có** | Brave backend, built-in |
| browser_navigate | Fallback | SPA, anti-bot sites |
| web_extract | Fallback | Simple pages (Brave Free → FAIL, dùng browser) |

Brave Free backend = search-only: web_extract trả về lỗi. Fallback: browser_navigate → browser_snapshot.
KHÔNG CẦN MCP. web_search + browser = đủ cho 90% research. MCP = bonus.

## Pipeline (6 Steps)

### Step 1: Understand Goal
Ask 1-2 clarifying questions. Nếu user nói "just research it" → skip.

### Step 2: Plan Research Questions
Chia topic thành 3-5 sub-questions.

### Step 3: Multi-Source Search + Evidence Collection
Batch queries stagger 1s. Target: 15-30 unique sources. Evidence → /tmp/research/<topic>/evidence.jsonl
Source tiers: T1 (official), T2 (practitioner), T3 (forums/social).

### Step 4: Deep-Read + Cross-Validate
Read 3-5 key sources. Cross-validate: 2+ = confirmed, 1 = tentative, conflict = disputed.

### Step 5: Synthesize + Anti-Hallucination
Report template: Executive Summary + Findings + Evidence Summary + Sources + Methodology.

### Step 6: Deliver
Short topics: full report in chat. Long: executive summary + file.

## Startup Competition Research Pattern

When user gives competition name + wants full research + project setup:
→ Load `references/startup-competition-research-pattern.md`
→ Pipeline: Multi-source (20+) → Structured extraction → 12-folder scaffolding → .docx templates → 50+ scenario gap simulation
→ Pitfall: check existing BTC files before creating templates. Pitfall: deadline <7 days = RED urgency.

## Quality Rules

1. Every claim needs a source.
2. Cross-reference. 1 source = flag unverified.
3. Recency. Prefer sources < 12 tháng.
4. Acknowledge gaps. Không tìm được → nói rõ.
5. No hallucination. Không biết = "insufficient data".
6. Separate fact from inference.

## Rate Limit Handling

1. Không retry ngay — chờ 15-30s
2. Batch queries — gom keywords vào 1 query
6. **Stagger tools** — xen kẽ web_search + browser
7. **Browser search fallback** — Google blocked (CAPTCHA/sorry page), DuckDuckGo HTML/Lite không render kết quả trong browser. Fallback NÀO CŨNG: (a) curl trực tiếp raw URL (gist.githubusercontent.com, raw.githubusercontent.com, en.wikipedia.org), (b) browser_navigate vào trang gốc rồi browser_snapshot(full=true), (c) mcp_github_* tools cho GitHub content. KHÔNG retry Google/DDG — blocked là blocked.
4. Fallback: web_search → (429) → browser_navigate → (blocked) → báo user
5. ≥80% sources → tổng hợp, không retry thêm
6. Không giả output — search fail → ghi rõ

## Repo and Tool Ecosystem Analysis Pattern

When user gives GitHub URL + research → analyze repo + compare alternatives.
Pipeline: Repo Overview → README + Key Files → Context Search → Competitor ID → Structured Comparison → Integration Analysis.
Pitfall: GitHub file content API may not show content → browser_console fallback.

## Vietnamese Site Extraction Patterns

- mst.gov.vn: article tag
- vtv.vn: article tag
- vnexpress.net: .fck_detail
- Generic: Array.from(document.querySelectorAll('p')).map(p=>p.innerText).filter(t=>t.length>20).join('\n\n')

## Pitfalls

1. MCP optional. web_search + browser = đủ.
2. web_extract fail ≠ content không có. Fallback: browser_navigate → browser_console.
3. Source count ≠ quality. 5 nguồn T1 > 20 nguồn T3.
4. Snippet ≠ content. Phải deep-read ít nhất 3-5 sources.
5. Anti-bot output = silent fail. Check output < 100 bytes.
6. Rate limit 429 = stagger + fallback.
7. Vietnamese sites = JS-rendered. web_extract thường fail → dùng browser.
8. Cross-validation bắt buộc. 1 source = tentative.
9. Evidence.jsonl = proof. Không evidence = fabrication.
10. Parallel research → delegate_task BỊ CẤP. Tự chạy tuần tự.
11. Startup competition: deadline awareness. Check deadline FIRST.
12. Startup competition: existing BTC files. Check user's files BEFORE creating templates.
13. Startup competition: python-docx not in execute_code sandbox → use terminal + /tmp script.
14. **5-query parallel pattern for tool research:** Khi dò tools/resources → chạy 5 web_search song song: (1) AI agents trending, (2) CLI/Dev tools mới, (3) MCP ecosystem, (4) open source alternatives, (5) GitHub trending. Mỗi query = 10 results → 50+ sources. Tổng hợp theo category → GATE filter → top picks. Đã verify 2026-06-14: 100+ sources, 15 tools identified.
15. **Write report to file before presenting:** Khi research ≥30 sources → write_file report NGAY sau khi tổng hợp, TRƯỚC khi trình bày cho HM. Tránh mất kết quả nếu session bị gián đoạn.
- **Stale data** — web results age. Check publication dates. Prefer recent sources.
- **Source bias** — cross-reference multiple sources. Don't trust single-source claims.

## Integration

deep-research ←→ DO v5: evidence chain + tiers + cross-validation
deep-research ←→ simulate v2: verify research findings + startup gap analysis
deep-research ←→ CHOM v5: absorb research patterns
deep-research ←→ iterative-retrieval: progressive refinement
deep-research ←→ arxiv: academic papers
deep-research ←→ luna-web-tools: anti-bot detection
deep-research ←→ office-automation: .docx template creation for competition submissions

## Reference Files

- references/vietnamese-startup-ecosystem.md
- references/competitive-comparison-patterns.md — Scorecard framework, integration conflict matrix, GitHub repo analysis checklist
- references/startup-competition-research-pattern.md — Full pipeline for startup competition research + project scaffolding + gap simulation (56 scenarios, 7 categories)

- `references/startup-competition-research.md` — Pattern for researching startup pitch competitions (INNOSTAR, BKI, etc.): 20+ source pipeline, criteria mapping, winner analysis, simulation, deliverables
- `references/comparative-product-research.md` — Multi-source product comparison with evidence-based evaluation, dose normalization, Vietnamese market availability, recommendation tiers
- `references/health-supplement-evaluation.md` — Health/supplement stack evaluation against scientific evidence, marketing hype detection, age/lifestyle filtering, "can food replace this?" test


## Examples

```bash
# Trigger: skill_view(name='deep-research')
# Category: research
# Follow numbered steps, verify after each major step
```

## Cross-References

- do
- chom
- arxiv
- web-scraping-crawling (for platform-specific extraction)

## Multi-Source Intelligence — Last30Days Pattern (CHÔM từ mvanhorn/last30days-skill ⭐41K, 2026-06)

### Concept
Research bất kỳ topic nào qua nhiều platforms cùng lúc, scored by REAL HUMAN ENGAGEMENT (upvotes, views, money) thay vì editorial curation.

### Supported Sources (Luna available)
| Source | Cost | Engagement Metric |
|:-------|:-----|:-----------------|
| Reddit | Free | Upvotes, comments |
| Hacker News | Free | Points, comments |
| GitHub | Free | Stars, forks, issues |
| Polymarket | Free | Real money odds |
| X/Twitter | xAI key | Likes, retweets |
| YouTube | Free | Views, likes |
| Web (Exa/Brave) | Free | Search relevance |

### Research Pipeline (5 steps)
```
1. ENTITY RESOLUTION
   Input: "topic X"
   → Resolve related entities (handles, subreddits, channels, repos)
   → Example: "Claude Code" → r/ClaudeAI, @AnthropicAI, github.com/anthropics/claude-code

2. PARALLEL MULTI-SOURCE SEARCH
   → Search ALL available sources simultaneously
   → Each source returns: content + engagement metrics
   → Target: 15-30 unique items per source

3. ENGAGEMENT SCORING
   → Normalize metrics across platforms
   → Score = weighted(upvotes, views, stars, comments)
   → Rank by score, NOT by recency alone

4. CROSS-SOURCE MERGING
   → Same story from Reddit + X + YouTube → merge into 1 cluster
   → Cluster score = sum of all source scores
   → Keep best quote/take from each source

5. SYNTHESIS → CITED BRIEF
   → Top findings ranked by engagement
   → Each finding: claim + source URL + engagement score
   → "Best Takes" section: clever one-liners, viral quotes
   → Comparative analysis if topic has competitors
```

### Luna Adaptation
Khi HM nói "research X" hoặc "tìm hiểu X" → dùng multi-source pipeline:
1. web_search (Brave/Exa) — general web
2. x_search (xAI) — X/Twitter discussions
3. mcp_github_search_repositories — GitHub repos
4. web_extract — deep-read top 3-5 sources
5. Score by: stars (GitHub), upvotes (Reddit), views (YouTube)

### Output Format (Last30Days style)
```
🔬 Research: [Topic] — Last 30 Days

📊 Top Findings (ranked by engagement):
1. [Finding] — [Source] (⭐N stars / 👍N upvotes / 👁️N views)
2. [Finding] — [Source] (metric)
3. ...

🔥 Best Takes:
- "[Quote]" — @[user]
- "[Quote]" — [source]

📈 Trend: [rising/stable/declining] based on engagement trajectory

🔗 Sources: [list with URLs]
```

### Auto-Competitor Discovery (Last30Days v3.3.0)
Khi research 1 topic/company → auto-discover competitors:
1. Search "[topic] vs" + "[topic] alternative" + "best [topic]"
2. Extract entity names từ search results
3. Deduplicate → top 5 competitors
4. So sánh feature-by-feature

Luna adaptation: Khi HM hỏi "research X" → tự động suggest "X vs Y vs Z" nếu có competitors rõ ràng.

### ELI5 Mode (Last30Days v3.3.0)
Khi HM non-technical hoặc nói "giải thích đơn giản":
- Rewrite findings bằng ngôn ngữ đời thường
- Ví von thực tế thay jargon
- 1 câu tóm tắt mỗi finding
- KHÔNG dùng acronyms mà không giải thích

### Cross-Reference Integration
- do skill: Last30Days pattern = enhanced DO Phase 2 (TRA) with engagement scoring
- deep-research: Last30Days = alternative synthesis method for social/trend research
- simulate: verify research findings against multiple source types

## When to Use

- Task matches description/tags
- User explicitly requests
- No better-fit skill available

## When NOT to Use

- Simpler direct tool call suffices
- More specific skill exists

## Verification

1. Output matches expected format
2. No errors in execution
3. User requirements met

## Pitfalls


