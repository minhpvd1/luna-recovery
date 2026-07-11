---
name: hermes-setup-patterns
description: >
  Set up and organize Hermes profiles, skill tiers, tool tiers, bundles, registries,
  and setup knowledge bases. Use when creating profiles, optimizing skill/tool organization,
  building tier systems, or setting up auto-generated registries. Triggers on 'setup profile',
  'profile architecture', 'skill tiers', 'tool tiers', 'skill bundles', 'tool bundles',
  'setup registry', 'registry auto-generate'.
version: 1.0.1
tier: 3
priority: 60
pinned: false
lifecycle: active
author: Luna
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [hermes, profiles, skills, tools, tiers, bundles, registry, setup]
    related_skills: [hermes-agent, luna-cosmic, orchestration]
---

# Hermes Setup Patterns

Set up and organize Hermes systems: profiles, skill tiers, tool tiers, bundles, registries, and auto-generated knowledge bases.

## When to Use

- Creating new Hermes profiles
- Optimizing skill organization (tiers, bundles, registries)
- Optimizing tool organization (tiers, bundles, registries)
- Building setup knowledge bases
- Auto-generating registries from configs

## Profile Architecture

### Create Profile

```bash
hermes profile create <name> --clone --no-alias --description "<description>"
```

### Configure Profile

```bash
hermes -p <name> config set model.default mimo-v2.5-pro
hermes -p <name> config set model.provider xiaomi
hermes -p <name> config set terminal.cwd /path/to/project
hermes -p <name> config set fallback_providers '["openai", "zai"]'
hermes profile alias <name>
```

### Optimize Skills (Remove Unused)

After `--clone`, profiles get ALL skills from source. Remove unused:

```python
import shutil
from pathlib import Path

skills_dir = Path.home() / ".hermes" / "profiles" / "<name>" / "skills"
keep_categories = {"category1", "category2"}

for item in skills_dir.iterdir():
    if item.is_dir() and item.name not in keep_categories:
        shutil.rmtree(item)
```

### Prevent Re-seed

```bash
echo "Optimized skills. hermes update will NOT re-seed." > ~/.hermes/profiles/<name>/.no-bundled-skills
```

## Skill Tier System

### Frontmatter Fields

```yaml
---
name: skill-name
tier: 1          # 1=Core (pinned), 2=Important, 3=Support
priority: 95     # 50-100, higher = load first
pinned: true     # true = cannot delete
---
```

### Tier Definitions

| Tier | Priority | Pinned | Use |
|------|----------|--------|-----|
| 1 (Core) | 90-100 | ✅ | Essential skills, cannot delete |
| 2 (Important) | 70-89 | ❌ | Frequently used, should keep |
| 3 (Support) | 50-69 | ❌ | On-demand, specialized |

### Set Tier for All Skills

```python
# See references/skill-tier-setup.py
```

## Skill Bundles

### Bundle Format (YAML)

```yaml
name: bundle-name
description: Bundle description
skills:
  - skill-1
  - skill-2
  - skill-3
instruction: |
  Load all skills in this bundle. Use when doing X.
```

### Bundle Location

```
~/.hermes/skill-bundles/*.yaml
```

### Bundle Behavior

- `/bundle-name` loads all skills in the bundle
- Bundle wins when name conflicts with skill
- Missing skills are gracefully skipped

## Tool Tier System (Unified Toolsets + MCP)

### Tier Definitions

| Tier | Tools | Description |
|------|-------|-------------|
| 1 (Core) | terminal, file, memory, todo, skills, delegation, cronjob, clarify, github_mcp | Essential for ALL tasks |
| 2 (Important) | web, browser, vision, code_execution, image_gen, tts, session_search, context_engine, computer_use, context7_mcp, n8n_mcp | Needed for most tasks |
| 3 (Optional) | video, video_gen, x_search, moa, yuanbao, homeassistant, spotify | Specialized tasks |

### Tool Bundles

```yaml
name: dev
description: Development workflow
tools:
  - terminal
  - file
  - code_execution
  - github_mcp
instruction: |
  Load all development tools.
```

Bundle location: `~/.hermes/tool-bundles/*.yaml`

## Setup Registry (Knowledge Base)

### Folder Structure

```
~/.hermes/setup-registry/
├── README.md              # Self-documented
├── registry.md            # Overview ALL setups (auto-generated)
├── history.md             # What was done, when
├── status.md              # What's working (auto-generated)
├── improvements.md        # What can be better
├── workflows.md           # How to do things
├── scaling.md             # How to scale
├── integration.md         # How systems connect
├── future.md              # What's coming
├── setup-registry.sh      # Auto-generate setup registry
├── skill-registry.sh      # Auto-generate skill registries
├── tool-registry.sh       # Auto-generate tool registry
└── generate-all.sh        # Master script (runs all)
```

