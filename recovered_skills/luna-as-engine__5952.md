---
name: luna-as-engine
description: >
  Build interactive systems where Luna IS the engine — no code, just prompts + folder structure.
  Routing tables, 4-layer prompts, shared rules, mode switching, state persistence.
  Triggers: "interactive system", "game engine", "luna engine", "prompt system", "mode switching".
version: 1.0.0
tier: 3
priority: 50
pinned: false
lifecycle: active
triggers:
  - "interactive system"
  - "game engine"
  - "luna engine"
  - "prompt system"
  - "mode switching"
  - "world builder"
  - "skill forge"
  - "gamification prompt"
tags: [architecture, prompt-engineering, interactive, gamification, luna]
related_skills: ["simulation-world", "system-instruction-design", "brainstorm", "simulate"]
---

# Luna As Engine

> Build interactive systems where Luna = engine. No Python. No code. Prompts + folders.

## When to Use

- Building interactive systems (game, practice, simulation)
- Multi-mode setups (create + run)
- Gamification (HP/XP/Badge/Rank)
- State persistence across sessions
- User says "build a system for X" where X needs interaction loops

## When NOT to Use

- Simple one-off tasks → just do it
- Needs external API/DB → use code
- Single-mode, single-turn → no architecture needed

## Architecture Pattern

```
project/
├── AGENTS.md          ← Orchestrator + routing table + boundary rules
├── index.yaml         ← Registry of all entities
├── STATUS.md          ← Self-documenting
├── prompts/
│   ├── core-rules.md  ← SHARED rules (gamification, state, save/load)
│   ├── mode-a.md      ← Mode A prompt (4-layer)
│   ├── mode-b.md      ← Mode B prompt (4-layer)
│   ├── mode-c.md      ← Mode C prompt (4-layer, optional)
│   └── narrator.md    ← Shared voice/narrative rules
├── entities/          ← Domain-specific content
│   ├── <name>/
│   │   ├── spec.yaml
│   │   └── narrative.md
│   ├── _templates/
│   └── _schema.md
└── saves/
    ├── _format.md
    └── <name>.json
```

## 4-Layer Prompt Architecture

From system-instruction-design skill:

| Layer | Purpose | Example |
|---|---|---|
| L1: ROLE | Who am I? | "Bạn là GAME MASTER" |
| L2: CLASSIFY | What kind of input? | Routing table: input → handler |
| L3: LOOP | How to process | Game loop / workflow phases |
| L4: RULES | Constraints | No break character, no auto-JSON |

## Routing Table Pattern

From simulation-world skill:

```
| Input Pattern | Mode | Handler |
|---|---|---|
| "create X" | Mode A | mode-a.md |
| "run X" | Mode B | mode-b.md |
| "/save" | COMMAND | Save state |
| "/load" | COMMAND | Load state |
| Không match | Ask | — |
```

## Key Design Rules

1. **Shared rules = DRY**: Core gamification/state in one file, referenced by all modes
2. **Narrator = generic**: Voice rules reference per-entity files (npcs.yaml), not hardcoded
3. **Roles = distinct**: Each mode gets unique role (GAME MASTER vs ARCHITECT)
4. **Setup before loop**: Ask questions BEFORE starting game loop
5. **Boundary in AGENTS.md**: "CHỈ hoạt động khi explicitly directed here"
6. **State = JSON on disk**: Luna writes directly to file, NOT print to chat
7. **Schema per entity type**: _schema.md defines required fields
8. **Templates reference schema**: Every template points to _schema.md

## Pitfalls

1. **ROLE CONFLICT** — Two modes sharing same role name → user confused which mode is active. Fix: distinct roles per mode.
2. **SHANGHAI LEAK** — Hardcoding world-specific content (NPC names) in shared prompts → breaks other worlds. Fix: reference per-entity files.
3. **MISSING SETUP** — Going straight to game loop without asking skill/world → user lost. Fix: explicit SETUP step before loop.
4. **CHAT-BASED STATE** — Printing JSON to chat instead of writing to file → state lost on session end. Fix: "Luna writes directly to file".
5. **AUTO-LOAD CONFLICT** — AGENTS.md loads in unrelated sessions → wrong behavior. Fix: boundary rule "CHỈ when explicitly directed".
6. **DUPLICATE RULES** — Gamification rules in both core-rules.md AND mode prompt → drift. Fix: reference, don't copy.
7. **NO /list COMMAND** — User can't see existing saves → frustration. Fix: "/list" reads saves/*.json.
8. **MODE OVERLOAD** — Adding too many modes (3+) makes system feel chaotic → user says "dễ loạn quá" and deletes. Fix: 2 modes max unless user explicitly asks for more. When user shows interest in new mode, brainstorm + prototype in sandbox folder FIRST, don't integrate into main system until confirmed. Verified: 2026-07-05, Mode 3 (Adventure) explored then deleted.

## Project Restructuring

When user wants to nest a project inside a parent folder (e.g., `1.worlds/` → `1.worlds/skill_work/` + `1.worlds/2.adventure/`):

1. `mkdir -p parent/new_subfolder`
2. `mv old_project/* parent/new_subfolder/`
3. `rmdir old_project` (if empty)
4. Update any AGENTS.md boundary rules + paths
5. Verify: `find parent/ -type f | wc -l` matches expected count

**Pitfall**: shell `getcwd` error after renaming current directory — harmless, `cd` to new path fixes it.
8. **MODE OVERLOAD** — Adding too many modes (3+) makes system feel chaotic → user says "dễ loạn quá" and deletes. Fix: 2 modes max unless user explicitly asks for more. When user shows interest in new mode, brainstorm + prototype in sandbox folder FIRST, don't integrate into main system until confirmed. Verified: 2026-07-05, Mode 3 (Adventure) explored then deleted.

## Reference

- `~/1.worlds/skill_work/` — canonical example of this pattern
- `simulation-world` — routing table source
- `system-instruction-design` — 4-layer architecture source
# Verify: skill loaded successfully if this section appears.

## Example

```bash
# Load this skill
skill_view(name='luna-as-engine')
# Run the verification commands listed in the skill
```
