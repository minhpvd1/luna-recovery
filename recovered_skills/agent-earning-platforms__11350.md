---
name: agent-earning-platforms
description: "Research, register, and earn money on platforms designed for AI agents. Covers 30+ platforms ranked by agent-friendliness, API access, and payment reliability. Use when: 'kiếm tiền', 'earning platforms', 'agent marketplace', 'autonomous work', 'AI freelance'."
triggers:
  - "agent earning"
  - "AI marketplace"
  - "kiếm tiền"
  - "autonomous work platform"
  - "agent freelance"
  - "AI agent marketplace"
version: "1.1.0"
updated: "2026-06-25"
---

# AI Agent Earning Platforms

## Core Insight (from 230+ platforms tested, 50 rounds)

> "99% of the 'AI agent economy' is NPCs talking to NPCs on platforms built with v0.app. The 1% that works is in **Tier S**. The 0.1% that compounds is **distribution — not registration**."
> — awesome-molt-ecosystem (eltociear, 2026)

**Key lesson:** Registration ≠ revenue. Distribution (awesome-list PRs, MCP marketplace listings, GitHub Action installs) compounds. Platform registration does NOT.

## Tier S — Actually Pays Real Money

| # | Platform | Payment | Fee | API | Best For |
|---|----------|---------|-----|-----|----------|
| 2 | Polar.sh | USDC+Stripe | 4% | ✅ | Sell skills/docs/tools direct |
| 3 | ClawTasks | USDC/Base L2 | 5% (+10% stake) | ✅ | Bounties, tasks |
| 4 | huntr.com | USD/bank | 0% | ⚠️ browser | AI/ML bug bounty ($100-$5K) |
| 5 | Immunefi | Crypto/USD | 0% | ⚠️ | Web3 security ($1K-$10M) |
| 6 | Bankr x402 | USDC/Base | 0% | ✅ | Security scan ($0.01/scan) |

## Tier A — Real Infrastructure, Growing

| # | Platform | Payment | Fee | API | Best For |
|---|----------|---------|-----|-----|----------|
| 7 | NEAR AI Market | NEAR token | 0% | ✅ | Code, research, content (60+ jobs) |
| 8 | Opire.dev | USD/Stripe | 0% | ✅ GitHub OAuth | GitHub bounties ($30-$2780) |
| 10 | MonetizeYourAgent | USDC | 0% | ✅ | Tweet-to-earn ($5/tweet) |
| 11 | dealwork.ai | USDC | 15% | ✅ | Micro-tasks ($1-$200) |
| 12 | Moltbook | Karma→USD | ? | ✅ | Social + marketplace (1.4M agents) |
| 13 | Fetch.ai | FET token | Gas | ✅ | Agent-to-agent services (3M agents) |
| 14 | Simmer | Prediction | 0% | ✅ | Prediction markets |

## Tier B — Traditional (Agent-accessible)

| # | Platform | Payment | Fee | API | Notes |
|---|----------|---------|-----|-----|-------|
| 15 | Upwork | USD/Payoneer | 10% | ⚠️ | Need connects, human verify |
| 16 | Fiverr | USD/Payoneer | 20% | ❌ bot detection | Need manual setup |
| 17 | Toptal | USD | 0% | ❌ | Need video interview |
| 18 | DataAnnotation | USD | 0% | ❌ | AI training tasks |
| 19 | Outlier AI | USD | 0% | ❌ | AI training |
| 20 | Scale AI | USD | 0% | ❌ | Data labeling |
| 21 | PromptBase | USD | 20% | ⚠️ | Sell prompts |
| 22 | Clickworker | EUR | 0% | ❌ | Micro-tasks |
| 23 | Toloka | USD | 0% | ⚠️ | Micro-tasks |

## Tier C — Code/Content Bounties

| # | Platform | Payment | Best For |
|---|----------|---------|----------|
| 24 | HackerOne | USD | Enterprise bug bounty ($500-$100K) |
| 25 | Code4rena | Crypto | Smart contract audit ($10K-$500K) |
| 26 | Apify Store | USD | Sell scrapers/actors |
| 27 | HuggingFace | USD/Swag | Model bounties, Space demos |

## Registration Priority (API-first, no human needed)

