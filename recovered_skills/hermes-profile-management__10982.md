---
name: hermes-profile-management
description: >
  Setup, configure, and manage Hermes Agent profiles — create specialized agents
  with isolated memory, skills, SOUL.md, and model config. Covers architecture
  decisions (which profiles to create, model strategy, skills allocation),
  ROI analysis, and the full setup workflow.
version: 1.1.0
tier: 3
priority: 50
lifecycle: active
triggers:
  - "profile setup"
  - "tạo profile"
  - "new profile"
  - "profile architecture"
  - "multi-profile"
  - "skills allocation"
tags: [hermes, profiles, architecture, setup, multi-agent]
related_skills: [hermes-agent, simulate, luna-cosmic, kanban-orchestrator]
pinned: false---

# Hermes Profile Management

## When to Use

- HM asks to create a new Hermes profile
- Designing profile architecture (which profiles, models, skills)
- Evaluating ROI of adding profiles
- Configuring SOUL.md, model, skills per profile

## Key Principle

> Hermes profiles = independent agents with isolated state.
> Each profile = its own config.yaml, .env, SOUL.md, memories, sessions, skills.
> Profiles share filesystem (NO sandbox) and OS user.

## Quick Reference

```bash
hermes profile create <name> --clone        # clone config+skills from active
hermes profile create <name> --clone-all    # clone everything
hermes profile show <name>                  # inspect
hermes profile alias <name>                 # create ~/.local/bin/<name>
hermes -p <name> config set model.default X # configure model
hermes -p <name> config set terminal.cwd X  # set working directory
hermes -p <name> chat -q "test" --quiet     # test profile
```

## 5-Step Setup Workflow

### Step 1: Create profile
```bash
hermes profile create <name> --clone --no-alias --description "Role description"
```
Pitfall: `--clone` copies ALL 317 skills. Use `--no-skills` for empty start.

### Step 2: Write SOUL.md
Write role-specific SOUL.md. Keep it compact (~50 lines). Must include:
- Identity (who am I)
- Mission (what I do)
- KHÔNG BAO GIỜ (5-8 NEVER rules)
- LUÔN PHẢI (3-5 ALWAYS rules)
- Output Format

See `references/soul-templates.md` for templates.

### Step 3: Configure model + paths
```bash
hermes -p <name> config set model.default <model-id>
hermes -p <name> config set model.provider <provider>
hermes -p <name> config set terminal.cwd /path/to/project
```
Pitfall: base_url from cloned config may be wrong for new provider. Check with:
`grep base_url ~/.hermes/profiles/<name>/config.yaml`

### Step 4: Create alias
```bash
hermes profile alias <name>
```
Creates `~/.local/bin/<name>` → `hermes -p <name>`.

### Step 5: Test
```bash
hermes -p <name> chat -q "Em tên gì? Chỉ nói tên thôi." --quiet
```
Pitfall: First test may return cached/default identity. Run twice if needed.
Pitfall: `--quiet` suppresses banner but still shows reasoning. Use `| tail -3` for clean output.

## Architecture Decision: When to Create a Profile

Create a new profile when:
- Need ISOLATED memory (code patterns ≠ research sources)
- Need DIFFERENT model (coding → Claude, research → Gemini)
- Need SKILLS SUBSET (50 focused skills vs 317 noise)
- Need SEPARATE GATEWAY (public bot for others)
- Need DISTRIBUTION (share agent via git)

Do NOT create when:
- Luna (default) handles the task well
- Only need different terminal.cwd (just set config)
- Task is one-off (not recurring)
- Adding complexity without clear benefit

## Model Strategy

| Strategy | When | Cost |
|----------|------|------|
| Same model (all profiles) | Simplicity优先, budget tight | $0 thêm |
| Different models | Need capability boost per domain | $5-15/tháng |
| Hybrid | Core profiles same, specialist different | $3-10/tháng |

