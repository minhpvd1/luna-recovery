---
name: meeting-prep
description: >
  Prepare a 1-page meeting brief by combining calendar context, attendee
  info, and agenda. Triggers on 'meeting prep', 'meeting brief', 'prepare meeting'.
version: 1.2.0
lifecycle: active
tags: [meeting, preparation, brief, calendar, agenda]
related_skills: [google-workspace, handoff]
tier: 3
priority: 50
pinned: false---

# Meeting Prep — 1-Page Brief

Prepare meeting briefs from calendar context and attendee information.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: meeting prep


## Brief Structure

The brief has 7 sections: Header (date, duration, attendees), Purpose (one sentence), Agenda (topics with owners), Background (context needed), Key Questions, Preparation Checklist, Expected Outcomes.

## Data Sources

Calendar provides meeting details and attendees. Previous meetings provide context and follow-ups. Email threads provide related discussions. Documents provide agenda and materials.

## Workflow

Step 1: Fetch calendar event details (title, time, attendees, description). Step 2: Research attendees (roles, recent activity). Step 3: Find related context (previous meetings, email threads). Step 4: Generate brief using template. Step 5: Save brief to file for reference during meeting.

## Brief Template

Title section with meeting name, date, duration, and attendee list. Purpose section with one-sentence description of why the meeting exists. Agenda section with numbered topics and their owners. Background section with relevant context. Questions section with key items to address. Preparation section with checklist of pre-meeting tasks. Outcomes section with expected decisions or actions.

## Time Zone Handling

When attendees are in different time zones, show the meeting time in all relevant zones. Use UTC as reference, then convert to each attendee's local time.

## Quick Brief Template

```markdown
# Meeting Brief: [Title]

**Date:** YYYY-MM-DD HH:MM (UTC+7)
**Duration:** 30min / 1h / 2h
**Location:** [Room / Zoom link / Google Meet]
**Attendees:**
  - [Name 1] — [Role] — [What they bring]
  - [Name 2] — [Role] — [What they bring]

## Purpose
[One sentence: why this meeting exists. What decision needs to be made.]

## Agenda
1. [Topic 1] — [Owner] — [Time: 10min]
2. [Topic 2] — [Owner] — [Time: 15min]
3. [Topic 3] — [Owner] — [Time: 10min]
4. Q&A / Open discussion — [Time: 15min]

## Background
[Context needed for the meeting. Link to relevant docs, previous decisions, data.]

## Key Questions to Address
- [Question 1 that needs an answer]
- [Question 2 that needs an answer]

## Preparation Needed
- [ ] [Prep item 1 — who needs to do it]
- [ ] [Prep item 2 — who needs to do it]

## Expected Outcomes
- [ ] [Decision expected]
- [ ] [Action item expected]
- [ ] [Next steps expected]
```

## Data Collection Script

```python
def collect_meeting_data(event_id: str) -> dict:
    """Collect all data needed for meeting brief."""
    data = {}
    
    # 1. Calendar event
    event = get_calendar_event(event_id)
    data["title"] = event["summary"]
    data["start"] = event["start"]["dateTime"]
    data["duration"] = calculate_duration(event)
    data["attendees"] = [a["email"] for a in event.get("attendees", [])]
    data["description"] = event.get("description", "")
    data["location"] = event.get("location", "")
    
    # 2. Related emails (last 7 days)
    for attendee in data["attendees"]:
        emails = search_emails(from_=attendee, days=7)
        if emails:
            data.setdefault("recent_emails", []).extend(emails[:3])
    
    # 3. Related documents
    if event.get("attachments"):
        data["attachments"] = event["attachments"]
    
    # 4. Previous meeting notes
    prev_meetings = search_previous_meetings(data["title"])
    if prev_meetings:
        data["previous_notes"] = prev_meetings[0]
    
    return data
```

## Attendee Research

Before the meeting, research each attendee:

```python
def research_attendee(name: str, email: str) -> dict:
    """Quick attendee research."""
    info = {"name": name, "email": email}
    
    # LinkedIn (if available)
    # info["linkedin"] = search_linkedin(name)
    
    # Recent email activity
    recent = search_emails(from_=email, days=14)
    if recent:
        info["recent_topics"] = [e["subject"] for e in recent[:5]]
    
    # GitHub activity (if developer)
    # info["recent_prs"] = search_github_prs(email)
    
    return info
```

## Time Zone Handling

```
Meeting: 2:00 PM UTC+7 (Ho Chi Minh)
  → 10:00 AM UTC+3 (Moscow)
  → 9:00 AM UTC+2 (Berlin)
  → 3:00 AM UTC-4 (New York) — consider rescheduling
  → 12:00 AM UTC-7 (San Francisco) — definitely reschedule
```

Always check attendee time zones before scheduling. Use UTC as reference.

## Post-Meeting Follow-Up

After the meeting, generate a follow-up brief:

```markdown
# Meeting Notes: [Title] — [Date]

## Decisions Made
1. [Decision 1]
2. [Decision 2]

## Action Items
- [ ] [Action 1] — Owner: [Name] — Due: [Date]
- [ ] [Action 2] — Owner: [Name] — Due: [Date]

## Key Takeaways
- [Takeaway 1]
- [Takeaway 2]

## Next Meeting
- Date: [TBD]
- Topics to cover: [follow-up items]
```

## Integration with Google Calendar

```python
# Using Google Workspace skill
from google_workspace import calendar

def get_upcoming_meetings(days: int = 7) -> list:
    """Get upcoming meetings for brief preparation."""
    events = calendar.list_events(
        time_min=datetime.now(),
        time_max=datetime.now() + timedelta(days=days),
        single_events=True,
        order_by="startTime"
    )
    return [e for e in events if e.get("attendees")]
```

## Pitfalls

1. Calendar API access required — needs Google Calendar API configured via google-workspace skill.
2. Time zones — attendees in different time zones cause confusion. Always show multiple zones.
3. Prep timing — do not prepare briefs 5 minutes before meeting. Do it at least 1 hour ahead.
4. Attendee research — look up attendees on LinkedIn or GitHub before meeting. Context helps.
5. Stale briefs — if meeting is rescheduled, regenerate the brief. Old briefs are misleading.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

Verify Google Calendar API is accessible. Test by fetching next calendar event. If API not configured, fall back to manual brief preparation.


## Examples

```bash
# Trigger: skill_view(name='meeting-prep')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- google-workspace — Google Calendar API access
- handoff — session compression for meeting follow-up
