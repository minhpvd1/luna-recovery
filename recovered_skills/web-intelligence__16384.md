---
name: web-intelligence
description: >
  Unified search, scraping, and web intelligence for Hermes. Tier S/A/B/C search stack
  with SearXNG (self-hosted, unlimited) + Tavily + Brave fallback chain. Includes
  scraping tools (Playwright, Crawl4AI), anti-bot bypass, site mapping, domain recon.
  Triggers on 'search', 'web search', 'scrape', 'crawl', 'web data', 'site map',
  'domain intel', 'find information online'.
version: 2.1.0
lifecycle: active
tier: 1
priority: 80
pinned: false
tags: [search, web, scraping, intelligence, searxng, tavily, brave, research]
related_skills: [do, deep-research, chom, arxiv, iterative-retrieval]
---

# 🌐 Web Intelligence — Search Stack v1.0

> "Search là mắt của AI. Mắt rõ = não sáng."

## When to Load

- Search web for any topic
- Scrape/crawl websites
- Map site structure
- Domain reconnaissance
- Bypass anti-bot protection
- Extract structured data from web

## Search Stack — 5 Tiers (2026-06-27)

```
TIER S — PRIMARY (miễn phí, unlimited)
├── SearXNG (self-hosted, localhost:8888)
│   └── Engines: Google, Bing, DDG, Brave, Startpage, Yahoo, Wikipedia, GitHub
│   └── Method: POST + JSON
│   └── Docker auto-restart
├── Exa (semantic search, via mcporter)
│   └── Best for: AI-optimized semantic search, meaning-based
│   └── Command: mcporter call 'exa.web_search_exa(query: "...", numResults: 5)'

TIER A — FALLBACK (khi SearXNG bận/down)
├── Tavily (AI-optimized, 1000/month free)
│   └── Best for: AI research, summary snippets
│   └── Key: TAVILY_API_KEY in ~/.hermes/.env
├── Brave Search (general, 2000/month free)
│   └── Best for: General web search
│   └── Key: BRAVE_API_KEY in ~/.hermes/.env

TIER B — SPECIALIZED (theo task)
├── GitHub MCP → Code search (code, issues, PRs, repos)
├── Context7 → Docs/libraries search
├── x_search → Twitter/X search (Grok)
├── arxiv → Academic papers
├── DO pipeline → Deep research (6 phases)
├── Agent-Reach → 13 platforms routing (see below)

TIER C — SCRAPING (khi cần full content)
├── Jina Reader → Read any URL as markdown (curl "https://r.jina.ai/URL")
├── web_extract → Simple pages (Hermes built-in)
├── Playwright → JS/SPA pages (browser_*)
├── Crawl4AI → Structured extraction
├── curl/wget/xh → Terminal HTTP

TIER D — SOCIAL PLATFORMS (cần cookie/login)
├── Twitter/X → twitter-cli (cookie)
├── Reddit → rdt-cli (cookie)
├── Bilibili → bili-cli (search free, subtitles need login)
├── XiaoHongShu → xiaohongshu-mcp (login)
├── LinkedIn → linkedin-mcp (cookie)
├── Podcast → agent-reach transcribe (Whisper)
```

## Routing Logic

```
Task → Code/GitHub? → GitHub MCP
     → Docs/Lib?    → Context7
     → Academic?     → arxiv + DO
     → Twitter/X?   → x_search
     → General?      → SearXNG → Tavily → Brave
     → Full content? → web_extract → Playwright → Crawl4AI
```

## SearXNG Setup Recipe

Full Docker setup recipe: `references/searxng-setup.md`

Quick start:
```bash
docker run -d --name searxng --restart unless-stopped \
  -p 8888:8080 \
  -v ~/searxng/settings.yml:/etc/searxng/settings.yml:ro \
  -v ~/searxng/limiter.toml:/etc/searxng/limiter.toml:ro \
  searxng/searxng
```

## SearXNG Usage (Primary)

### CLI (POST + JSON)

```bash
# Text search
curl -s -X POST "http://localhost:8888/search" \
  -d "q=your+query&format=json" | python3 -c "
import json,sys
d=json.load(sys.stdin)
for r in d.get('results',[])[:5]:
    print(f\"{r['title']}\n  {r['url']}\n  {r.get('content','')[:100]}\n\")
"

# News search
curl -s -X POST "http://localhost:8888/search" \
  -d "q=breaking+news&format=json&categories=news"

# Image search
curl -s -X POST "http://localhost:8888/search" \
  -d "q=query&format=json&categories=images"

# Vietnamese results
curl -s -X POST "http://localhost:8888/search" \
  -d "q=query&format=json&language=vi"

# Time-filtered (day/week/month/year)
curl -s -X POST "http://localhost:8888/search" \
  -d "q=query&format=json&time_range=week"
```

