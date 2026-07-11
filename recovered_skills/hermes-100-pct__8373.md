---
name: hermes-100-pct
description: >
  Hermes 100% upgrade pipeline — 10 loops to bring Hermes from any state to
  fully healthy. Covers: memory, skills, config, MCP, cron, disk, power,
  self-heal, doctor, SQLite optimization. Triggers on 'upgrade hermes', 
  'hermes 100', 'fix hermes', 'hermes health check', 'full audit'.
version: 1.0.0
lifecycle: active
tags: [hermes, upgrade, health, audit, self-healing, optimization]
related_skills: [hermes-self-healing, hermes-evolve, hermes-setup-patterns, luna-upgrade]
tier: 2
priority: 80
pinned: false
---

# Hermes 100% Upgrade Pipeline

10-loop goal-driven pipeline to bring Hermes to full health.

## When to Use

- HM says "upgrade hermes", "hermes 100%", "fix hermes", "full audit"
- After major changes (new skills, config changes, version updates)
- Monthly maintenance
- When Hermes feels slow or broken

## Prerequisites

- Access to `~/.hermes/` directory
- `hermes` CLI available
- `docker` running (for MCP)
- sudo access (for system cleanup)

## The 10 Loops

### Loop 1: Baseline Scan

```bash
echo "Memory: $(wc -c < ~/.hermes/memories/MEMORY.md) chars"
echo "Skills: $(find ~/.hermes/skills -name 'SKILL.md' | wc -l)"
echo "Config: $(wc -l < ~/.hermes/config.yaml) lines"
echo "Version: $(cd ~/.hermes/hermes-agent && git describe --tags --abbrev=0)"
echo "MCP: $(hermes mcp list 2>/dev/null | grep -c '✓ enabled') enabled"
echo "Cron: $(hermes cron list 2>/dev/null | grep -c '\[active\]') active"
echo "Failed: $(systemctl --failed --no-pager 2>/dev/null | grep -c 'failed')"
echo "Load: $(cat /proc/loadavg | cut -d' ' -f1-3)"
echo "RAM: $(free -h | grep B | awk '{print $7}') free"
echo "Disk: $(df -h / | tail -1 | awk '{print $4}') free"
```

### Loop 2: Memory Overflow Fix

MEMORY.md limit = 200K chars. If over, trim stale sections.

```bash
# Check size
wc -c ~/.hermes/memories/MEMORY.md

# If > 180K, trim session artifacts:
# Remove: project status updates, game setup details, session handoffs,
# detailed workflow descriptions (should be in skills), dated entries > 30 days
# Keep: HM preferences, system specs, active projects, key patterns
```

**Pattern:** Split by `§`, filter by keywords, keep only essential facts.

### Loop 3: CRLF Fix

Windows line endings break YAML parsing.

```bash
# Find CRLF files
find ~/.hermes/skills -name 'SKILL.md' -exec file {} \; | grep "CRLF"

# Fix all
find ~/.hermes/skills -name 'SKILL.md' -exec file {} \; | grep "CRLF" | cut -d: -f1 | while read f; do
    sed -i 's/\r//' "$f"
done

# Verify
find ~/.hermes/skills -name 'SKILL.md' -exec file {} \; | grep -c "CRLF"
# Should be 0
```

### Loop 4: Frontmatter Fix

Skills without valid YAML frontmatter won't load.

```bash
# Find missing frontmatter
find ~/.hermes/skills -name 'SKILL.md' | while read f; do
    first=$(head -1 "$f")
    if [ "$first" != "---" ]; then echo "$f"; fi
done

# Common issue: "---name:" instead of "---\nname:"
# Fix:
find ~/.hermes/skills -name 'SKILL.md' | while read f; do
    first=$(head -1 "$f")
    if echo "$first" | grep -q '^---[^-]'; then
        sed -i '1s/^---name:/---\nname:/' "$f"
        sed -i '1s/^---description:/---\ndescription:/' "$f"
    fi
done
```

### Loop 5: Version Addition

Skills without version field.

```bash
find ~/.hermes/skills -name 'SKILL.md' | while read f; do
    if ! grep -q "^version:" "$f" 2>/dev/null; then
        sed -i '/^description:/a version: 1.0.0' "$f"
    fi
done
```

### Loop 6: Config Optimization

```bash
hermes config set agent.max_turns 200
hermes config set delegation.timeout 180
```

**Recommended values:**
- `agent.max_turns`: 200 (complex tasks need more turns)
- `delegation.timeout`: 180 (research tasks need more time)
- `context.compression_ratio`: 0.5 (keep)
- `checkpoints.enabled`: true, max_snapshots: 30

### Loop 7: Cron Cleanup

Remove stale cron jobs (deleted projects, removed tools).

