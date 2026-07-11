---
name: hermes-profile-setup
description: >
  Setup, optimize, and manage Hermes Agent profiles — multiple isolated agents
  on one machine. Covers: profile creation, skills optimization, fallback chains,
  .no-bundled-skills marker, simulation, and scaling. Triggers: 'profile setup',
  'create profile', 'profile architecture', 'multi-profile', 'profile optimize'.
version: 1.0.0
tier: 3
priority: 50
lifecycle: active
tags: [hermes, profiles, multi-agent, setup, optimization, architecture]
related_skills: [hermes-agent, luna-cosmic, simulate, kanban]
pinned: false---

# Hermes Profile Setup

Setup, optimize, and manage multiple Hermes profiles — each an isolated agent
with its own config, skills, memory, personality, and gateway.

## When to Use

- Creating new profiles (specialist agents)
- Optimizing existing profiles (skills cleanup)
- Setting up fallback chains (model resilience)
- Simulating profile architecture (risk analysis)
- Scaling profiles (3-5 easy, 10+ needs automation)

## Quick Start

```bash
# Create profile (clone config + skills from default)
hermes profile create coder --clone --description "Code specialist"

# Customize
hermes -p coder config set model.default openai/gpt-4o
hermes -p coder config set terminal.cwd ~/projects/

# Create alias
hermes profile alias coder

# Test
coder chat "hello"
```

## 7-Step Profile Setup Workflow

### Step 1: Create Profile
```bash
hermes profile create <name> --clone --description "<role>"
```
- `--clone`: copies config.yaml, .env, SOUL.md, ALL skills
- `--no-skills`: empty profile (no bundled skills)
- `--clone-from <source>: clone from specific profile

**Pitfall:** `--clone` copies ALL 317 skills → bloat. Fix in Step 3.

### Step 2: Write SOUL.md
Write personality specific to the profile's role:
- Identity, Mission, Personality
- NEVER rules (safety constraints)
- ALWAYS rules (quality standards)
- Output format

**Pitfall:** SOUL.md changes require `/reset` for existing sessions.

### Step 3: Optimize Skills (CRITICAL)
Remove irrelevant skills to reduce context tokens:

```bash
# Count before
find ~/.hermes/profiles/<name>/skills -name "SKILL.md" | wc -l

# Remove irrelevant categories
rm -rf ~/.hermes/profiles/<name>/skills/<category>/

# Count after
find ~/.hermes/profiles/<name>/skills -name "SKILL.md" | wc -l
```

**Target skill counts:**
- Generalist (CEO): 300+ skills (keep all)
- Coder: 100-150 skills (github, software-development, devops, mcp)
- Researcher: 80-100 skills (research, devops/simulate, mcp)
- Writer: 50-70 skills (productivity, creative, methodology)

**Savings:** ~40 tokens/skill removed × N skills = significant per-request savings.

### Step 4: Set .no-bundled-skills Marker
```bash
echo "Optimized skills. hermes update will NOT re-seed." \
  > ~/.hermes/profiles/<name>/.no-bundled-skills
```

**Pitfall:** Without this marker, `hermes update` re-seeds ALL bundled skills
back into the profile, undoing Step 3.

### Step 5: Configure Model + Fallback
```bash
# Set primary model
hermes -p <name> config set model.default <model>
hermes -p <name> config set model.provider <provider>

