---
name: hermes-profile-architecture
description: >
  Design, create, and manage Hermes Agent profiles — multi-profile architecture,
  skills optimization, fallback chains, role design. Use when setting up new profiles,
  optimizing existing ones, or designing profile-based workflows.
  Triggers: 'profile setup', 'tạo profile', 'profile architecture', 'multi-profile',
  'skills optimization', 'profile roles', 'profile fallback'.
version: 1.0.0
tier: 3
priority: 50
pinned: false
lifecycle: active
triggers:
  - "profile setup"
  - "tạo profile"
  - "profile architecture"
  - "multi-profile"
  - "skills optimization"
  - "profile roles"
  - "profile fallback"
  - "hermes profile"
tags: [hermes, profiles, architecture, multi-agent, skills, optimization]
related_skills: [hermes-agent, luna-cosmic, quoc-gia-luna, simulate, orchestration]---

# Hermes Profile Architecture

## When to Use

- Setting up new Hermes profiles
- Optimizing skills per profile
- Designing role-based profile architecture
- Configuring fallback chains
- Troubleshooting profile issues

## Core Concepts

### Profile = Isolated Agent

Each profile = complete HERMES_HOME directory with own:
- config.yaml, .env, SOUL.md
- memories/, sessions/, state.db
- skills/, cron/, hooks/, logs/
- Gateway (optional)

Path: `~/.hermes/profiles/<name>/`
Default profile: `~/.hermes/` (backward compatible)

### Flat Structure (Required)

Hermes KHÔNG hỗ trợ nested profiles. All profiles must be flat:
```
~/.hermes/profiles/coder/       ✅
~/.hermes/profiles/team/coder/  ❌ Không hỗ trợ
```

### HERMES_HOME Isolation

Profile boundary = HERMES_HOME env var. Each profile resolves paths via `get_hermes_home()`.

**Important:** Profiles KHÔNG sandbox filesystem. All profiles share OS user.

## Creation Workflow

### Step 1: Create Profile

```bash
# Clone config + skills from default
hermes profile create <name> --clone --no-alias --description "<role>"

# Clone everything (state, memory, cron)
hermes profile create <name> --clone-all

# Empty profile (no skills)
hermes profile create <name> --no-skills
```

### Step 2: Write SOUL.md

Per-profile personality. Identity + Mission + NEVER rules + ALWAYS rules.

### Step 3: Configure Model

```bash
hermes -p <name> config set model.default mimo-v2.5-pro
hermes -p <name> config set model.provider xiaomi
hermes -p <name> config set terminal.cwd /path/to/project
```

### Step 4: Setup Fallback Chain

```bash
hermes -p <name> config set fallback_providers '["openai", "zai"]'
```

Flow: primary → fallback1 → fallback2

### Step 5: Optimize Skills

**Critical:** `--clone` copies ALL skills (317+). Must manually remove excess.

```bash
# 1. Delete non-relevant skill directories
rm -rf ~/.hermes/profiles/<name>/skills/<category>/

# 2. Create .no-bundled-skills marker
echo "Optimized skills. hermes update will NOT re-seed." > ~/.hermes/profiles/<name>/.no-bundled-skills
```

Without marker: `hermes update` re-seeds ALL bundled skills back.

### Step 6: Create Alias

```bash
hermes profile alias <name>
# Creates ~/.local/bin/<name> → hermes -p <name> "$@"
```

### Step 7: Test

```bash
hermes -p <name> chat -q "Em là ai?" --quiet
hermes profile show <name>
hermes -p <name> doctor
```

## Role Design Pattern: Master + Related

**Principle:** 1 profile = 1 PRIMARY domain (bậc thầy) + N RELATED domains (mạnh, hỗ trợ PRIMARY)

