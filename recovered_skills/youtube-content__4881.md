---
name: youtube-content
description: >
  Extract YouTube transcripts and transform into summaries, chapters, threads,
  blog posts. Use when user shares YouTube URL or wants video content.
  Triggers on 'youtube', 'video transcript', 'summarize video'.
version: 1.1.0
lifecycle: active
tags: [youtube, transcript, video, summary, content]
related_skills: [youtube-content, deep-research, ai-music]
tier: 3
priority: 50
pinned: false---

# YouTube Content Tool

Extract transcripts from YouTube videos and convert them into useful formats.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: youtube content


## Setup

```bash
# Install yt-dlp (already installed)
yt-dlp --version

# Install youtube-transcript-api
pip install youtube-transcript-api

# Or use yt-dlp for subtitles
yt-dlp --write-auto-sub --sub-lang en --skip-download <url>
```

## Usage

### Extract Transcript

```bash
# Method 1: youtube-transcript-api (Python)
python3 -c "
from youtube_transcript_api import YouTubeTranscriptApi
transcript = YouTubeTranscriptApi.get_transcript('VIDEO_ID')
for entry in transcript:
    print(f\"[{entry['start']:.1f}s] {entry['text']}\")
"

# Method 2: yt-dlp subtitles
yt-dlp --write-auto-sub --sub-lang en --skip-download --output '/tmp/%(id)s' <url>
cat /tmp/VIDEO_ID.en.vtt
```

### Get Video Info

```bash
# Metadata
yt-dlp --dump-json <url> | python3 -c "
import json, sys
data = json.load(sys.stdin)
print(f\"Title: {data['title']}\")
print(f\"Duration: {data['duration']}s\")
print(f\"Views: {data['view_count']}\")
print(f\"Channel: {data['channel']}\")
"
```

## Output Formats

### 1. Summary

```
VIDEO SUMMARY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Title: [title]
Channel: [channel]
Duration: [duration]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Key Points:
1. [point 1]
2. [point 2]
3. [point 3]

Main Takeaway: [one sentence]
```

### 2. Chapters

```
CHAPTERS:
00:00 — Introduction
02:15 — Topic 1
05:30 — Topic 2
10:45 — Topic 3
15:00 — Conclusion
```

### 3. Thread (Twitter/X)

```
🧵 Thread from [video title]

1/ [Main point]

2/ [Supporting detail]

3/ [Another detail]

4/ [Conclusion + link]
```

### 4. Blog Post

```markdown
# [Title]

## Introduction
[Hook paragraph]

## Key Insights
[Main content from video]

## Practical Takeaways
[Actionable items]

## Conclusion
[Summary]
```

## Workflow

```
1. Get video ID from URL
2. Extract transcript (youtube-transcript-api or yt-dlp)
3. Parse timestamps and text
4. Transform into desired format (summary/chapters/thread/blog)
5. Clean up auto-generated transcript (fix punctuation, remove filler)
```

## Pitfalls

1. **Auto-generated transcripts** — most YouTube transcripts are auto-generated. Expect errors in technical terms, names, and non-English words. Manual review needed.
2. **No transcript available** — some videos disable transcripts. Fallback to yt-dlp `--write-auto-sub` which generates its own.
3. **Language** — default is English. Use `--sub-lang vi` for Vietnamese videos. `--write-auto-sub` generates auto-subtitles in any language.
4. **Long videos** — 2+ hour videos produce massive transcripts. Summarize before transforming.
5. **Rate limiting** — youtube-transcript-api may rate-limit. Add delays between requests for bulk extraction.
6. **Copyright** — don't reproduce full transcripts publicly. Summarize and quote briefly.
7. **Timestamps** — auto-generated timestamps may drift. Use as rough guide, not exact.
- **Format compatibility** — not all players support all codecs. Test target format before batch conversion.
- **Large file handling** — stream instead of loading entire file into memory.

## Verification

```bash
# Check yt-dlp
which yt-dlp && echo "✅ yt-dlp: $(yt-dlp --version)" || echo "❌ yt-dlp: not installed"

# Check youtube-transcript-api
python3 -c "from youtube_transcript_api import YouTubeTranscriptApi; print('✅ youtube-transcript-api: OK')" 2>/dev/null || echo "⚠️ youtube-transcript-api: not installed"

# Quick test
yt-dlp --dump-json "https://www.youtube.com/watch?v=dQw4w9WgXcQ" 2>/dev/null | python3 -c "
import json, sys
data = json.load(sys.stdin)
print(f'✅ Video: {data[\"title\"][:50]}')
" || echo "⚠️ test failed"
```

## Cross-References

- ai-music — music/audio content extraction
- deep-research — research pipeline using video content
- gif-search — GIF/meme content search

## Integration

- Works with other skills in the same category
- Can be chained with related workflows



## Examples

```bash
# Trigger: skill_view(name='youtube-content')
# Category: media
# Follow numbered steps, verify after each major step

# Usage
skill_view youtube-content
# Apply pattern
# Verify result
```
