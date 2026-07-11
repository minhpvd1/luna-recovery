---
name: web-search-providers
description: >
  Configure, compare, and troubleshoot web search + extraction backends.
  Triggers on 'web search', 'search provider', 'configure search'.
version: 1.4.0
lifecycle: active
tags: [search, web, providers, configuration, troubleshooting, searxng]
related_skills: [luna-web-tools, deep-research]
tier: 3
priority: 50
pinned: false
---

# Web Search Providers

Configure and use web search and extraction backends.

## When to Use

- Task matches this skill's domain
- Need specialized approach for: web search providers

## Available Providers

| Provider | Strength | Free Tier | API Key | Self-host? |
|----------|----------|-----------|---------|------------|
| **SearXNG** | Meta-engine (70+ sources) | **∞ unlimited** | ❌ None needed | ✅ Docker |
| Tavily | AI-optimized | 1000/month | TAVILY_API_KEY | ❌ |
| Brave | General search | 2000/month | BRAVE_API_KEY | ❌ |
| Exa | Semantic search | 1000/month | EXA_API_KEY | ❌ |
| xAI | Twitter/X search | Included | XAI_API_KEY | ❌ |
| Serper | Google results, fastest | 2500 first | SERPER_API_KEY | ❌ |
| SerpAPI | Most comprehensive | 100/month | SERPAPI_KEY | ❌ |

## Provider Selection

```
Unlimited free / no API key → SearXNG (self-hosted, see references/searxng-self-hosted.md)
Semantic search (meaning) → Exa
AI-optimized (LLM-friendly) → Tavily
General web search → Brave
Twitter/X search → xAI
Fallback → Google
```

## Configuration

```yaml
# ~/.hermes/config.yaml — actual Hermes config keys
web:
  search_backend: searxng        # or exa, tavily, brave
  searxng_url: http://localhost:8888  # only for searxng
  extract_backend: exa
  backend: exa
```

```bash
# Via CLI
hermes config set web.search_backend searxng
hermes config set web.searxng_url http://localhost:8888
```

API keys go in `~/.hermes/.env`:
```
TAVILY_API_KEY=tvly-....
BRAVE_API_KEY=BSAb....
```

## Usage

```bash
# Web search (auto-routes to configured backend)
web_search("latest AI research 2026")

# Specific provider
web_search("query", provider="exa")
web_search("query", provider="tavily")
web_search("query", provider="brave")
```

## Extraction

```bash
# Extract content from URL
web_extract(["https://example.com/article"])

# Extract multiple URLs
web_extract(["url1", "url2", "url3"])  # max 5 per call
```

## Provider Comparison Matrix

| Feature | SearXNG | Exa | Tavily | Brave | xAI |
|---------|---------|-----|--------|-------|-----|
| Self-hosted | ✅ | ❌ | ❌ | ❌ | ❌ |
| Unlimited free | ✅ | ❌ | ❌ | ❌ | ❌ |
| Semantic search | ❌ | ✅ | ✅ | ❌ | ❌ |
| AI-optimized | ❌ | ❌ | ✅ | ❌ | ❌ |
| Twitter/X | ❌ | ❌ | ❌ | ❌ | ✅ |
| Image search | ✅ | ❌ | ❌ | ✅ | ❌ |
| News search | ✅ | ✅ | ✅ | ✅ | ✅ |
| JSON API | ✅ (POST) | ✅ | ✅ | ✅ | ✅ |

## Search Query Optimization

### Bad Queries

```
❌ "AI" — too broad, millions of results
❌ "what is the best way to do things" — vague
❌ "help" — no context
```

### Good Queries

```
✅ "SQLite WAL mode concurrent reads performance 2026"
✅ "Python asyncio vs threading for I/O-bound tasks"
✅ "React 19 new features vs React 18"
✅ "best practices for JWT token refresh rotation"
```

### Query Patterns

| Pattern | Example |
|---------|---------|
| Comparison | "X vs Y for Z use case" |
| Best practice | "best practices for X in Y context" |
| How-to | "how to implement X in Y framework" |
| Troubleshooting | "X error when Y in Z environment" |
| Recent | "X 2026 latest" or "X this year" |

## Routing Logic (Task-Type → Provider)

```
Task received
  → Code/GitHub?     → GitHub MCP (search_code, search_issues, search_pr)
  → Docs/Library?    → Context7 (query_docs, resolve_library_id)
  → Academic paper?  → arxiv skill + DO pipeline
  → Twitter/X?       → x_search (Grok)
  → Vietnamese?      → SearXNG (default_lang=vi, best VN results)
  → General search?  → SearXNG → Tavily → Brave (fallback chain)
  → Full content?    → web_extract → Playwright → Crawl4AI
```

## Fallback Chain

```
Primary (SearXNG) fails or slow
  → Tavily (AI-optimized, 1000/mo free)
  → Brave (general, 2000/mo free)
  → web_search (Hermes built-in, basic)
  → Report error with context
```

Config (future — not yet implemented in Hermes):
```yaml
search_stack:
  primary: searxng
  fallback_chain: [tavily, brave]
```

## Pitfalls

1. **SearXNG JSON requires POST** — GET with `?format=json` returns 403. Use `curl -X POST -d "q=query&format=json"`. See references/searxng-self-hosted.md.
2. **DDG blocked on datacenter IPs** — Use SearXNG (which aggregates DDG + 70 others) instead of direct DDG.
3. **SearXNG update breaks SSRF patch** — `docker pull searxng/searxng && docker restart searxng` — custom settings.yml persists via volume mount but check release notes.
4. **Overlapping skills** — 6+ search/web skills exist (duckduckgo-search, web-scraping-crawling, luna-web-tools, terminal-web-tools, site-mapper, domain-intel). Consider consolidating into umbrella `web-intelligence` skill. See references/search-stack-simulation.md.
5. Rate limits — each provider has different limits. Monitor usage.
6. API keys — keys must be in .env, not config.yaml.
7. Provider availability — if primary is down, auto-fallback to secondary.
8. Content quality — extraction quality varies by provider. Test with your typical URLs.
9. Cost — exceeding free tier = charges. Monitor usage.

## Verification

```bash
# Check API keys
for key in EXA_API_KEY TAVILY_API_KEY BRAVE_API_KEY XAI_API_KEY; do
    grep -q "^$key=" ~/.hermes/.env 2>/dev/null && echo "✅ $key: set" || echo "⚠️ $key: missing"
done

# Check SearXNG
curl -s -X POST "http://localhost:8888/search" -d "q=test&format=json" | python3 -c "
import json,sys; d=json.load(sys.stdin); print(f'✅ SearXNG: {len(d.get(\"results\",[]))} results')
" 2>/dev/null || echo "❌ SearXNG not running"
```

## References

- references/searxng-self-hosted.md — Full SearXNG setup, pitfalls, and comparison
- references/provider-research-2026.md — Original provider research
- references/exa-best-practices.md — Exa-specific patterns
- references/search-stack-simulation.md — 55-scenario simulation results and methodology

## Example

```bash
skill_view(name='web-search-providers')
```