```bash
hermes cron list
# Remove stale:
hermes cron remove <job-name>
```

### Loop 8: Doctor Fix

```bash
hermes doctor
hermes doctor --fix
```

### Loop 9: Disk Cleanup

```bash
sudo apt clean
pip cache purge
npm cache clean --force
docker system prune -f
sudo journalctl --vacuum-time=7d
sudo rm -rf /var/lib/snapd/cache/*
```

### Loop 10: SQLite + Memory Optimization

```bash
bash ~/.hermes/scripts/memory-optimize.sh
```

**What it does:**
- Vacuum state.db (often 900MB+)
- Clean old session snapshots
- Clean old backups
- Clean temp files
- Clean audio cache

## Verification

```bash
echo "╔══════════════════════════════════════════╗"
echo "║         HERMES 100% CHECK                ║"
echo "╠══════════════════════════════════════════╣"
printf "║ Skills:    %d/391 frontmatter OK    ║\n" \
  $(find ~/.hermes/skills -name 'SKILL.md' | while read f; do
    [ "$(head -1 "$f")" = "---" ] && echo ok
  done | wc -l)
printf "║ Memory:    %dK / 200K              ║\n" \
  $(( $(wc -c < ~/.hermes/memories/MEMORY.md) / 1000 ))
printf "║ CRLF:      %d                       ║\n" \
  $(find ~/.hermes/skills -name 'SKILL.md' -exec file {} \; | grep -c CRLF)
printf "║ Failed:    %d                       ║\n" \
  $(systemctl --failed --no-pager | grep -c failed)
printf "║ Power:     %-20s       ║\n" $(powerprofilesctl get)
printf "║ Version:   %-20s       ║\n" \
  $(cd ~/.hermes/hermes-agent && git describe --tags --abbrev=0)
echo "╚══════════════════════════════════════════╝"
```

## Pitfalls

1. **Memory trim too aggressive** — don't delete HM preferences or active project status. Only remove session artifacts.
2. **Frontmatter `---name:` vs `---\nname:`** — the first line MUST be exactly `---`. No space, no extra chars.
3. **Config changes need `hermes config set`** — direct YAML edit may be overwritten.
4. **MCP orphans accumulate** — GitHub MCP Docker containers spawn on each session. Stop extras.
5. **state.db can be 900MB+** — vacuum regularly (weekly via memory-optimize.sh).
6. **CRLF invisible** — `file` command detects, `sed -i 's/\r//'` fixes.
7. **Cron jobs for deleted projects** — check and remove stale jobs.
8. **Power settings revert** — TLP overrides power-profiles-daemon. Multiple TLP configs in `/etc/tlp.d/` can conflict (e.g. `01-luna-247.conf` forced powersave on AC). Fix: disable TLP (`sudo systemctl disable tlp`), use power-profiles-daemon. Also: intel_pstate governor shows "powersave" even when EPP=performance — this is NORMAL, EPP is the real control.
9. **Frontmatter `---name:` no newline** — 310 skills had `---name:` (no space after `---`). The first line MUST be exactly `---`. Fix: `sed -i '1s/^---name:/---\nname:/'`. Detection: `head -1 file | grep -q '^---[^-]'`.
10. **YAML batch corruption** — Adding sections (e.g. "## When to Use") via `sed -i '/^description:/a ...'` can inject content INSIDE frontmatter if the insertion point is wrong. Result: YAML parse errors on74+ skills. Fix: use Python with explicit frontmatter boundary detection (`c.find('---', 3)`), not sed line insertion. Always verify with `yaml.safe_load()` after batch edits.
10. **Memory overflow** — MEMORY.md limit 200K. When over, trim session artifacts (project status, game setup, session handoffs). Keep: preferences, system specs, active projects. Pattern: split by `§`, filter by keyword, keep essential facts.
11. **HM "upgrade 100%" pattern** — HM says "upgrade hermes 100%" = run ALL 10 loops, don't stop early. "goal + loop 10+" = minimum 10 iterations. "dò kỹ, nghiên cứu" = scan thoroughly before fixing. Don't ask "should I continue?" — just keep going.

## Self-Heal Script

Located at `~/.hermes/scripts/self-heal.sh`. Run via cron every 30 min.

Checks: stale locks, broken symlinks, MCP orphans, memory, disk, failed services.

## Cross-References

- `hermes-self-healing` — auto-recovery patterns
- `hermes-evolve` — skill evolution pipeline
- `luna-upgrade` — Luna upgrade patterns
- `memory-factory` — memory architecture
- `hermes-setup-patterns` — setup best practices

## Example

```bash
# Load this skill
skill_view(name='hermes-100-pct')
# Run the verification commands listed in the skill
```
