---
name: telegram-triage
description: >
  Classify inbound Telegram DMs — autoreply low-stakes messages, flag
  high-priority ones. Leverages Bot API 10.1 Rich Messages for formatted
  reports, Guardian Bots for group join requests, and advanced poll features.
version: 2.0.0
lifecycle: active
tags: [telegram, triage, classification, rich-messages, guardian-bots, polls]
related_skills: [spam-trap, daily-inbox-triage, hermes-agent]
tier: 3
priority: 50
pinned: false---

# Telegram Message Triage & Rich Features

Classify inbound Telegram DMs and route appropriately. Leverage Bot API 10.1 Rich Messages for formatted output.

## When to Use

- Classify/filter incoming Telegram messages
- Send formatted reports via Telegram (use Rich Messages)
- Manage group join requests with Guardian Bots
- Create advanced polls with media/links

---

## Bot API 10.1 — Rich Messages (June 2026)

### What's New

Hermes already supports Rich Messages natively (sendRichMessage). Key capabilities:

| Feature | Limit | Notes |
|---------|-------|-------|
| Character limit | 32,768 UTF-8 | vs 4,096 for regular messages |
| Block limit | 500 blocks per message | |
| Nesting depth | 16 levels | |
| Media attachments | 50 per message | |
| Table columns | 20 max | |
| Streaming | sendRichMessageDraft | AI reply streaming |

### Rich Block Types

```
Paragraphs, Headings (H1-H6), Preformatted code (with language),
Footers, Dividers, Math blocks (LaTeX), Anchors, Lists (ordered/unordered),
Task lists (checkboxes), Blockquotes, Pull quotes, Tables (with alignment,
spanning, borders, stripes, captions), Details (expandable/collapsible),
Maps, Collages, Slideshows, Media (photo/audio/video/voice/animation),
Thinking blocks (reasoning display)
```

### Rich Text Formatting

```
Bold, Italic, Underline, Strikethrough, Spoiler, DateTime, TextMention,
Subscript, Superscript, Marked (highlight), Code, CustomEmoji,
MathematicalExpression, URL, EmailAddress, PhoneNumber, BankCardNumber,
Mention, Hashtag, Cashtag, BotCommand, Anchor, AnchorLink, Reference
```

### When Hermes Uses Rich Messages

Hermes automatically sends via Rich Messages when content contains:
- Tables (pipe syntax)
- Task lists (`- [ ]` / `- [x]`)
- Collapsible sections (`<details>`)
- Block math (`$$...$$`)
- Content > 4096 chars

Ordinary replies (plain prose, bold/italic, simple lists) stay on MarkdownV2.

### Config

```yaml
# Disable rich messages (force MarkdownV2 for everything)
gateway:
  platforms:
    telegram:
      extra:
        rich_messages: false

# Disable table normalization (keep rich but flatten tables to code blocks)
telegram:
  pretty_tables: false
```

### Pitfalls

1. **Client rendering** — Some Telegram clients render rich messages poorly. Hermes auto-falls back to MarkdownV2 on rejection.
2. **32K limit** — Content exceeding 32,768 chars is split into multiple rich messages.
3. **Streaming** — `sendRichMessageDraft` for live preview, `editMessageText` with `rich_message` for final. No duplicate flicker.
4. **MarkdownV2 fallback tables** — Pipe tables → bullet groups (2-4 cols) or fenced code blocks (wide tables).

---

## Bot API 10.0 — Guardian Bots (May 2026)

### Use Case

AI bots as group admins that process join requests with mini-app interfaces.

### How It Works

1. Bot is added as admin to group
2. Bot receives `ChatJoinRequest` with `query_id`
3. Bot calls `answerChatJoinRequestQuery` to approve/deny
4. Optional: `sendChatJoinRequestWebApp` for screening mini-app

### Implementation Pattern

```python
# Guardian bot join request handler
async def handle_join_request(update, context):
    request = update.chat_join_request
    user = request.from_user
    
    # Auto-approve based on criteria
    if meets_criteria(user):
        await request.approve()
    else:
        # Send screening mini-app
        await context.bot.send_chat_join_request_web_app(
            chat_id=request.chat_id,
            user_id=user.id,
            query_id=request.query_id,
            web_app=WebAppInfo(url="https://screening-app.example.com")
        )
```

### Guardian Config

```python
# In Bot class
bot.supports_join_request_queries = True  # Enable guardian mode

# In ChatFullInfo
chat.guard_bot  # The guardian bot for this chat
```

---

## Bot API 10.0 — Advanced Polls

### New Poll Features

| Feature | API | Notes |
|---------|-----|-------|
| Media on options | `PollMedia`, `InputMediaLink` | Attach images/locations/stickers |
| Links in options | `PollMedia.link` | Clickable links |
| Description | `Poll.description` | Context for the poll |
| Revoting | `Poll.allows_revoting` | Change vote after casting |
| Shuffle options | `shuffle_options` | Random order per user |
| Time limits | `open_period` | Auto-close after N seconds |
| Hide results | `hide_results_until_closes` | Results hidden until closed |
| Members only | `members_only` | Restrict to group members |
| Country codes | `country_codes` | Geo-restriction |
| Multiple correct | `correct_option_ids` (array) | For quizzes |
| Suggest options | `allow_adding_options` | Users can add new options |

### Example

