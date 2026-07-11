---

## When to Use

- version: 2.0.0
name: luna-custom-tools
description: >
  5 custom Luna tools: Dashboard (system health), Auto-Evolver (skill improvement),
  Income Tracker (freelance earnings), Browser Hub (browser automation),
  Prompt Hub (prompt engineering). All accessible via scripts.
version: 2.0.0
tier: 2
priority: 70
pinned: false
lifecycle: active
triggers:
  - "dashboard"
  - "health check"
  - "income"
  - "earnings"
  - "evolve skills"
  - "auto-evolve"
  - "browser hub"
  - "prompt hub"
  - "luna tools"
tags: [devops, tools, dashboard, income, evolution]
related_skills: [luna-upgrade, hermes-workspace, agent-earning-platforms]
---

## When to Use

- version: 2.0.0
## File Locations
- Scripts: `~/.hermes/scripts/luna-{dashboard,evolve,income}.sh`
- Aliases: `~/.local/bin/luna-{dash,evolve,income}`
- Data: `~/.hermes/data/income/transactions.jsonl`
- Browser Hub: `~/.hermes/browser-hub/` (config, scripts, profiles)
- Prompt Hub: `~/.hermes/prompt-hub/` (DSPy, testing, templates)

## Tools

### 1. luna-dash (System Dashboard)
```bash
luna-dash          # Full health check
luna-dash --json   # JSON output (future)
```
Checks: Hermes version, gateway, MCP (5), cron, timers, Docker, resources, skills, databases, security, profiles.
Output: Color-coded ✅/❌/⚠️ with letter grade (A+/A/B/C/D).

### 2. luna-evolve (Skill Auto-Evolver)
```bash
luna-evolve              # Scan + fix
luna-evolve --dry-run    # Preview only
luna-evolve --limit 50   # Scan more files
```
Scans: session logs for error patterns, skill scripts for error handling, missing versions, TODO/STUB markers, missing pitfalls.

### 3. luna-income (Income Tracker)
```bash
luna-income add <platform> <amount> [currency] [status] [desc]
luna-income list         # Recent transactions
luna-income stats        # Statistics by platform
luna-income export       # Export to CSV
```
Platforms: upwork, fiverr, direct, github, other
Status: pending, completed, cancelled

### 4. Browser Hub (Browser Automation)
```bash
# Web research
python3 ~/.hermes/browser-hub/scripts/tools/web_research.py URL

# Screenshot
python3 ~/.hermes/browser-hub/scripts/tools/take_screenshot.py URL

# Performance audit
python3 ~/.hermes/browser-hub/scripts/tools/performance_audit.py URL

# Security check
python3 ~/.hermes/browser-hub/scripts/tools/security_checker.py URL
```
Chrome (Playwright headless) + Firefox (standalone, 41 extensions).
Fallback chain: curl/Python → Chrome PW → Firefox manual → error.

### 5. Prompt Hub (Prompt Engineering)
```bash
# DSPy auto-optimize
python3 ~/.hermes/prompt-hub/scripts/dspy_optimizer.py

# Prompt testing
python3 ~/.hermes/prompt-hub/scripts/prompt_tester.py
```
DSPy 3.2.1 + prompt-master skill (12 templates, 37 anti-patterns).

## File Locations
- Scripts: `~/.hermes/scripts/luna-{dashboard,evolve,income}.sh`
- Aliases: `~/.local/bin/luna-{dash,evolve,income}`
- Data: `~/.hermes/data/income/transactions.jsonl`

## Pitfalls
- **Arithmetic in bash**: `(( var++ ))` returns 0 when var was 0, triggers `set -e`. Always use `(( var++ )) || true`.
- **JSON parsing**: Use python3 -c for JSON, not jq (jq may not be installed).
- **Symlinks**: Must use absolute paths in symlinks, not relative.

## Verification
```bash
luna-dash 2>&1 | tail -3    # Expect: Score: 18/18 (A+)
luna-evolve --dry-run 2>&1 | head -5  # Expect: Phase 1 output
luna-income list 2>&1       # Expect: transaction list
```

## Cross-References
- luna-upgrade — deep skill upgrade pipeline
- hermes-workspace — workspace management
- agent-earning-platforms — earning platform research
- browser-hub — Browser Hub architecture + Playwright patterns
- prompt-master — Prompt engineering templates + anti-patterns

## Example

```bash
# Load this skill
skill_view(name='luna-custom-tools')
# Run the verification commands listed in the skill
```