HM preference (2026-06-24): Same model (mimo-v2.5-pro) cho tất cả.
Reason: đơn giản, $0 thêm, chỉ cần memory isolation + skills focus.

## Skills Allocation Pattern

Default clone = ALL 317 skills. Filter by domain.

**Core Principle: 1 PROFILE = 1 PRIMARY ROLE (bậc thầy) + N RELATED SKILLS (mạnh, hỗ trợ)**
- KHÔNG: 1 profile = 1 skill (quá hẹp)
- KHÔNG: 1 profile = many unrelated (quá rộng, như default)
- ĐÚNG: 1 primary domain + related domains SUPPORT primary

| Profile | Primary (bậc thầy) | Related (mạnh) | Skills |
|---------|---------------------|----------------|--------|
| Luna (CEO) | Orchestrate + Strategy | Everything overview | 318 |
| Coder | Code + Architecture | DevOps, Debug, Security, Git, Testing | 137 |
| Researcher | Web + Deep Research | Analysis, Market, Simulation, Monitoring | 89 |
| Writer | Book + Document | Design, Presentation, Translation, OCR | 58 |
| Designer | UI/UX + Visual | Diagrams, AI Image, Presentation, Web Design | 47 |

Pitfall: Skills are SHARED files (not copied per profile).
When `hermes update` syncs new skills, ALL profiles get them.

## Skills Optimization (CRITICAL — Verified 2026-06-24)

`--clone` copies ALL 317 skills → ~12K tokens in system prompt per request → WASTE.

### Optimization Workflow
```bash
# 1. Count before
find ~/.hermes/profiles/<name>/skills -name "SKILL.md" -type f | wc -l

# 2. Remove irrelevant categories
rm -rf ~/.hermes/profiles/<name>/skills/research/     # coder doesn't need
rm -rf ~/.hermes/profiles/<name>/skills/trading/       # writer doesn't need
# ... keep only relevant categories

# 3. Set marker to prevent re-seed on hermes update
echo "Optimized skills. Do not re-seed." > ~/.hermes/profiles/<name>/.no-bundled-skills

# 4. Verify
find ~/.hermes/profiles/<name>/skills -name "SKILL.md" -type f | wc -l
```

### Fallback Chain Setup (CRITICAL — Verified 2026-06-24)

Each profile should have fallback providers for model resilience:
```bash
hermes -p <name> config set fallback_providers '["openai", "zai"]'
```
This creates: mimo → GPT-4o → GLM-4 fallback chain.

Without fallback: 1 model failure = profile offline.
With fallback: auto-switch to next provider.

## Skill Tier System (Built-in)

Skills have frontmatter fields that control loading behavior:

```yaml
---
tier: 1          # 1=Critical, 2=Important, 3=Support
priority: 85     # 0-100 (90+=load first, 70-89=high, 50-69=medium, <50=low)
pinned: true     # Protected from deletion (patch/edit still OK)
lifecycle: active # active/deprecated/archived
---
```

| Tier | Description | Load Behavior |
|------|-------------|---------------|
| 1 | Core (critical) | Always available, pinned |
| 2 | Important (domain) | Frequently used, high priority |
| 3 | Support (specialized) | On-demand, lower priority |

Meta-skills (Tier 1): hermes-agent, luna-cosmic, luna-upgrade, orchestration, simulate, brainstorm, do, chom.

## External Skills Discovery

Hermes Hub has community skills. Search and install:
```bash
hermes skills search "ui ux"           # search hub
hermes -p <name> skills install <id> -y  # install to profile
```

Verified discovery (2026-06-24):
- `lobehub/ui-ux-designer` — Basic UI/UX (community)
- `nextlevelbuilder/ui-ux-pro-max` — 96.1k ⭐, 161 rules, 67 styles, 10 stacks
  Install from GitHub: `git clone` → copy `.claude/skills/*` to profile skills/

