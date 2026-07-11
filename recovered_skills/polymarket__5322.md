---
name: polymarket
description: >
  Query Polymarket prediction markets — market data, prices, order books,
  and historical trends. Triggers on 'polymarket', 'prediction market',
  'market odds', 'betting market'.
version: 1.1.0
lifecycle: active
tags: [polymarket, prediction, markets, data, api]
related_skills: [deep-research, web-scraping-crawling]
tier: 3
priority: 50
pinned: false---

# Polymarket — Prediction Market Data

Query Polymarket for market data, prices, and trends.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: polymarket


## API Endpoints

| Endpoint | URL | Purpose |
|----------|-----|---------|
| Markets | gamma-api.polymarket.com/markets | List markets |
| Market | gamma-api.polymarket.com/markets/{id} | Single market |
| Events | gamma-api.polymarket.com/events | List events |
| Order Book | clob.polymarket.com/book | Order book |

## Usage

```bash
# List active markets
curl -s "https://gamma-api.polymarket.com/markets?active=true&limit=10" | python3 -m json.tool

# Search markets
curl -s "https://gamma-api.polymarket.com/markets?tag=politics&limit=5" | python3 -c "
import json, sys
markets = json.load(sys.stdin)
for m in markets:
    print(f\"{m.get('question', 'N/A')}\")
    print(f\"  Yes: {m.get('outcomePrices', ['?','?'])[0]}  No: {m.get('outcomePrices', ['?','?'])[1]}\")
    print()
"

# Get specific market
curl -s "https://gamma-api.polymarket.com/markets/{id}" | python3 -m json.tool
```

## Market Data Fields

| Field | Description |
|-------|-------------|
| `question` | Market question |
| `outcomePrices` | [yes_price, no_price] |
| `volume` | Total volume traded |
| `liquidity` | Current liquidity |
| `endDate` | Market resolution date |
| `active` | Whether market is active |
| `closed` | Whether market is closed |

## Analysis

```python
import json, requests

def get_market_summary(query: str) -> dict:
    """Get market summary for a query."""
    r = requests.get(
        "https://gamma-api.polymarket.com/markets",
        params={"active": "true", "limit": 5, "tag": query}
    )
    markets = r.json()
    
    results = []
    for m in markets:
        prices = m.get("outcomePrices", [0, 0])
        results.append({
            "question": m.get("question"),
            "yes_price": float(prices[0]) if len(prices) > 0 else 0,
            "no_price": float(prices[1]) if len(prices) > 1 else 0,
            "volume": m.get("volume", 0),
            "end_date": m.get("endDate"),
        })
    
    return results
```

## Market Analysis Script

```python
import requests
import json

def analyze_market(market_id: str) -> dict:
    """Analyze a Polymarket market."""
    r = requests.get(f"https://gamma-api.polymarket.com/markets/{market_id}")
    market = r.json()
    
    prices = market.get("outcomePrices", [0, 0])
    yes_price = float(prices[0]) if len(prices) > 0 else 0
    no_price = float(prices[1]) if len(prices) > 1 else 0
    
    return {
        "question": market.get("question"),
        "yes_probability": yes_price,
        "no_probability": no_price,
        "volume": market.get("volume", 0),
        "liquidity": market.get("liquidity", 0),
        "end_date": market.get("endDate"),
        "active": market.get("active"),
    }

def search_markets(query: str, limit: int = 5) -> list:
    """Search Polymarket markets."""
    r = requests.get(
        "https://gamma-api.polymarket.com/markets",
        params={"active": "true", "limit": limit, "tag": query}
    )
    return r.json()
```

## Market Data Fields

| Field | Description |
|-------|-------------|
| question | Market question |
| outcomePrices | [yes_price, no_price] |
| volume | Total volume traded |
| liquidity | Current liquidity |
| endDate | Market resolution date |
| active | Whether market is active |

## Pitfalls

1. **API changes** — Polymarket API may change without notice. Check docs for latest endpoints.
2. **Price ≠ probability** — market prices reflect trader sentiment, not true probability. Biases exist.
3. **Low liquidity** — some markets have thin order books. Prices may be unreliable.
4. **Rate limits** — unauthenticated API has rate limits. Add delays between requests.
5. **Resolution criteria** — understand how markets resolve before interpreting prices.
- **Stale data** — web results age. Check publication dates. Prefer recent sources.
- **Source bias** — cross-reference multiple sources. Don't trust single-source claims.

## Verification

```bash
# Test API access
curl -s "https://gamma-api.polymarket.com/markets?active=true&limit=1" | python3 -c "
import json, sys
data = json.load(sys.stdin)
if data:
    print(f'✅ Polymarket API: working')
    print(f'  Sample: {data[0].get(\"question\", \"N/A\")[:60]}')
else:
    print('⚠️ No markets returned')
" 2>/dev/null || echo "❌ API: failed"
```

## Cross-References

- deep-research — research pipeline using market data
- web-scraping-crawling — alternative scraping approaches

## Integration

- Works with other skills in the same category
- Can be chained with related workflows



## Examples

```bash
# Trigger: skill_view(name='polymarket')
# Category: research
# Follow numbered steps, verify after each major step

# Usage
skill_view polymarket
# Apply pattern
# Verify result
```
