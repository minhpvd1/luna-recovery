---
name: web-scraping-crawling
description: >
  Web scraping and crawling tools for AI/LLM pipelines — extract structured
  data from websites. Triggers on 'scrape', 'crawl', 'extract data', 'web data'.
version: 1.1.0
lifecycle: active
tags: [scraping, crawling, web, extraction, data]
related_skills: [luna-web-tools, site-mapper, deep-research]
tier: 3
priority: 50
pinned: false---

# Web Scraping & Crawling

Extract structured data from websites for AI/LLM pipelines.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: web scraping crawling


## Tools Comparison

| Tool | Best For | Anti-Bot | Speed |
|------|----------|----------|-------|
| web_extract | Simple pages | Medium | Fast |
| browser | JS-rendered | High | Slow |
| curl + jq | API endpoints | None | Fast |
| BeautifulSoup | HTML parsing | None | Fast |
| Scrapy | Large-scale | Medium | Fast |
| Camofox | Stealth | High | Medium |

## Scraping Patterns

### Pattern 1: Simple Page (web_extract)

```python
from hermes_tools import web_extract

result = web_extract(["https://example.com/article"])
content = result["results"][0]["content"]
print(content[:1000])
```

### Pattern 2: JS-Rendered (browser)

```python
# Use browser for SPAs, React, Next.js sites
browser_navigate("https://app.example.com")
snapshot = browser_snapshot(full=True)
# Parse snapshot for data
```

### Pattern 3: API Endpoint (curl + jq)

```bash
# JSON API
curl -s "https://api.example.com/data" | jq '.results[] | {name, value}'

# With auth
curl -s -H "Authorization: Bearer $TOKEN" "https://api.example.com/data"
```

### Pattern 4: Structured Extraction (BeautifulSoup)

```python
from bs4 import BeautifulSoup
import requests

response = requests.get("https://example.com")
soup = BeautifulSoup(response.text, 'html.parser')

# Extract all links
links = [a['href'] for a in soup.find_all('a', href=True)]

# Extract all headings
headings = [h.text.strip() for h in soup.find_all(['h1', 'h2', 'h3'])]

# Extract table data
tables = []
for table in soup.find_all('table'):
    rows = []
    for tr in table.find_all('tr'):
        cells = [td.text.strip() for td in tr.find_all(['td', 'th'])]
        rows.append(cells)
    tables.append(rows)
```

## Anti-Bot Strategies

| Strategy | Implementation |
|----------|---------------|
| User-Agent rotation | Random UA per request |
| Rate limiting | 1-5 sec delay between requests |
| Proxy rotation | Different IP per request |
| Headless browser | Camofox for stealth |
| Cookie handling | Maintain session cookies |

## Scraping Workflow

```
1. Identify target URL
2. Check robots.txt
3. Select tool (web_extract / browser / curl)
4. Extract data
5. Clean and validate
6. Store results
```

## BeautifulSoup Quick Reference

```python
from bs4 import BeautifulSoup
import requests

# Fetch page
response = requests.get(url, headers={"User-Agent": "Mozilla/5.0"})
soup = BeautifulSoup(response.text, 'html.parser')

# Find elements
title = soup.find('h1').text
links = [a['href'] for a in soup.find_all('a', href=True)]
paragraphs = [p.text for p in soup.find_all('p')]
tables = soup.find_all('table')

# CSS selectors
items = soup.select('.class-name')
first = soup.select_one('#element-id')
```

## Anti-Bot Strategies

| Strategy | Implementation |
|----------|---------------|
| User-Agent rotation | Random UA per request |
| Rate limiting | 1-5 sec delay |
| Proxy rotation | Different IP per request |
| Headless browser | Camofox for stealth |
| Cookie handling | Maintain session |

## Pitfalls

1. **robots.txt** — respect robots.txt. Don't scrape sites that explicitly block bots.
2. **Rate limiting** — too fast = blocked. 1 req/sec is usually safe.
3. **Legal** — scraping may violate ToS. Check before scraping.
4. **Dynamic content** — JS-rendered content needs browser, not curl.
5. **Data quality** — scraped data is messy. Always clean and validate.
- **Stale data** — web results age. Check publication dates. Prefer recent sources.
- **Source bias** — cross-reference multiple sources. Don't trust single-source claims.

## Verification

```bash
# Check tools
which curl && echo "✅ curl: OK"
python3 -c "from bs4 import BeautifulSoup; print('✅ bs4: OK')" 2>/dev/null || echo "⚠️ bs4: not installed"
```


## Examples

```bash
# Load this skill when relevant triggers match
skill_view(name='web-scraping-crawling')
# Follow the numbered steps in the skill
# Verify results after each major step
```

## Cross-References

- luna-web-tools — anti-bot detection, stealth scraping
- site-mapper — map all URLs of a site
- deep-research — research pipeline using scraped data

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