### Python (via execute_code)

```python
import subprocess, json

def searxng_search(query, max_results=10, categories="general", language="vi"):
    r = subprocess.run(
        ["curl", "-s", "-X", "POST", "http://localhost:8888/search",
         "-d", f"q={query}&format=json&categories={categories}&language={language}"],
        capture_output=True, text=True, timeout=30
    )
    data = json.loads(r.stdout)
    return data.get('results', [])[:max_results]
```

### Health Check

```bash
# Quick health check
curl -s -o /dev/null -w "%{http_code}" http://localhost:8888/
# Should return 200

# Full search test
curl -s -X POST "http://localhost:8888/search" -d "q=test&format=json" | \
  python3 -c "import json,sys; d=json.load(sys.stdin); print(f'{len(d.get(\"results\",[]))} results')"
```

## Tavily Usage (Fallback A)

```python
import subprocess, json

def tavily_search(query, max_results=5):
    api_key = subprocess.run(
        ["grep", "TAVILY_API_KEY", "/home/hoangminh/.hermes/.env"],
        capture_output=True, text=True
    ).stdout.strip().split("=", 1)[1]
    
    r = subprocess.run(
        ["curl", "-s", "-X", "POST", "https://api.tavily.com/search",
         "-H", "Content-Type: application/json",
         "-d", json.dumps({"api_key": api_key, "query": query, "max_results": max_results})],
        capture_output=True, text=True, timeout=30
    )
    return json.loads(r.stdout).get('results', [])
```

## Brave Search Usage (Fallback B)

```python
import subprocess, json

def brave_search(query, count=5):
    api_key = subprocess.run(
        ["grep", "BRAVE_API_KEY", "/home/hoangminh/.hermes/.env"],
        capture_output=True, text=True
    ).stdout.strip().split("=", 1)[1]
    
    r = subprocess.run(
        ["curl", "-s", f"https://api.search.brave.com/res/v1/web/search?q={query}&count={count}",
         "-H", f"X-Subscription-Token: {api_key}"],
        capture_output=True, text=True, timeout=30
    )
    return json.loads(r.stdout).get('web', {}).get('results', [])
```

## Fallback Chain Logic

```python
def smart_search(query, max_results=10):
    """Search with automatic fallback chain."""
    # 1. Try SearXNG first
    try:
        results = searxng_search(query, max_results)
        if results:
            return {"source": "searxng", "results": results}
    except:
        pass
    
    # 2. Fallback to Tavily
    try:
        results = tavily_search(query, max_results)
        if results:
            return {"source": "tavily", "results": results}
    except:
        pass
    
    # 3. Fallback to Brave
    try:
        results = brave_search(query, max_results)
        if results:
            return {"source": "brave", "results": results}
    except:
        pass
    
    return {"source": "none", "results": []}
```

## Scraping Tools

### web_extract (Simple pages)
Hermes built-in. Use for simple HTML pages without JS.

### Playwright (JS/SPA pages)
```bash
# Install if needed
pip install playwright && python -m playwright install chromium
```
Use `browser_*` tools for JS-heavy sites.

### Crawl4AI (Structured extraction)
```bash
pip install crawl4ai
```
Best for extracting structured data from complex pages.

### curl/wget/xh (Terminal HTTP)
```bash
# Quick fetch
curl -sL "https://example.com" | head -100
xh GET "https://example.com"
wget -qO- "https://example.com"
```

## Anti-Bot Patterns

### 4-Tier Detection
1. **Tier 1 (Simple):** No bot detection → curl/xh
2. **Tier 2 (Medium):** Basic bot detection → User-Agent + headers
3. **Tier 3 (Hard):** JS-based detection → Playwright
4. **Tier 4 (Extreme):** Cloudflare/bot protection → undetected-chromedriver

### User-Agent Rotation
```python
import random
agents = [
    "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36",
    "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36",
    "Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36",
]
ua = random.choice(agents)
```

## Site Mapping

```bash
# Using katana (if installed)
katana -u "https://example.com" -d 3 -jc

# Using sitemap.xml
curl -s "https://example.com/sitemap.xml" | grep -o '<loc>[^<]*</loc>'

# Manual crawl
curl -sL "https://example.com" | grep -oP 'href="[^"]*"' | sort -u
```

