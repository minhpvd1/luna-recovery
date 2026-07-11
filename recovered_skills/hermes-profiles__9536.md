---
name: hermes-profiles
description: >
  Design, create, and manage Hermes Agent profiles — tier systems, skill bundles,
  tool bundles, registries, and setup knowledge bases. Use when setting up new profiles,
  optimizing skills/tools, or building organizational infrastructure for multi-profile
  Hermes setups. Triggers on 'profile setup', 'profile architecture', 'skill tiers',
  'tool bundles', 'setup registry', 'profile optimization'.
version: 1.1.0
tier: 2
priority: 80
pinned: false
lifecycle: active
author: Luna
tags: [hermes, profiles, skills, tools, tiers, bundles, registries, setup]
---

# Hermes Profiles — Architecture & Management

Class-level patterns for designing, creating, and managing multi-profile Hermes setups.

## When to Use

- Creating new Hermes profiles
- Optimizing skills/tools with tier systems
- Building skill bundles or tool bundles
- Creating registries for skills, tools, or setups
- Designing setup knowledge bases
- Scaling from 1 profile to N profiles

## Core Principle

```
1 Profile = 1 Agent = 1 PRIMARY role + N RELATED skills
```

- Profile = WHO (agent with personality, memory, skills, config)
- NOT just a folder — it's a complete agent
- Each profile has: SOUL.md, skills/, memories/, sessions/, state.db, config.yaml, .env

## Profile Architecture

### Creation Workflow

```bash
# 1. Create profile
hermes profile create <name> --clone --no-alias --description "<description>"

# 2. Configure
hermes -p <name> config set model.default mimo-v2.5-pro
hermes -p <name> config set terminal.cwd /path/to/project
hermes -p <name> config set fallback_providers '["openai", "zai"]'

# 3. Write SOUL.md
# 4. Optimize skills (remove unused)
# 5. Create .no-bundled-skills marker
# 6. Create command alias
hermes profile alias <name>

# 7. Test
hermes -p <name> chat -q "Em là ai?"
```

### Pitfall: --clone copies ALL skills

`hermes profile create --clone` copies ALL 317+ skills from source. Must optimize after:

```bash
# After clone, remove unused skills
# Then create marker to prevent re-seed
echo "Optimized skills. hermes update will NOT re-seed." > ~/.hermes/profiles/<name>/.no-bundled-skills
```

### Pitfall: SOUL.md override

Global SOUL.md (`~/.hermes/SOUL.md`) can influence profile if profile SOUL.md is not properly loaded. Always verify profile reads its own SOUL.md:

```bash
hermes -p <name> chat -q "Đọc SOUL.md của em và cho biết em tên gì?"
```

## Skill Tier System

### Frontmatter Fields

```yaml
---
name: skill-name
tier: 1          # 1=Core (pinned), 2=Important, 3=Support
priority: 95     # 0-100, higher = load first
pinned: true     # true = cannot delete
---
```

### Tier Definitions

| Tier | Priority | Pinned | Purpose |
|------|----------|--------|---------|
| 1 (Core) | 90-100 | ✅ | Essential skills, cannot delete |
| 2 (Important) | 70-89 | ❌ | Frequently used, should keep |
| 3 (Support) | 50-69 | ❌ | On-demand, specialized |

### Setting Tiers

Use `execute_code` to batch-update frontmatter across all skills in a profile:

```python
from pathlib import Path

skills_dir = Path.home() / ".hermes" / "profiles" / "<name>" / "skills"
for skill_md in skills_dir.rglob("SKILL.md"):
    content = skill_md.read_text()
    if not content.startswith("---"):
        continue
    # Parse frontmatter, add/update tier, priority, pinned fields
```

## Skill Bundles

### Format

```yaml
# ~/.hermes/skill-bundles/<name>.yaml
name: code
description: Code development — GitHub, debug, TDD, Docker.
skills:
  - github-pr-workflow
  - test-driven-development
  - systematic-debugging
instruction: |
  Load all code development skills.
```

### Usage

`/<bundle-name>` loads all skills in the bundle at once.

### Pitfall: Bundle vs Skill conflict

If bundle and skill share the same name, bundle wins. Name bundles distinctly.

## Tool Architecture (Unified: Toolsets + MCP)

### Tool Tiers

| Tier | Tools | Purpose |
|------|-------|---------|
| 1 (Core) | terminal, file, memory, todo, skills, delegation, cronjob, clarify, github_mcp | Essential for ALL tasks |
| 2 (Important) | web, browser, vision, code_execution, image_gen, tts, session_search, context_engine, computer_use, context7_mcp, n8n_mcp | Needed for most tasks |
| 3 (Optional) | video, video_gen, x_search, moa, yuanbao, homeassistant, spotify | Specialized tasks |

### Tool Bundles

```yaml
# ~/.hermes/tool-bundles/<name>.yaml
name: dev
description: Development — terminal, file, code execution, GitHub MCP.
tools:
  - terminal
  - file
  - code_execution
  - github_mcp
```

## Registry Pattern

### Per-Profile Skill Registry

