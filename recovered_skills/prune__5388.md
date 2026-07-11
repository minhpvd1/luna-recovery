---
name: prune
description: >
  Delete pending instincts older than N days that were never promoted —
  clean up stale learning candidates. Triggers on 'prune', 'clean up
  instincts', 'delete old', 'stale data'.
version: 1.1.0
command: true
lifecycle: active
tags: [cleanup, instincts, maintenance, learning]
related_skills: [continuous-learning-v2, luna-upgrade, maintenance]
tier: 3
priority: 50
pinned: false---

# Prune Pending Instincts

Remove expired pending instincts that were auto-generated but never reviewed or promoted.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: ecc cmd prune


## What Are Instincts?

Instincts are auto-learned patterns from the continuous-learning-v2 system:
- **Pending** — newly generated, awaiting review
- **Promoted** — reviewed and accepted as valid patterns
- **Expired** — older than threshold, never promoted

Prune cleans up the `pending` → `expired` transition.

## Usage

```bash
# Default: delete instincts older than 30 days
/prune

# Custom age threshold
/prune --max-age 60

# Preview without deleting
/prune --dry-run

# Verbose output
/prune --verbose
```

## Implementation

```bash
# Direct path (Hermes — no CLAUDE_PLUGIN_ROOT)
python3 ~/.hermes/skills/software-development/continuous-learning-v2/scripts/instinct-cli.py prune

# With options
python3 ~/.hermes/skills/software-development/continuous-learning-v2/scripts/instinct-cli.py prune --max-age 30 --dry-run
```

## What Gets Pruned

| Status | Action |
|--------|--------|
| pending + age > threshold | DELETE |
| pending + age ≤ threshold | KEEP |
| promoted (any age) | NEVER delete |
| expired | DELETE if age > 2× threshold |

## Safety Rules

1. **ALWAYS `--dry-run` first** — preview what will be deleted before committing
2. **Promoted instincts are sacred** — prune NEVER touches promoted instincts
3. **Backup before prune** — `cp -r ~/.hermes/instincts/ ~/.hermes/instincts_backup_$(date +%Y%m%d)/`
4. **Log deletions** — prune writes to `~/.hermes/logs/prune.log` for audit

## Prune Script

```bash
#!/bin/bash
# prune-instincts — remove old pending instincts
MAX_AGE="${1:-30}"
DRY_RUN="${2:-false}"

echo "Prune instincts older than $MAX_AGE days"

SCRIPT=~/.hermes/skills/software-development/continuous-learning-v2/scripts/instinct-cli.py

if [ ! -f "$SCRIPT" ]; then
    echo "❌ instinct-cli not found at $SCRIPT"
    exit 1
fi

if [ "$DRY_RUN" = "true" ]; then
    echo "DRY RUN — no changes"
    python3 "$SCRIPT" prune --max-age "$MAX_AGE" --dry-run
else
    python3 "$SCRIPT" prune --max-age "$MAX_AGE"
fi

echo "Done."
```

## Prune Schedule

| Data Type | Max Age | Rationale |
|-----------|---------|-----------|
| Pending instincts | 30 days | If not reviewed in 30 days, not useful |
| Expired instincts | 60 days | Keep for audit, then delete |
| Session logs | 90 days | Compress after 30, delete after 90 |
| Cache files | 7 days | Re-fetch for freshness |
| Temp files | 1 day | Clean aggressively |

## Prune Schedule

| Data Type | Max Age | Action |
|-----------|---------|--------|
| Pending instincts | 30 days | Delete |
| Expired instincts | 60 days | Delete |
| Session logs | 90 days | Compress then delete |
| Cache files | 7 days | Delete |
| Temp files | 1 day | Delete aggressively |

## Safety Rules

1. ALWAYS dry-run first
2. NEVER delete promoted instincts
3. Backup before prune
4. Log all deletions

## Pitfalls

1. **No CLAUDE_PLUGIN_ROOT on Hermes** — use absolute path: `~/.hermes/skills/software-development/continuous-learning-v2/scripts/instinct-cli.py`
2. **30 days = default, not hardcoded** — customize with `--max-age`. Shorter for fast-evolving skills, longer for stable ones.
3. **dry-run before EVERY prune** — even if you "know" what will be deleted. Habit prevents accidents.
4. **Prune ≠ delete skill** — prune xóa instincts (learning data), KHÔNG xóa skills. Skills are managed by `skill_manage`.
5. **instinct-cli may not exist** — if continuous-learning-v2 skill is missing, the script won't be there. Check first.
6. **Concurrent access** — don't prune while evolution loop is running. Could corrupt instinct database.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Check instinct-cli exists
SCRIPT=~/.hermes/skills/software-development/continuous-learning-v2/scripts/instinct-cli.py
test -f "$SCRIPT" && echo "✅ instinct-cli: found" || echo "❌ instinct-cli: not found"

# Check instinct database
ls ~/.hermes/instincts/ 2>/dev/null && echo "✅ instincts dir: found" || echo "⚠️ instincts dir: missing"

# Dry run test
python3 "$SCRIPT" prune --dry-run 2>&1 | head -10 || echo "⚠️ instinct-cli error"
```

## Cross-References

- continuous-learning-v2 — the system that generates instincts
- luna-upgrade — upgrade pipeline (prune before upgrade = clean slate)
- maintenance — broader system cleanup

## Integration

- Works with other skills in the same category
- Can be chained with related workflows



## Examples

```bash
# Trigger: skill_view(name='ecc-cmd-prune')
# Category: software-development
# Follow numbered steps, verify after each major step

# Usage
skill_view ecc-cmd-prune
# Apply pattern
# Verify result
```