## Domain Reconnaissance

```bash
# WHOIS
python3 -c "import socket; print(socket.getfqdn('example.com'))"

# DNS
dig example.com A +short
dig example.com MX +short
dig example.com NS +short

# Subdomains (passive)
curl -s "https://crt.sh/?q=%25.example.com&output=json" | python3 -c "
import json,sys
data = json.load(sys.stdin)
domains = set(d['name_value'] for d in data)
for d in sorted(domains):
    print(d)
"
```

## Monitoring

### Healthcheck Script
```bash
#!/bin/bash
# ~/.hermes/scripts/search-healthcheck.sh

# Check SearXNG
SEARXNG=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:8888/)
if [ "$SEARXNG" != "200" ]; then
    echo "⚠️ SearXNG DOWN — restarting..."
    docker restart searxng
    sleep 5
fi

# Check search test
RESULTS=$(curl -s -X POST "http://localhost:8888/search" -d "q=test&format=json" | python3 -c "import json,sys; print(len(json.load(sys.stdin).get('results',[])))" 2>/dev/null)
if [ "$RESULTS" -lt 1 ]; then
    echo "⚠️ SearXNG returning 0 results — check upstream engines"
fi
```

## Agent-Reach Integration (43K⭐, v1.5.0)

Agent-Reach = capability layer cho 13 platforms. Skill: `~/.hermes/skills/research/agent-reach/`

### Zero-config channels (luôn hoạt động)

| Platform | Tool | Command |
|----------|------|---------|
| Semantic search | Exa via mcporter | `mcporter call 'exa.web_search_exa(query: "...", numResults: 5)'` |
| Read any URL | Jina Reader | `curl -s "https://r.jina.ai/URL"` |
| Bilibili search | bili-cli | `bili search "query"` |
| RSS/Atom | feedparser | Python `feedparser.parse(url)` |
| YouTube subtitles | yt-dlp | `yt-dlp --write-auto-subs --skip-download URL` |
| GitHub | gh CLI | `gh repo view owner/repo` |
| Web (any) | curl/xh | Standard HTTP |

### Social channels (cần cookie)

| Platform | Tool | Auth | Command |
|----------|------|------|---------|
| Twitter/X | twitter-cli | Cookie | `pipx install twitter-cli` + cookie |
| Reddit | rdt-cli | Cookie | `pipx install rdt-cli` + cookie |
| XiaoHongShu | OpenCLI/mcp | Login | `mcporter call 'xiaohongshu.search_feeds(...)'` |
| LinkedIn | linkedin-mcp | Cookie/Jina | `mcporter call 'linkedin-scraper.search_people(...)'` |
| Podcast | Whisper | API key | `agent-reach transcribe URL` |
| Xueqiu | xueqiu-cli | Config | Stock quotes + community |

### Cookie setup pattern

Chi tiết: `skill plugin-integration-workflow` → `references/cookie-auth-pattern.md`

```
1. Browser login → platform.com
2. Cài extension "Cookie-Editor" (Chrome/Edge)
3. Export cookie → JSON
4. Save to tool-specific config location
5. Verify: <tool> <test-command>
```

Config locations:
- Twitter: `agent-reach configure twitter-cookies "auth_token=...; ct0=..."`
- Reddit: `~/.config/rdt-cli/credential.json` (JSON format with cookies dict)
- LinkedIn: `mcporter config add linkedin-scraper ...`

### Cookie setup pattern

```
1. Browser login → platform.com
2. Install Cookie-Editor extension (Chrome/Edge)
3. Export cookie → JSON
4. Save to ~/.agent-reach/<platform>_cookies.json
5. Configure: agent-reach configure <platform>-cookies "key=value; key2=value2"
6. Verify: agent-reach doctor --json
```

Full CHOM case study: `references/agent-reach-chom-case-study.md` in chom skill.

### Updated Routing Logic

```
Task → Code/GitHub?    → GitHub MCP (gh)
     → Docs/Lib?       → Context7
     → Academic?        → arxiv + DO
     → Twitter/X?       → twitter-cli (cookie) → x_search (fallback)
     → Reddit?          → rdt-cli (cookie) → SearXNG (fallback)
     → LinkedIn?        → linkedin-mcp → Jina Reader (fallback)
     → Bilibili?        → bili-cli
     → Chinese social?  → XiaoHongShu mcp
     → Podcast?         → agent-reach transcribe
     → Semantic search? → Exa (mcporter)
     → General?         → SearXNG → Tavily → Brave
     → Full content?    → Jina Reader → web_extract → Playwright
```

