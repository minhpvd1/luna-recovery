---
name: daily-inbox-triage
description: >
  Sweep inbox (email + Slack + Telegram DMs) and produce a prioritized
  summary. Triggers on 'inbox triage', 'check messages', 'daily digest'.
version: 1.1.0
lifecycle: active
tags: [inbox, triage, email, messages, digest]
related_skills: [telegram-triage, himalaya, daily-inbox-triage]
tier: 3
priority: 50
pinned: false---

# Daily Inbox Triage

Sweep all message channels and produce a prioritized daily summary.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: daily inbox triage


## Channels

| Channel | Tool | Priority |
|---------|------|----------|
| Email | himalaya | Medium |
| Telegram | Telegram API | High |
| Slack | Slack API | Medium |
| GitHub | gh CLI | Low |

## Triage Categories

| Category | Action | SLA |
|----------|--------|-----|
| 🔴 Urgent | Respond immediately | < 1 hour |
| 🟡 Important | Respond today | < 24 hours |
| 🟢 Normal | Respond when convenient | < 3 days |
| ⚪ Low | Read, maybe respond | No SLA |
| 🗑️ Spam/Noise | Delete/archive | Immediate |

## Workflow

```
1. Fetch unread messages from all channels
2. Classify each message:
   - Sender importance
   - Content urgency
   - Action required?
3. Sort by priority
4. Generate summary:
   - 🔴 N urgent items
   - 🟡 N important items
   - 🟢 N normal items
5. Suggest actions for urgent/important
```

## Implementation

```bash
# Email (himalaya)
himalaya envelope list --page-size 20 2>/dev/null

# Telegram (already integrated)
# Check Telegram messages via bot API

# GitHub notifications
gh api notifications --jq '.[].subject.title' 2>/dev/null | head -20
```

## Output Format

```
DAILY INBOX TRIAGE — 2026-06-16
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🔴 URGENT (2)
  • [Email] Boss: "Q3 report needed ASAP"
  • [Telegram] Client: "Production issue"

🟡 IMPORTANT (5)
  • [GitHub] PR #123 review requested
  • [Email] HR: "Policy update"
  • [Slack] Team: "Sprint planning 2pm"
  ...

🟢 NORMAL (12)
  • [Email] Newsletter: 8
  • [GitHub] Issues: 4
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Total: 19 unread | 2 need immediate action
```

## Triage Script

```bash
#!/bin/bash
# inbox-triage — sweep all channels
echo "DAILY INBOX TRIAGE — $(date)"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

# Email (himalaya)
echo ""
echo "📧 EMAIL (unread):"
himalaya envelope list --page-size 10 2>/dev/null | head -10 || echo "  himalaya not configured"

# GitHub notifications
echo ""
echo "🔔 GITHUB:"
gh api notifications --jq '.[] | "  \(.subject.title) — \(.repository.full_name)"' 2>/dev/null | head -10 || echo "  gh not configured"

# Telegram (if bot configured)
echo ""
echo "💬 TELEGRAM:"
echo "  Check Telegram bot for unread messages"

echo ""
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
```

## Triage Categories

| Category | Action | SLA |
|----------|--------|-----|
| 🔴 Urgent | Respond immediately | < 1 hour |
| 🟡 Important | Respond today | < 24 hours |
| 🟢 Normal | Respond when convenient | < 3 days |
| ⚪ Low | Read, maybe respond | No SLA |
| 🗑️ Spam | Delete/archive | Immediate |

## Auto-Reply Templates

```python
AUTO_REPLIES = {
    "thanks": "Để em biết nếu cần gì thêm! 🌙",
    "ok": "✅",
    "got it": "👍",
}
```

## Pitfalls

1. **Notification fatigue** — don't triage every 5 minutes. Once in morning, once in afternoon.
2. **False urgency** — "urgent" in subject line doesn't mean urgent. Classify by sender + content.
3. **Channel priority** — email is async, Telegram is sync. Don't treat them equally.
4. **Spam filtering** — some "urgent" emails are phishing. Verify sender before acting.
- **Service restart race condition** — wait for port binding before health check. Use exponential backoff.
- **Disk space exhaustion** — check df -h before large operations. Clean up temp files after.

## Verification

```bash
# Check himalaya (email)
himalaya --version 2>/dev/null && echo "✅ himalaya: OK" || echo "⚠️ himalaya: not installed"

# Check gh (GitHub)
gh --version 2>/dev/null && echo "✅ gh: OK" || echo "⚠️ gh: not installed"
```


## Examples

```bash
# Trigger: skill_view(name='daily-inbox-triage')
# Category: devops
# Follow numbered steps, verify after each major step
```

## Cross-References

- telegram-triage — Telegram-specific classification
- himalaya — email CLI tool

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