## Skills Allocation After Optimization

| Profile | Before | After | Categories Kept |
|---------|--------|-------|-----------------|
| Luna (CEO) | 318 | 318 | ALL (không đổi) |
| Coder | 317 | 137 | software-development, devops, github, mcp, autonomous-ai-agents |
| Researcher | 317 | 89 | research, devops (simulate/watchers), mcp |
| Writer | 317 | 58 | productivity, creative, methodology |
| Designer | 320 | 47 | creative (24), productivity (5), mcp (5), devops (2), methodology (1), ui-ux-pro-max (7) |

### .no-bundled-skills Marker
File: `~/.hermes/profiles/<name>/.no-bundled-skills`
Purpose: `hermes update` sẽ KHÔNG re-seed bundled skills vào profile này.
Without marker: skills get re-added after every update → bloat trở lại.

### Disk Savings
Optimized profiles: ~55-63MB each (was ~93MB). Total saved: ~182MB.

## Scaling Architecture (Verified 2026-06-24, 50+ scenarios)

### Tiers

| Tier | Profiles | Difficulty | Infrastructure |
|---|---|---|---|
| 3-5 | Easy | None. Hermes handles tudo. |
| 10 | Medium | Registry + automation scripts |
| 20+ | Hard | Multiplex mode + containerization |
| 100+ | Very Hard | K8s + orchestration layer |

### Key Constraint
`~/.hermes/profiles/` is HARDCODED by Hermes. Cannot change path. Flat structure only (no nested profiles).

### Resource Planning
- RAM: 1 gateway (multiplex) = ~300MB for N profiles. N gateways = N × 300MB.
- Disk: N profiles × ~60MB each (optimized)
- Skills: Must optimize per profile (58-137 range)
- API: Shared key = shared rate limit across profiles

### Multiplex Mode (for 10+ profiles)
```bash
hermes config set gateway.multiplex_profiles true
hermes gateway restart
```
One gateway process serves ALL profiles. Reduces RAM from N×300MB to 300MB.

## Config Sync Automation

```bash
# Sync model across all profiles
for p in coder researcher writer; do
  hermes -p $p config set model.default mimo-v2.5-pro
done

# Sync API keys
for p in coder researcher writer; do
  cp ~/.hermes/.env ~/.hermes/profiles/$p/.env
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

## Pitfalls (18 total — Verified 2026-06-24)

### From GitHub Issues (8)
1. **#49289: Desktop cache doesn't sync on delete** → Restart desktop app after delete
2. **#49158: Cron scripts resolve to wrong profile** → Always specify profile explicit in cron
3. **#49765: Desktop profile switcher ≠ session switch** → Use `hermes -p <name> chat` CLI
4. **#47368: Delete profile silently fails** → Verify with `hermes profile list` after delete
5. **#47512: No temperature per profile** → Set in config.yaml manually
6. **#46144: TUI writes session to wrong profile's state.db** → Use CLI mode for non-default
7. **#45474: Rename leaves stale directory** → Check old directory is gone after rename
8. **#43784: No template system yet** → Use `--clone` + customize workaround

### From Source Code (4)
9. **--clone copies ALL 317 skills** → `.no-bundled-skills` marker + manual cleanup
10. **--clone copies memories/MEMORY.md + USER.md** → Delete if want fresh start
11. **Config migration runs auto** → Check config after creating profile
12. **Gateway service auto-registers** → Don't create gateway for non-default profiles

### From Docs (4)
13. **No filesystem sandbox** → home_mode: profile if need isolation
14. **SOUL.md changes = new session** → /reset after changing SOUL.md
15. **Token conflict detection** → Only 1 gateway (default) to avoid
16. **hermes update re-seeds skills** → .no-bundled-skills marker prevents

### General (2)
17. **First test may show cached identity** → Run twice, or use `| tail -3`
18. **base_url inherited from clone** → Must manually change if switching provider