## Pitfalls

- **Reddit blocks server IPs (2026-06-28):** Even with valid cookies, Reddit returns 403 from data center IPs. Workaround: SearXNG `site:reddit.com` search. `rdt login` only works on local machine.
- **Twitter cookie format:** `agent-reach configure twitter-cookies "auth_token=XXX; ct0=YYY"` (semicolon-separated key=value, NOT JSON). Get cookies from Cookie-Editor extension export.
- **rdt-cli credential location:** `~/.config/rdt-cli/credential.json` with `{"cookies": {"reddit_session": "...", "token_v2": "..."}, "source": "manual", "saved_at": timestamp}` format. REQUIRED_COOKIES = `{"reddit_session"}`.
- **Exa via mcporter:** `mcporter call 'exa.web_search_exa(query: "...", numResults: 5)'`. Config at `~/config/mcporter.json`. API key in `~/.hermes/.env` as `EXA_API_KEY`.
- **Jina Reader:** `curl -s "https://r.jina.ai/URL"` — reads any URL as markdown. Free, no API key. Fallback when web_extract fails.

- **SearXNG JSON blocked (GET):** `curl "http://localhost:8888/search?q=test&format=json"` returns 403 Forbidden. MUST use POST: `curl -X POST "http://localhost:8888/search" -d "q=test&format=json"`. Verified 2026-06-27. GET with format=json triggers bot detection even with limiter.toml disabled.
- **SearXNG settings volume mount:** Must mount both `settings.yml` AND `limiter.toml` for JSON API to work. Without limiter.toml, bot detection blocks programmatic access.
- **SearXNG engines fail silently:** If upstream engines (Google, Bing) block your IP, SearXNG still returns results from other engines — check `unresponsive_engines` field in JSON response to know which ones failed.
- **DDG blocked on this IP:** Use SearXNG (gộp DDG + nhiều engine khác)
- **Tavily/Brave quota exhausted:** Fallback chain auto-skips
- **SearXNG container stops:** Docker restart policy handles it
- **Rate limit:** SearXNG handles multi-engine, spread load
- **Anti-bot Tier 4:** Need undetected-chromedriver or manual
- **Reddit blocks server IPs (2026-06-28):** Reddit returns 403 "Blocked" from data center IPs even with valid cookies. Workaround: use SearXNG `site:reddit.com` search, or run `rdt login` on local machine (not server). Not a cookie issue — Reddit detects server-origin requests.
- **Twitter cookie format:** `agent-reach configure twitter-cookies "auth_token=XXX; ct0=YYY"` — semicolon-separated key=value pairs, NOT JSON. Get values from Cookie-Editor browser extension export.
- **rdt-cli credential location:** `~/.config/rdt-cli/credential.json` format: `{"cookies": {"reddit_session": "JWT...", ...}, "source": "manual", "saved_at": timestamp}`. Minimum required: `reddit_session` cookie.
- **Exa via mcporter:** Config at `~/config/mcporter.json`. Search: `mcporter call 'exa.web_search_exa(query: "...", numResults: 5)'`. Requires EXA_API_KEY in env.
- **Jina Reader:** Free, no API key. `curl -s "https://r.jina.ai/URL"` returns markdown. Works for any URL including LinkedIn public profiles.
- **Reddit IP blocked (2026-06-27):** Reddit blocks data center IPs. Even with valid cookies, `rdt whoami` returns 403. Workaround: search Reddit via SearXNG `site:reddit.com+query`.
- **Exa API key:** Stored in `~/.hermes/.env` as EXA_API_KEY. mcporter config at `~/config/mcporter.json`. Test: `mcporter call 'exa.web_search_exa(query: "test", numResults: 3)'`
- **Twitter cookie setup:** `pipx install twitter-cli` + `agent-reach configure twitter-cookies "auth_token=XXX; ct0=YYY"`. Cookie expires ~2 years. `twitter search` may fail due to GraphQL changes — retry once, then `pipx upgrade twitter-cli`.

## When to Use

- Any web search task
- Scraping/crawling websites
- Site structure mapping
- Domain reconnaissance
- Bypassing bot protection

## When NOT to Use

- Code search → use GitHub MCP directly
- Docs search → use Context7 directly
- Academic papers → use arxiv skill directly
# Verify: skill loaded successfully if this section appears.

## Example

```bash
# Load this skill for research tasks
skill_view(name='web-intelligence')
# Follow the r