```bash
# Generate SKILL-REGISTRY.md per profile
# Lists all skills with tier, priority, pinned
# Location: ~/.hermes/profiles/<name>/skills/SKILL-REGISTRY.md
```

### Unified Tool Registry

```bash
# TOOL-REGISTRY.md at ~/.hermes/
# Lists all toolsets + MCP servers with tier, priority
```

### Profiles Registry

```bash
# profiles-registry.md at ~/.hermes/profiles/
# Overview of all profiles: model, role, skills, gateway, status
```

## Setup Knowledge Base

### Folder Structure

```
~/.hermes/setup-registry/
├── README.md              ← Self-documented
├── registry.md            ← Overview ALL setups
├── history.md             ← What was done, when
├── status.md              ← What's working
├── improvements.md        ← What can be better
├── workflows.md           ← How to do things
├── scaling.md             ← How to scale
├── integration.md         ← How systems connect
└── future.md              ← What's coming
```

### When to Create

- After setting up 3+ profiles
- After major system changes
- When tracking improvements across sessions

## Simulation Pattern

Before implementing profile changes, simulate 100+ scenarios:

1. 8 categories: Economy, Security, Governance, UX, Technology, Disaster, External, Future
2. 13 scenarios per category = 104 total
3. 3+ loops: Loop 1 (scenarios), Loop 2 (adversarial review), Loop 3 (edge cases)
4. Classify: HIGH (1-5%), MED (5-10%), LOW (85-95%)
5. Mitigate all HIGH scenarios before implementing

## Automation Pattern

After setting up profiles, automate with scripts + cron:

```
~/.hermes/setup-registry/
├── generate-all.sh        # Master: runs all scripts
├── setup-registry.sh      # Scan profiles, skills, tools, MCP
├── skill-registry.sh      # Scan skills per profile → SKILL-REGISTRY.md
├── tool-registry.sh       # Scan tools → TOOL-REGISTRY.md
├── health-check.sh        # hermes doctor per profile, MCP, gateway
├── maintenance.sh         # Session cleanup, log rotation, disk cleanup
├── update.sh              # Skill updates, tier updates, registry updates
├── monitoring.sh          # Gateway, MCP, disk, memory, cron status
├── security-scan.sh       # Secret scan, permission check
└── analytics.sh           # Usage insights, profile stats
```

**Cron jobs** (no notifications, log only):
```
Daily 6AM:  health-check.sh
Daily 7AM:  monitoring.sh
Sun 3AM:    generate-all.sh (registries)
Sun 4AM:    maintenance.sh
Sun 5AM:    update.sh
Sun 6AM:    security-scan.sh
Sun 7AM:    analytics.sh
```

**Logs**: `~/.hermes/setup-registry/logs/<name>-YYYYMMDD.log`

## Pitfalls

1. **--clone copies ALL skills** — Must optimize after creation
2. **SOUL.md override** — Verify profile reads its own SOUL.md
3. **Shared API key** — Rate limit shared across profiles using same key
4. **No filesystem sandbox** — Profiles can access each other's files
5. **Gateway token conflict** — 2 profiles same bot token = crash
6. **.no-bundled-skills** — Set marker to prevent re-seed on hermes update
7. **Skills load into prompt** — ~40 tokens/skill, fewer skills = less noise
8. **Fallback chain** — Set per-profile: mimo→GPT-4o→GLM-4
9. **Profile SOUL.md must be written AFTER clone** — Clone copies source SOUL.md
10. **Designer profile benefits from ui-ux-pro-max skill** — Install from GitHub (96.1k stars)
11. **Cronjob script path MUST be relative to ~/.hermes/scripts/** — Absolute paths or symlinks cause "path escapes via traversal" error. Copy scripts directly into `~/.hermes/scripts/`, not symlink.
12. **Cronjob requires prompt OR script** — `hermes cron create` needs either `--prompt` or `--script`. Cannot create script-only jobs via CLI, use `cronjob` tool with `no_agent=true`.
13. **Profile count changes after clone** — marketing profile appeared after initial setup. Always re-verify with `hermes profile list`.

## Verification

```bash
hermes profile list                    # All profiles + status
hermes -p <name> chat -q "Em tên gì?" # Test profile identity
hermes -p <name> skills list           # Verify skills
hermes -p <name> doctor                # Health check
grep "^tier:" ~/.hermes/profiles/<name>/skills/*/SKILL.md | wc -l  # Count tiered skills
```

## References

- Hermes docs: https://hermes-agent.nousresearch.com/docs/user-guide/profiles
- Profile commands: https://hermes-agent.nousresearch.com/docs/reference/profile-commands
- Multi-profile gateways: https://hermes-agent.nousresearch.com/docs/user-guide/multi-profile-gateways
- Profile distributions: https://hermes-agent.nousresearch.com/docs/user-guide/profile-distributions
- UI/UX Pro Max skill: https://github.com/nextlevelbuilder/ui-ux-pro-max-skill

## Example

```bash
# Load this skill
skill_view(name='hermes-profiles')
# Run the verification commands listed in the skill
```