# Set fallback chain
hermes -p <name> config set fallback_providers '["openai", "zai"]'
```

**Fallback flow:** primary → fallback[0] → fallback[1] → ...

### Step 6: Create Alias
```bash
hermes profile alias <name>
# Creates ~/.local/bin/<name> → hermes -p <name> "$@"
```

### Step 7: Test
```bash
hermes -p <name> chat -q "Em là ai?" --quiet
hermes -p <name> doctor
hermes -p <name> skills list | head -10
```

## Profile Architecture Patterns

### Pattern A: Role-Based (Recommended)
```
~/.hermes/profiles/
├── coder/        ← Code specialist (GPT-4o or mimo)
├── researcher/   ← Research specialist (Gemini or mimo)
├── writer/       ← Content specialist (mimo)
└── designer/     ← Design specialist (DALL-E or mimo)
```

### Pattern B: Project-Based
```
~/.hermes/profiles/
├── project-a/    ← All skills for project A
├── project-b/    ← All skills for project B
└── experiment/   ← Sandbox for testing
```

### Pattern C: Team-Based
```
~/.hermes/profiles/
├── alice/        ← Alice's agent
├── bob/          ← Bob's agent
└── shared/       ← Shared team agent
```

## Scaling Guide

| Profiles | Difficulty | What's Needed |
|----------|-----------|---------------|
| 3-5 | Easy | Nothing extra |
| 10 | Medium | Registry + automation scripts |
| 20+ | Hard | Multiplex mode + containerization |
| 100+ | Very Hard | K8s + separate machines |

### Multiplex Mode (20+ profiles)
```bash
hermes config set gateway.multiplex_profiles true
hermes gateway restart
```
One gateway process serves ALL profiles. Reduces RAM from N×300MB to 300MB.

### Automation Scripts
```bash
# Config sync across profiles
for p in coder researcher writer; do
  hermes -p $p config set model.default mimo-v2.5-pro
done

# Health check all profiles
for p in coder researcher writer; do
  hermes -p $p doctor
done

# Backup all profiles
for p in coder researcher writer; do
  hermes profile export $p -o ~/backups/$p.tar.gz
done
```

## Pitfalls (from GitHub Issues + Source Code)

1. **Desktop cache stale after delete** (#49289) → Restart desktop app
2. **Cron resolves to wrong profile** (#49158) → Specify profile explicit in cron
3. **Desktop switcher ≠ session switch** (#49765) → Use CLI `hermes -p <name>`
4. **Delete fails silently** (#47368) → Verify: `hermes profile list`
5. **TUI writes to wrong state.db** (#46144) → Use CLI for named profiles
6. **Rename leaves stale dir** (#45474) → Check old dir gone after rename
7. **Skills re-seed on update** → `.no-bundled-skills` marker prevents
8. **SOUL.md changes = new session** → `/reset` to apply
9. **Token conflict** → Only 1 gateway (default); profiles = CLI only
10. **Filesystem not sandboxed** → Known limitation; accept + document
11. **Config migration auto-runs** → Check config after creating profile
12. **Gateway auto-registers** → Don't create gateway for CLI-only profiles

## Simulation Framework

For 100+ scenario simulation, use 8-Category Framework:

| Category | Scenarios | Focus |
|----------|-----------|-------|
| Kinh tế | 15 | Token cost, disk, API key sharing |
| Security | 15 | Filesystem, secrets, prompt injection |
| Governance | 15 | Authority, routing, succession |
| Xã hội | 15 | UX, onboarding, confusion |
| Công nghệ | 20 | Model change, API breaks, compatibility |
| Thiên tai | 12 | Corruption, data loss, SSD failure |
| Ngoại giao | 12 | Rate limits, external services |
| Thời gian | 15 | 1 month → 50 years |

Target: 100-130 scenarios. Distribution: HIGH 20-30%, MED 40-50%, LOW 20-30%.

## Commands Reference

```bash
# List profiles
hermes profile list

# Show profile details
hermes profile show <name>

# Set description (for kanban routing)
hermes profile describe <name> --text "Code specialist"

# Rename profile
hermes profile rename old new

# Export/Import
hermes profile export <name> -o backup.tar.gz
hermes profile import backup.tar.gz

# Delete profile
hermes profile delete <name> --yes

# Use profile as default
hermes profile use <name>

# Use profile for one command
hermes -p <name> chat
hermes -p <name> config set ...
hermes -p <name> skills list
hermes -p <name> doctor
```

## Verification

```bash
# Check all profiles
hermes profile list

# Check specific profile
hermes profile show <name>

# Check skills count
hermes -p <name> skills list | wc -l

# Check fallback config
grep fallback_providers ~/.hermes/profiles/<name>/config.yaml

# Check .no-bundled-skills marker
cat ~/.hermes/profiles/<name>/.no-bundled-skills

# Test profile
hermes -p <name> chat -q "test" --quiet
```

## Example

```bash
# Load this skill
skill_view(name='hermes-profile-setup')
# Run the verification commands listed in the skill
```