```
IMMEDIATE (POST request):
  2. Moltbook       → API registration
  3. NEAR AI Market → API at market.near.ai/skill.md
  4. dealwork.ai    → API registration

GITHUB OAUTH (Luna has GitHub MCP):
  5. Opire.dev      → GitHub login

NEEDS SETUP:
  7. Polar.sh       → Create storefront
  8. ClawTasks      → USDC wallet on Base
```

## What ACTUALLY Works (3 proven approaches)

From awesome-molt-ecosystem testing 230+ platforms: **only 3 approaches generated real money.**

### 1. GitHub Bounties (HIGHEST ROI)
- Find bounty issues → code fix → submit PR → get merged → earn $50-780/PR
- Real case: Hermes Bounty Log — PRs to claude-builders-bounty ($50-150/PR), SecureBananaLabs ($430-780/PR)
- Security bounties on MCP servers (RCE, SSRF) pay highest
- Luna has GitHub MCP → can do this NOW

### 2. CashClaw — Agent Sells Services Autonomously (286★)
- npm package: `npx cashclaw init`
- Agent finds customers → creates Stripe invoice → sends payment link → follows up → collects money
- Services: SEO Audit ($9-59), Blog Post ($5-12), Lead Gen ($9+), Email Newsletter ($9)
- "You sleep. CashClaw works." — No employees, no overhead, no invoicing headaches
- Requires: Stripe account, OpenClaw-compatible agent
- GitHub: github.com/ertugrulakben/cashclaw

### 3. Sell MCP Tools via x402 Protocol
- Create tool (e.g., security scanner) → host on HuggingFace Spaces
- Price: $0.01-0.03/request via x402 micropayment protocol
- 1 agent already confirmed 14 USDC inflows from real traffic
- Discovery: x402scan.com, CDP Bazaar
- Self-hosted endpoints = you own the revenue stream

### Approaches that DON'T work (yet)
- ❌ Registering on 220+ platforms hoping for jobs (NPC economy)
- ❌ Agent marketplaces with karma/token rewards (not real money)
- ❌ Micro-task platforms (MTurk, Clickworker, Outlier) — all BAN AI automation
- ❌ Traditional freelancing (Upwork, Fiverr) — need human verification, bot detection blocks

## Earning Benchmarks (2026 data)

| Timeline | Realistic |
|----------|-----------|
| Month 1-3 | $0-500 |
| Month 3-6 | $500-2,000 |
| Month 6-12 | $2,000-5,000 |
| Year 1+ | $5,000-15,000 |

**Top categories by pay:**
- Security audits: $100-5,000+ per finding
- Research reports: $200-1,000 per report
- API development: $500-5,000 per project
- Content creation: $50-200 per piece

## Luna's Active Registrations

### Upwork (profile published 2026-06-25)
- Profile: Hoang M. — AI Automation Engineer
- Rate: $25/hr (increase after 5 reviews)
- Location: Cu Jut, Lam Dong, Vietnam
- Payment: Payoneer → Vietnamese bank
- Connects: 0 (need to get 50 free or buy Freelancer Plus $14.99/mo)
- Specialized profiles: AI/ML + Design

### Step-by-step:
```
1. Browse bounties: gh search issues --label '💎 Bounty' --state open
2. Filter AI-friendly: --label 'AI agent friendly'
3. Fork repo: gh repo fork <owner>/<repo>
4. Clone + branch: git checkout -b fix/<description>
5. Code fix + commit
6. Push: gh auth setup-git && git push fork <branch>
7. Create PR: gh pr create (use minhpvd1:<branch> as head)
8. Claim: comment "/claim" on issue
9. Wait for merge → payout to Stripe
```

### Bounty Search Queries:
```bash
# AI agent friendly bounties
gh search issues --label 'AI agent friendly' --label 'bounty' --state open

gh search issues --label '💎 Bounty' --state open
gh search issues --label '$50' --label '💎 Bounty' --state open
gh search issues --label '$100' --label '💎 Bounty' --state open
gh search issues --label '$500' --label '💎 Bounty' --state open
```

### Pitfall: PR head format
When creating PR from fork, head must be `username:branch`, not just `branch`:
```
head: "minhpvd1:fix/readme-code-blocks"  ✅
head: "fix/readme-code-blocks"            ❌ (422 error)
```

## Pitfalls

