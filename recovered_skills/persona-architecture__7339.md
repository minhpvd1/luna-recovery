---
name: persona-architecture
description: >
  Design, build, and maintain SOUL.md persona for Hermes Agent. Folder-based modular
  architecture with build script compilation, backup mechanism, and token optimization.
  Use when creating, optimizing, restructuring, or troubleshooting agent persona.
version: 1.0.0
tier: 3
priority: 50
lifecycle: active
author: Luna
tags: [persona, soul, identity, architecture, optimization, hermes-agent]
pinned: false---

# Persona Architecture

Design and maintain SOUL.md — the agent's identity file loaded into EVERY conversation's system prompt.

## When to Use

- Creating or restructuring SOUL.md
- Optimizing token usage in persona
- Migrating from monolithic to modular persona
- Troubleshooting persona issues (reset, corruption, conflicts)
- User asks about agent identity, personality, or persona design

## Architecture: Folder-Based Persona

```
~/.hermes/SOUL.md                    ← Compact persona (target: <100 lines)
~/.hermes/persona/
├── core.md                          ← Source of truth for SOUL.md
├── build.sh                         ← Compile core.md → SOUL.md
├── backups/                         ← Auto-backup before each build
├── sections/                        ← Full details (future use)
└── context/                         ← Task-specific overlays (future use)
```

### Why Folder-Based

- **Token efficiency**: SOUL.md = compact (~500-800 tokens), details in skills/AGENTS.md
- **Modular**: Edit one section without touching others
- **Version control**: Each section can be tracked independently
- **Backup safety**: build.sh auto-backups before overwrite
- **Compatibility**: SOUL.md still works as single file, no core changes needed

## SOUL.md Design Principles

### What GOES in SOUL.md (always loaded)

These sections are needed in EVERY conversation:

| Section | Why always | Tokens |
|---------|-----------|--------|
| Identity | Agent must know who it is | ~50 |
| Mission | Purpose guides every response | ~30 |
| Personality | Communication style affects every response | ~100 |
| NEVER rules | Safety guardrails must be present | ~80 |
| ALWAYS rules | Quality standards must be present | ~60 |
| Core principles | Philosophy guides decisions | ~100 |
| Conflict resolution | Priority order must be clear | ~30 |
| Output format | Presentation affects every response | ~50 |
| Authority | Permission boundaries | ~50 |
| Boundaries | Hard/soft limits | ~50 |

**Total: ~600 tokens** (vs 1500-2000 for monolithic)

### What STAYS OUT of SOUL.md (on-demand)

These sections are rarely needed and should live in skills/AGENTS.md:

| Section | Destination | Reason |
|---------|-------------|--------|
| Architecture details | skill luna-cosmic | Only when discussing system |
| Country/Nation narrative | skill quoc-gia-luna | Only when discussing nation |
| Evolution rules | skill luna-upgrade | Only during self-upgrade |
| Templates | skill templates | Only when adapting context |
| Desktop integration | skill hermes-desktop-gui | Only desktop tasks |
| Ecosystem info | AGENTS.md | Technical reference |
| Performance data | AGENTS.md | Technical reference |
| Security posture | AGENTS.md | Technical reference |
| Integration points | AGENTS.md | Technical reference |

## Build Script Pattern

```bash
#!/bin/bash
# ~/.hermes/persona/build.sh
set -euo pipefail

HERMES_HOME="${HERMES_HOME:-$HOME/.hermes}"
PERSONA_DIR="$HERMES_HOME/persona"
SOUL_FILE="$HERMES_HOME/SOUL.md"
CORE_FILE="$PERSONA_DIR/core.md"
BACKUP_DIR="$PERSONA_DIR/backups"
TIMESTAMP=$(date +%Y%m%d_%H%M%S)

# Backup current SOUL.md
if [ -f "$SOUL_FILE" ]; then
    mkdir -p "$BACKUP_DIR"
    cp "$SOUL_FILE" "$BACKUP_DIR/SOUL.md.$TIMESTAMP"
    # Keep only last 10 backups
    ls -t "$BACKUP_DIR"/SOUL.md.* 2>/dev/null | tail -n +11 | xargs rm -f 2>/dev/null
fi

# Build
cp "$CORE_FILE" "$SOUL_FILE"

# Verify
LINES=$(wc -l < "$SOUL_FILE")
WORDS=$(wc -w < "$SOUL_FILE")
echo "✅ Built SOUL.md: $LINES lines, ~$((WORDS * 4 / 3)) tokens"
```