### Auto-Generate All Registries

```bash
~/.hermes/setup-registry/generate-all.sh
```

### Auto-Generate Individual

```bash
~/.hermes/setup-registry/setup-registry.sh    # Setup registry
~/.hermes/setup-registry/skill-registry.sh    # Skill registries (per-profile)
~/.hermes/setup-registry/tool-registry.sh     # Tool registry
```

## Plugin Integration Workflow (Verified 2026-06-27, Ponytail)

Khi cài + tích hợp Hermes plugin mới, dùng 5-step workflow:

```
1. INSTALL   → hermes plugins install <repo> --enable
2. CONFIG    → Tạo ~/.config/<plugin>/config.json (nếu cần)
3. SOUL.md   → Patch SOUL.md với key principles từ plugin (compact, KHÔNG copy full)
4. VERIFY    → Chạy ad-hoc verification script (/tmp/hermes-verify-*.py)
5. RESTART   → hermes gateway restart
```

### Ad-hoc Verification Pattern

Khi edit SOUL.md/AGENTS.md (markdown, không có test suite):

```python
# /tmp/hermes-verify-<name>.py
import sys
from pathlib import Path
c = Path.home().joinpath(".hermes/SOUL.md").read_text()
checks = [("keyword1", "desc1"), ("keyword2", "desc2")]
errs = [d for k, d in checks if k not in c]
if errs:
    for e in errs: print(f"FAIL: {e}")
    sys.exit(1)
print(f"ALL {len(checks)} CHECKS PASSED")
```

### YAGNI Override Pattern (SOUL.md)

Khi tích hợp coding philosophy (ponytail, YAGNI, minimal code) vào SOUL.md:
- Thêm "The Ladder" vào rule #1 "Đơn giản" (compact, 3 dòng)
- Thêm convention vào "LUÔN PHẢI" (1 dòng)
- Thêm output rule vào "Output Format" (1 dòng)
- **QUAN TRỌNG:** Thêm "Override Rules" — exceptions khi KHÔNG dùng YAGNI:
  1. Anti-sycophancy (KHÔNG bịa data)
  2. Context-dependent (tự làm, không delegate)
  3. Safety/security (KHÔNG simplify validation)
  4. HM explicitly asked (cho chi tiết)
  5. Production scale (FTS5不够 → Elasticsearch OK)
  6. Test minimum (3 checks, không 1)
  7. Auth minimum (threat model review)

**Pitfall:** KHÔNG copy full plugin rules vào SOUL.md — chỉ compact summary. Plugin auto-inject full rules mỗi turn.

### Subagent Timeout Pitfall

Khi dùng goal delegation cho simulation/verification:
- 120s timeout KHÔNG đủ cho 20+ scenarios (mỗi scenario = 2-3 tool calls)
- Fix: chia thành 2-3 goals, mỗi goal ≤15 scenarios
- Hoặc chạy trực tiếp bằng execute_code (nhanh hơn, không timeout)

## Pitfalls

1. **`--clone` copies ALL skills** — After clone, profiles have ALL source skills. Must manually remove unused + set `.no-bundled-skills` marker.

2. **`hermes update` re-seeds skills** — Without `.no-bundled-skills` marker, `hermes update` re-seeds bundled skills into profile, undoing optimization.

3. **Skills without frontmatter** — Default to Tier 3, priority 50, pinned false. Must add frontmatter to set tier.

4. **Profiles don't sandbox filesystem** — All profiles share OS user. `home_mode: profile` can isolate HOME but needs manual setup.

5. **SOUL.md changes need /reset** — Existing sessions use old prompt state. Must `/reset` after SOUL.md changes.

6. **Desktop profile switcher ≠ session switch** — Desktop UI switcher doesn't switch active session. Use CLI `hermes -p <name> chat` instead.

7. **Profile rename leaves stale directory** — Verify old directory is gone after rename.

8. **Delete profile may fail silently** — Verify with `hermes profile list` after delete.

## Verification

```bash
hermes profile list                    # Show all profiles
hermes -p <name> skills list           # Show profile skills
hermes -p <name> doctor                # Health check
~/.hermes/setup-registry/generate-all.sh  # Regenerate all registries
```

## Example

```bash
# Load this skill
skill_view(name='hermes-setup-patterns')
# Run the verification commands listed in the skill
```