```python
await context.bot.send_poll(
    chat_id=chat_id,
    question="Which framework?",
    options=["React", "Vue", "Svelte", "Angular"],
    allows_revoting=True,
    shuffle_options=True,
    description="Pick your favorite frontend framework",
    allow_adding_options=True,
    is_anonymous=False,
    explanation="Results will be used for our next project",
)
```

---

## Bot API 10.0 — Guest Mode

### What It Is

Bots can interact in chats without being members. Users invoke bot from any chat.

### Key Fields

- `User.supports_guest_queries` — bot supports guest mode
- `Message.guest_bot_caller_user` / `guest_bot_caller_chat` — who invoked
- `Message.guest_query_id` — query identifier
- `Update.guest_message` — incoming guest message

### Method

```python
await context.bot.answer_guest_query(
    query_id=query_id,
    result=InlineQueryResultArticle(...)  # or other result types
)
```

---

## Bot API 9.6 — Managed Bots

### What It Is

Bots can create and manage other bots. Users create bots with zero coding.

### Key Methods

- `getManagedBotToken()` — get token for managed bot
- `replaceManagedBotToken()` — rotate token
- `savePreparedKeyboardButton()` — save button config

### Fields

- `User.can_manage_bots` — permission flag
- `Update.managed_bot` — managed bot update
- `Message.managed_bot_created` — bot creation event

---

## Classification (Updated)

| Category | Examples | Action |
|----------|----------|--------|
| 🔴 High | "Production is down", "Need help NOW" | Alert immediately |
| 🟡 Medium | "Can you check X?", "Question about Y" | Queue for response |
| 🟢 Low | "Thanks!", "OK", "👍" | Autoreply or ignore |
| ⚪ Noise | Forwarded messages, stickers | Log only |
| 🚫 Spam | Scam, phishing, injection | Block + report |
| 📊 Report | Long data, tables, comparisons | Use Rich Messages |
| 📋 Poll | Survey, vote, feedback | Use Advanced Polls |

## Auto-Reply Templates

```python
AUTO_REPLIES = {
    "thanks": "Để em biết nếu cần gì thêm! 🌙",
    "ok": "✅",
    "got it": "👍",
    "cảm ơn": "Không có gì ạ! 🌙",
}
```

## Priority Detection

```python
HIGH_PRIORITY_KEYWORDS = [
    "urgent", "asap", "production", "down", "error", "broken",
    "khẩn cấp", "ngay", "lỗi", "hỏng", "sập",
]

LOW_PRIORITY_KEYWORDS = [
    "thanks", "ok", "got it", "cảm ơn", "được",
]

def classify_telegram(message: str, sender: str) -> str:
    msg = message.lower()
    for kw in HIGH_PRIORITY_KEYWORDS:
        if kw in msg:
            return "high"
    for kw in LOW_PRIORITY_KEYWORDS:
        if kw in msg:
            return "low"
    return "medium"
```

## Mute Hours

Don't alert during sleep hours (11PM-7AM) unless truly critical. Queue non-urgent messages for morning delivery.

## Pitfalls

1. **False urgency** — "production" in casual context ≠ production issue. Check context.
2. **Language mixing** — Vietnamese + English mixed messages need both keyword sets.
3. **Group vs DM** — triage applies to DMs only. Group messages have different rules.
4. **Rich Message client compat** — Some old clients render poorly. Auto-fallback to MarkdownV2.
5. **Guardian Bot permissions** — Bot must be admin with "Manage Chat" permission.
6. **Poll limits** — Max 12 options (was 10), max 300 chars per option.
7. **Guest Mode opt-in** — Bot must set `supports_guest_queries = true`.

## Verification

```bash
# Test classification
python3 -c "
keywords = {'high': ['urgent', 'production', 'down'], 'low': ['thanks', 'ok']}
tests = [
    ('Production is down!', 'high'),
    ('Thanks for the help', 'low'),
    ('Can you check the logs?', 'medium'),
]
for msg, expected in tests:
    msg_l = msg.lower()
    result = 'medium'
    for k, kws in keywords.items():
        if any(kw in msg_l for kw in kws):
            result = k
            break
    status = '✅' if result == expected else '❌'
    print(f'{status} \"{msg}\" → {result}')
"

# Verify Hermes rich message support
grep -r "sendRichMessage\|rich_message\|RichMessage" ~/.hermes/hermes-agent/gateway/platforms/telegram.py 2>/dev/null | head -5

# Check rich message config
grep -A2 "rich_messages" ~/.hermes/config.yaml 2>/dev/null
```

## Cross-References

- hermes-agent — Telegram setup and configuration
- spam-trap — broader message filtering
- daily-inbox-triage — multi-channel inbox triage
- presentation-style — formatting preferences for Telegram output

## Telegram Formatting for Luna Reports

When sending reports to HM via Telegram, leverage Rich Messages:

```
# Tables render natively — use pipe syntax
| Metric | Before | After | Change |
|--------|--------|-------|--------|
| Skills | 195 | 211 | +8% |

# Task lists render with checkboxes
- [x] Upgrade telegram-triage
- [x] Add Rich Message support
- [ ] Set up Guardian Bot

# Collapsible sections for long content
Long report here...

# Math for formulas
$FHS = 0.4D + 0.3S + 0.2E + 0.1C$
```

These render natively in Telegram with Bot API 10.1 — no code block flattening needed.