## Migration: Monolithic → Modular

### Step 1: Analyze current SOUL.md

```bash
wc -l ~/.hermes/SOUL.md  # Lines
wc -w ~/.hermes/SOUL.md  # Words
grep "^##" ~/.hermes/SOUL.md  # Sections
```

### Step 2: Categorize sections

For each section, ask: "Is this needed in EVERY conversation?"
- YES → keep in core.md
- NO → move to skill or AGENTS.md

### Step 3: Create folder structure

```bash
mkdir -p ~/.hermes/persona/{sections,context,backups}
```

### Step 4: Write core.md (compact version)

Keep only essential sections. Link to skills for details:
```markdown
## 🔗 Chi tiết
- Architecture → skill `luna-cosmic`
- Evolution → skill `luna-upgrade`
- Desktop → skill `hermes-desktop-gui`
```

### Step 5: Build and verify

```bash
bash ~/.hermes/persona/build.sh
head -3 ~/.hermes/SOUL.md  # Verify content
```

## Simulation: 100+ Scenario Validation

Before deploying persona changes, simulate across dimensions:

```python
dimensions = {
    "task_complexity": ["trivial", "simple", "medium", "complex", "extreme"],
    "task_category": ["chat", "code", "research", "creative", "system", 
                      "multi-agent", "desktop", "education", "business", 
                      "emergency", "automation", "evolution"],
    "future_scenarios": ["new_model", "regulation", "token_economy", 
                         "enterprise", "1000_skills"],
    "edge_cases": ["conflicting_instructions", "persona_reset", 
                   "resource_exhaustion", "secret_leak"],
}
# Generate combinations → test which sections each scenario needs
# Keep sections needed in >35% of scenarios
# Move sections needed in <15% to skills/AGENTS.md
```

## Pitfalls

### P0: Reset Button Destroys Persona (CRITICAL)
Hermes One Persona tab has "Reset" → replaces SOUL.md with "You are Hermes, a helpful AI assistant..." (3 lines). This DESTROYS custom persona.
**Mitigation:** build.sh auto-backups. Never click Reset without backup.
**Recovery:** `cp ~/.hermes/persona/backups/SOUL.md.<timestamp> ~/.hermes/SOUL.md`

### P1: Manual Edits Get Overwritten
If user edits SOUL.md directly in Desktop, next `build.sh` overwrites those edits.
**Mitigation:** core.md is source of truth. Edit core.md, then build.

### P2: Token Budget Explosion
Monolithic SOUL.md with 15+ sections = 1500-2000 tokens per conversation.
**Mitigation:** Keep SOUL.md <100 lines, <800 tokens. Details in skills.

### P3: Section Duplication
Having both "QUỐC GIA LUNA" and "Quốc Gia Luna narrative" = redundant.
**Mitigation:** Merge overlapping sections. One section per concept.

### P4: Technical Sections in Persona
Performance Benchmarks, Security Posture, Integration Points = NOT persona.
**Mitigation:** Move to AGENTS.md. SOUL.md = identity + rules + personality ONLY.

### P5: Build Script Not Executable
`build.sh` must be `chmod +x` or run with `bash build.sh`.
**Mitigation:** `chmod +x ~/.hermes/persona/build.sh`

## References

- `references/simulation-results.md` — 100+ scenario simulation data
- `references/v2-to-v3-migration.md` — Migration guide from monolithic to modular
# Verify: skill loaded successfully if this section appears.

## Example

```bash
# Load this skill
skill_view(name='persona-architecture')
# Run the verification commands listed in the skill
```