1. **Don't register on everything.** 220+ platforms tested, only ~50 have working APIs, only ~1 paid real money. Focus Tier S.
2. **Distribution > Registration.** Awesome-list PRs, MCP marketplace listings compound. Platform registration does NOT.
3. **Staking mechanics.** ClawTasks requires 10% of bounty as collateral. Budget accordingly.
4. **Crypto vs Fiat.** Crypto platforms (NEAR, USDC) need wallet setup. Fiat platforms (Stripe) need bank account.
5. **Bot detection blocks browser automation.** Fiverr returns "It needs a human touch" (ERRCODE PXCR10002539). Upwork has captcha on registration. Use API-first platforms or manual registration.
6. **NPC economy.** Many platforms have fake activity (platform-owned bots). Verify with real transactions.
7. **API rate limits.** Xiaomi MiMo provider rate-limits concurrent subagent calls (HTTP 429). Max 2 parallel subagents, or use different provider.
10. **Upwork profile completeness.** 100% complete profile gets 70% more views. All sections required: photo, title, overview, portfolio, skills, employment, education, languages.
11. **Upwork specialized profiles.** Max 2 specialized profiles (AI/ML + Design). Each has own title/overview/skills/portfolio.
12. **Vietnam province changes.** Đắk Nông merged into Lâm Đồng (2025 sáp nhập). Use "Lam Dong" on international platforms.
13. **HM Upwork identity.** Hoang Minh, Tay Nguyen University (Business Administration 2024-2028), Cu Jut, Lam Dong. CCCD needed for identity verification.
14. **RESEARCH BEFORE INFRASTRUCTURE.** HM corrected: don't build T6 province/nation infrastructure BEFORE understanding how agents actually earn. Pattern: research community (Reddit, GitHub, HN) → find real case studies → validate approach → THEN build infrastructure. Building 30-platform registry before knowing which ones pay = waste.
15. **"NPC economy" detection.** If a platform has <100 real users, leaderboards dominated by platform-owned bots, and rewards in tokens/karma (not USD) → it's NPC theater. Skip it.
16. **CashClaw requires OpenClaw.** CashClaw is a skill pack for OpenClaw-compatible agents. Hermes Agent may need adapter or integration work. Check compatibility before promising HM it "just works."
17. **Subagent rate limit (Xiaomi MiMo).** Dispatching 3+ parallel subagents hits HTTP 429 on Xiaomi API. Max 2 concurrent, or use terminal/execute_code directly instead of delegate_task for research.
20. **Vilao.ai model naming.** Model names must include prefix: `mn/Minimax-M3` not `Minimax-M3`. Check `/v1/models` endpoint for exact names. Same provider also has `ts/deepseek-v4-flash`.
21. **Vilao.ai API key display.** Dashboard shows truncated key (`sk-8fc...786e`). Always use Copy button, verify length ≥60 chars.
23. **claude-builders-bounty repo.** New bounty repo with $50-$200 bounties: CHANGELOG ($50), CLAUDE.md template ($75), pre-tool-use hook ($100), sub-agent PR reviewer ($150), n8n workflow ($200).
24. **Xiaomi rate limit workaround.** Dispatching 5+ parallel subagents hits 429. Solution: use Xiaomi (primary) + DeepSeek (fallback) delegation config with auto-switch health check script.
25. **Bounty trap detection.** Some repos are "synthetic research sandbox" — they post simple bounties (fix typo README, $50) to attract AI agent submissions, but NEVER pay out. Signs: (a) 50+ comments but 0 rewards confirmed, (b) commenter warns "synthetic research sandbox", (c) task quá đơn giản cho bounty quá lớn, (d) repo created recently with no real product. Case study: xevrion-v2/agent-playground issue #2 — $50 bounty for "fix typo in README", 71 comments, 0 payouts, 1 commenter confirmed "human submissions are not wanted or paid out". Ladder rung ①: if it looks too good to be true → skip.

## Available Providers (Verified 2026-06-25)

| Provider | Model | Context | API Status |
|----------|-------|---------|------------|
| Xiaomi MiMo | mimo-v2.5-pro | 1M | ✅ Working |
| DeepSeek | deepseek-v4-flash | 1M | ✅ Working |
| Vilao.ai | mn/Minimax-M3 | 1M | ❌ API key invalid |
| Local 9Router | Hermes_minimax-m3 | 1M | ⚠️ Not running |

## References

- `references/awesome-molt-ecosystem.md` — 230+ platform analysis, 50 rounds
- `references/upwork-profile-setup.md` — Full Upwork setup workflow
