---
name: gif-search
description: >
  Search and download GIFs from Tenor API using curl and jq. Triggers on
  'gif', 'search gif', 'find gif', 'animated gif'.
version: 1.2.0
lifecycle: active
tags: [gif, search, tenor, animation, media]
related_skills: [image-generation]
tier: 3
priority: 50
pinned: false---

# GIF Search — Tenor API

Search and download GIFs using the Tenor API (free, owned by Google).


## When to Use

- Task matches this skill's domain
- Need specialized approach for: gif search


## Setup

Get a Tenor API key from https://developers.google.com/tenor/guides/quickstart (free). Set TENOR_API_KEY in your .env file.

## Search Command

Use curl to query the Tenor API endpoint. The search URL format is: https://tenor.googleapis.com/v2/search?q=QUERY&key=API_KEY&limit=5

Parse the JSON response with jq to extract GIF URLs. The URL path is: results[].media_formats.gif.url

## Download Command

Extract the first result URL from the search response using jq. Then use curl to download the GIF to a local file.

## API Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| q | Search query | required |
| limit | Results per page (max 50) | 20 |
| contentfilter | Content rating (off/low/medium/high) | medium |
| media_filter | Format filter (gif,tinygif) | gif,tinygif |
| pos | Pagination cursor | empty |

## Content Filter Levels

| Level | Description |
|-------|-------------|
| off | No filtering |
| low | Mild content |
| medium | Moderate filtering (recommended) |
| high | Strict filtering |

## Advanced Search Techniques

### Search with Multiple Keywords

```bash
# Combine keywords for better results
curl -s "https://tenor.googleapis.com/v2/search?q=cat+funny+fail&key=$TENOR_API_KEY&limit=5" | \
  jq -r '.results[] | "\(.content_description) — \(.media_formats.gif.url)"'
```

### Search by Category

```bash
# Featured/trending GIFs
curl -s "https://tenor.googleapis.com/v2/featured?key=$TENOR_API_KEY&limit=5" | \
  jq -r '.results[] | "\(.content_description)"'

# Search suggestions
curl -s "https://tenor.googleapis.com/v2/autocomplete?q=hel&key=$TENOR_API_KEY" | \
  jq -r '.results[]'
```

### Filter by Size

```bash
# Get tiny GIFs (for previews)
curl -s "https://tenor.googleapis.com/v2/search?q=thumbs+up&key=$TENOR_API_KEY&limit=5&media_filter=tinygif" | \
  jq -r '.results[0].media_formats.tinygif.url'

# Get full-size GIFs
curl -s "https://tenor.googleapis.com/v2/search?q=thumbs+up&key=$TENOR_API_KEY&limit=5&media_filter=gif" | \
  jq -r '.results[0].media_formats.gif.url'
```

## Download Script

```bash
#!/bin/bash
# gif-download — search and download GIF
QUERY="$1"
LIMIT="${2:-1}"

if [ -z "$QUERY" ]; then
    echo "Usage: gif-download <query> [limit]"
    exit 1
fi

# Search
RESULTS=$(curl -s "https://tenor.googleapis.com/v2/search?q=$(echo $QUERY | tr ' ' '+')&key=$TENOR_API_KEY&limit=$LIMIT&contentfilter=medium")

# Extract URLs
URLS=$(echo "$RESULTS" | jq -r '.results[].media_formats.gif.url')

# Download each
mkdir -p ~/Downloads/gifs
i=1
for url in $URLS; do
    filename="gif_${QUERY// /_}_${i}.gif"
    curl -s "$url" -o ~/Downloads/gifs/$filename
    echo "Downloaded: ~/Downloads/gifs/$filename"
    i=$((i+1))
done
```

## GIF Metadata

Each GIF result contains:

| Field | Description |
|-------|-------------|
| id | Unique GIF identifier |
| title | GIF title |
| content_description | Human-readable description |
| url | Tenor page URL |
| media_formats.gif.url | Direct GIF URL |
| media_formats.tinygif.url | Smaller GIF URL |
| media_formats.nanomp4.url | MP4 (smaller) |
| created | Creation timestamp |
| tags | Associated tags |

## Integration with Telegram

```python
# Send GIF via Telegram bot
import requests

def send_gif(chat_id: str, gif_url: str):
    """Send GIF to Telegram chat."""
    requests.post(
        f"https://api.telegram.org/bot{BOT_TOKEN}/sendAnimation",
        json={
            "chat_id": chat_id,
            "animation": gif_url,
        }
    )
```

## Pitfalls

1. API key required — Tenor API needs a key. Free tier has generous limits (1000 requests/day).
2. Rate limits — do not spam requests. Add delays between searches.
3. Content filter — always use contentfilter=medium or higher to avoid inappropriate content.
4. Download size — GIFs can be large (5-20MB). Use tinygif format for previews and smaller files.
5. API changes — Google may change the Tenor API. Check documentation for updates.
- **Format compatibility** — not all players support all codecs. Test target format before batch conversion.
- **Large file handling** — stream instead of loading entire file into memory.

## Verification

Check that TENOR_API_KEY is set in .env. Test with a simple search query. Verify the response contains results with valid URLs.


## Examples

```bash
# Trigger: skill_view(name='gif-search')
# Category: media
# Follow numbered steps, verify after each major step
```

## Cross-References

- image-generation — AI image generation (different approach, creates new images)