```
Coder:
  PRIMARY: Code (write, debug, review, refactor)
  RELATED: DevOps, Debug, Security, Testing, Git

Researcher:
  PRIMARY: Research (web, arXiv, deep research)
  RELATED: Analysis, Market, Data, Simulation, Monitoring

Writer:
  PRIMARY: Writing (books, docs, content)
  RELATED: Design, Presentation, Translation, OCR

Designer:
  PRIMARY: UI/UX Design (mockups, wireframes, visual)
  RELATED: Diagrams, AI Image, Presentation, Generative Art
```

**KHÔNG:** 1 profile = many unrelated roles (= Luna tổng quát)
**KHÔNG:** 1 profile = 1 narrow skill (= quá hẹp, không practical)

## Skills Optimization

### Impact

Skills list loaded into system prompt: ~40 tokens/skill entry.
317 skills = ~12K tokens/request → waste if profile only needs 50.

### Optimization Results (verified 2026-06-24)

| Profile | Before | After | Saved |
|---------|--------|-------|-------|
| coder | 317 | 137 | -180, -64MB |
| researcher | 317 | 89 | -228, -55MB |
| writer | 317 | 58 | -259, -62MB |
| designer | 320 | 39 | -281, -62MB |

### .no-bundled-skills Marker

File: `~/.hermes/profiles/<name>/.no-bundled-skills`

Prevents `hermes update` from re-seeding bundled skills into this profile. CRITICAL for maintaining optimized skill sets.

## Gateway Modes

### One-per-profile (default)
Each profile = separate systemd service. Process isolation. RAM: N × 300MB.

```bash
hermes -p <name> gateway install
hermes -p <name> gateway start
```

### Multiplex (opt-in)
One gateway serves ALL profiles. Single process. RAM: ~300MB total.

```bash
hermes config set gateway.multiplex_profiles true
hermes gateway restart
```

HTTP routing: `/p/<profile>/webhooks/<route>`

## Scaling Guide

| Profiles | Complexity | Infrastructure Needed |
|----------|-----------|----------------------|
| 3-5 | Easy | None |
| 10 | Medium | Registry + automation scripts |
| 20+ | Hard | Multiplex mode + containers |
| 100+ | Very Hard | K8s orchestration |

## Command Reference

```bash
hermes profile list                    # List all profiles
hermes profile show <name>             # Show profile details
hermes profile create <name> --clone   # Create with clone
hermes profile delete <name> --yes     # Delete profile
hermes profile rename <old> <new>      # Rename
hermes profile export <name>           # Export to tar.gz
hermes profile import <file>           # Import from archive
hermes profile describe <name> --text  # Set description
hermes profile describe <name> --auto  # Auto-generate description
hermes profile install <git-url>       # Install distribution
hermes profile update <name>           # Update distribution
hermes profile info <name>             # Show distribution info
hermes profile alias <name>            # Create/update alias
hermes -p <name> chat                  # Chat with profile
hermes -p <name> config set <key> <val># Set config
hermes -p <name> skills list           # List skills
hermes -p <name> doctor                # Health check
```

## Pitfalls (from GitHub Issues + Source Code)

See `references/pitfalls.md` for detailed pitfall list.

Key pitfalls:
1. `--clone` copies ALL skills → need manual cleanup + .no-bundled-skills marker
2. Desktop profile switcher ≠ session switch → use CLI
3. Delete profile may fail silently → verify with `hermes profile list`
4. TUI writes session to wrong profile → use CLI for named profiles
5. Rename leaves stale directory → verify old dir removed
6. SOUL.md changes = new session → /reset to apply
7. Profiles KHÔNG sandbox filesystem → shared OS user
8. Token conflict → 2 profiles same bot token = crash
9. hermes update re-seeds skills → .no-bundled-skills prevents
10. Fallback chain: fallback_providers config, not model.fallbacks

## References

- `references/pitfalls.md` — Detailed pitfall list with GitHub issue numbers
- `references/simulation-results.md` — 677+ scenarios across 5 profiles
- `references/skills-allocation.md` — Skills breakdown per profile role
# Verify: skill loaded successfully if this section appears.

## Example

```bash
skill_view(name='hermes-profile-architecture')
```
