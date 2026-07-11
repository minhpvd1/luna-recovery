---
description: Author SKILL.md files — frontmatter spec, progressive disclosure, trigger
  optimization, eval-driven iteration, and skill creation workflow. Use when creating
  new skills, improving existing skills, or learning skill authoring best practices.
  Triggers on 'create skill', 'write SKILL.md', 'skill authoring', 'new skill', 'skill
  template'.
lifecycle: active
name: hermes-agent-skill-authoring
priority: 50
tier: 3
---


author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:

# Authoring Hermes-Agent Skills (in-repo)

## Overview

There are two places a SKILL.md can live:

1. **User-local:** `~/.hermes/skills/<maybe-category>/<name>/SKILL.md` — personal, not shared. Created via `skill_manage(action='create')`.
2. **In-repo (this skill is about this case):** `/home/bb/hermes-agent/skills/<category>/<name>/SKILL.md` — committed, shipped with the package. Use `write_file` + `git add`. `skill_manage(action='create')` does NOT target this tree.

## When to Use


## Required Frontmatter

Source of truth: `tools/skill_manager_tool.py::_validate_frontmatter`. Hard requirements:


Peer-matched shape used by every skill under `skills/software-development/`:

```yaml
name: my-skill-name               # lowercase, hyphens, ≤64 chars (MAX_NAME_LENGTH)
description: Use when <trigger>. <one-line behavior>.
version: 1.0.0
author: Hermes Agent
license: MIT
metadata:
  hermes:
    tags: [short, descriptive, tags]
    related_skills: [other-skill, another-skill]
---
```

`version` / `author` / `license` / `metadata` are NOT enforced by the validator, but every peer has them — omit and your skill sticks out.

## Size Limits

- Description: ≤ 1024 chars (enforced).
- Full SKILL.md: ≤ 100,000 chars (enforced as `MAX_SKILL_CONTENT_CHARS`, ~36k tokens).
- Peer skills in `software-development/` sit at **8-14k chars**. Aim for that range. If you're pushing past 20k, split into `references/*.md` and reference them from SKILL.md.

## Progressive Disclosure (Official Spec — agentskills.io)

The Agent Skills specification defines 3-tier progressive disclosure. Luna skills SHOULD follow this pattern:

| Tier | Content | Tokens | Khi load |
|:---|:---|:---|:---|
| **L1 Metadata** | `name` + `description` trong frontmatter | ~100/skill | Startup — ALL skills |
| **L2 Instructions** | Body SKILL.md | <5,000 | Khi skill được activate |
| **L3 Resources** | `references/`, `assets/`, `scripts/` | varies | On-demand theo instruction trong SKILL.md |

**Impact**: 223 skills × 100 tokens L1 = ~22K tokens baseline (vs load ALL upfront = hàng trăm ngàn tokens). **~90% reduction.**

**Thực hành**:
- Giữ SKILL.md body gọn (<500 lines, <5000 tokens)
- Chi tiết → `references/sections/*.md`
- Trong SKILL.md, chỉ dẫn rõ "đọc `references/X.md` khi cần Y" — agent tự load on-demand

## Optimizing Description for Triggering

Description là **cơ chế duy nhất** agent dùng để quyết định có load skill hay ko.

**Nguyên tắc**:
- Dùng câu mệnh lệnh: "Use this skill when..." > "This skill does..."
- Focus vào user intent, ko phải implementation
- "Err on the side of being pushy" — liệt kê rõ contexts, kể cả khi user ko mention domain directly
- Ngắn: vài câu đến 1 đoạn. Hard limit: 1024 chars.

**Trigger Eval Loop** (khi tạo skill mới quan trọng):
1. Viết 20 eval queries (8-10 should-trigger + 8-10 should-not-trigger)
2. Chạy 3x/query → tính trigger rate
3. Threshold 0.5: should-trigger pass nếu rate > 0.5, should-not pass nếu rate < 0.5
4. Train/validation split 60/40 chống overfitting
5. Iterate: narrow → broaden, broad → narrow, tối đa 5 rounds

**Should-not-trigger = near-misses** (shares keywords nhưng task khác). "Write fibonacci" ko test được gì — quá dễ.

## Best Practices (agentskills.io, verified 2026-06)

1. **Start from real expertise** — extract từ hands-on task, ko generate từ thin air. Nguồn tốt: runbooks, code review comments, issue trackers, version control history.
2. **Refine with real execution** — chạy thật → đọc execution traces (ko chỉ final output) → sửa → chạy lại.
3. **Calibrate control** — match specificity to fragility. Flexible tasks → explain WHY. Fragile tasks → exact sequence.
4. **Provide defaults, not menus** — chọn 1 default, mention alternatives briefly. Ko liệt kê 5 options equally.
5. **Favor procedures over declarations** — dạy CÁCH LÀM (generalizable approach), ko chỉ KẾT QUẢ cho 1 instance.
6. **Gotchas sections = highest-value content** — corrections agent sẽ sai nếu ko được told. "The `users` table uses soft deletes" > generic "handle errors".
7. **Success Criteria = task-specific, measurable** — "did this agent succeed or fail?" phải trả lời được không mơ hồ. Nếu mơ hồ → task quá rộng, cần narrow. Nguồn: AgentPatterns.ai (Gartner: 40% enterprise apps sẽ có task-specific agents cuối 2026).
8. **Lessons Learned = domain knowledge moat** — mỗi lần dùng skill → thêm pitfall/lesson mới. "You don't replicate it. You accumulate it." (Jesse Anglen). Skill tích lũy 100 lessons > skill mới viết từ đầu.
9. **Templates for output format** — pattern-match against concrete structures > describe format in prose.

## Peer-Matched Structure

Every in-repo skill follows roughly:

```
# <Title>

## Overview
One or two paragraphs: what and why.

## When to Use
- Bulleted triggers
- "Don't use for:" counter-triggers

## Success Criteria
- [ ] Measurable conditions cho skill này

## <Topic sections specific to the skill>

## Common Pitfalls

1. **GitHub search query too long → 0 results.** `mcp_github_search_repositories` fails silently (returns 0) when query has >4-5 words. Fix: use 2-3 word queries (`vertical agent framework`, `domain specific model`), NOT full sentences (`narrow AI specialized agent framework stars:>500`).
2. **Patch creates duplicate content when old_string matches multiple locations.** After patching, always verify with `read_file` around the patched area. If duplicate found → patch again with more context to disambiguate, or use the unique surrounding lines.

## Lessons Learned (tích lũy qua mỗi lần dùng)
[YYYY-MM-DD] Context → Lesson → Impact

## Verification Checklist
- [ ] Checkbox list of post-action verifications

## One-Shot Recipes (optional)
Named scenarios → concrete command sequences.
```

Not every section is mandatory, but `Overview` + `When to Use` + actionable body + pitfalls are the minimum for the skill to feel like a peer.

## Directory Placement

```
skills/<category>/<skill-name>/SKILL.md
```

Categories currently in repo (confirm with `ls skills/`): `autonomous-ai-agents`, `creative`, `data-science`, `devops`, `dogfood`, `email`, `gaming`, `github`, `leisure`, `mcp`, `media`, `mlops/*`, `note-taking`, `productivity`, `red-teaming`, `research`, `smart-home`, `social-media`, `software-development`.

Pick the closest existing category. Don't invent new top-level categories casually.

## Workflow

1. **Survey peers** in the target category:
   ```
   ls skills/<category>/
   ```
   Read 2-3 peer SKILL.md files to match tone and structure.
2. **Check validator constraints** in `tools/skill_manager_tool.py` if unsure.
3. **Draft** with `write_file` to `skills/<category>/<name>/SKILL.md`.
4. **Validate locally**:
   ```python
   import yaml, re, pathlib
   content = pathlib.Path("skills/<category>/<name>/SKILL.md").read_text()
   assert content.startswith("---")
   m = re.search(r'\n---\s*\n', content[3:])
   fm = yaml.safe_load(content[3:m.start()+3])
   assert "name" in fm and "description" in fm
   assert len(fm["description"]) <= 1024
   assert len(content) <= 100_000
   ```
5. **Git add + commit** on the active branch.
6. **Note:** the CURRENT session's skill loader is cached — `skill_view` / `skills_list` will not see the new skill until a new session. This is expected, not a bug.

## Cross-Referencing Other Skills

`metadata.hermes.related_skills` unions both trees (`skills/` in-repo and `~/.hermes/skills/`) at load time. You CAN reference a user-local skill from an in-repo skill, but it won't resolve for other users who clone the repo fresh. Prefer referencing only in-repo skills from in-repo skills. If a frequently-referenced skill lives only in `~/.hermes/skills/`, consider promoting it to the repo.

## Editing Existing In-Repo Skills

- **Small fix (typo, added pitfall, tightened trigger):** `skill_manage(action='patch', name=..., old_string=..., new_string=...)` works fine on in-repo skills.
- **Major rewrite:** `write_file` the whole SKILL.md. `skill_manage(action='edit')` also works but requires supplying the full new content.
- **Adding supporting files:** `write_file` to `skills/<category>/<name>/references/<file>.md`, `templates/<file>`, or `scripts/<file>`. `skill_manage(action='write_file')` also works and enforces the references/templates/scripts/assets subdir allowlist.
- **Always commit** the edit — in-repo skills are source, not runtime state.

## Skill Size Management

Khi SKILL.md quá lớn (>200 lines) → truncation errors khi generate:
- Chia thành main SKILL.md (gọn, ~100 lines) + section files trong references/
- Main SKILL.md chứa: frontmatter, overview, pipeline summary, section index, rules
- Chi tiết từng section → `references/sections/01-xxx.md`, `02-xxx.md`...
- Main file reference sang sections bằng `@references/sections/`

Pattern chia file:
```
skill-name/
  SKILL.md              # gọn ~100 lines, index + rules
  references/
    sections/           # chi tiết từng phase/section
    rules/              # rules được reference
    templates/          # output templates
    examples/           # ví dụ cụ thể
```

Lợi ích: skill_view() load nhanh, không bị truncate, dễ update từng phần.

## Meta-Skill Orchestrator Pattern (2026-06-22)

Khi 1 domain có nhiều supporting skills (5+ skills liên quan) → tạo 1 **meta-skill** = entry point duy nhất cho domain đó. Meta-skill orchestrate workflow, KHÔNG chứa logic riêng.

**Đã verify với:** `book-factory` (entry point cho toàn bộ công xưởng sản xuất sách, orchestrate 7 supporting skills).

### 3 Architectures (so sánh)

| | A. Full Embed | B. Orchestrator ⭐ | C. Hub |
|:--|:--|:--|:--|
| **Mô tả** | Embed full content của tất cả supporting skills | Chỉ chứa workflow + reference list | Symlink/copy supporting skills vào folder con |
| **Size** | 50-80KB (duplicate) | 5-10KB (workflow only) | Trung bình |
| **Maintain** | Drift ngay (sửa 1 → phải sửa tất cả) | 1 chỗ, supporting skills độc lập | Symlink dễ gãy |
| **Context** | Tốn token (~80KB load) | Nhẹ (~5KB load) | Tùy số skills |
| **Pattern** | Khác Hermes convention | ✅ Đúng pattern | Khác convention |

**Recommendation:** Chọn B (Orchestrator) cho 99% cases.

### Structure của Meta-Skill (Option B)

```yaml
# Frontmatter
name: <domain>-orchestrator      # hoặc tên domain trực tiếp
description: >
  📚 <Domain> — Meta-skill (entry point) cho <description>.
  Orchestrate workflow N bước: skill1 → skill2 → ... → skillN.
  KHÔNG chứa logic riêng — chỉ orchestrate các supporting skills đã có sẵn.
  Triggers: '<domain trigger 1>', '<domain trigger 2>'.
version: 1.0.0
tier: 1
priority: 95
pinned: true
related_skills: [skill1, skill2, ..., skillN]
```

```markdown
# <Domain> — Meta-Skill

> Entry point duy nhất cho <domain>. Meta-skill (orchestrator),
> KHÔNG chứa logic riêng — chỉ chỉ dẫn load supporting skills theo workflow.

## Workflow N bước

| Bước | Skill cần load | Mục đích | Output |
|:----:|:---------------|:---------|:-------|
| 1 | `skill_view(name='X')` | ... | ... |
| 2 | `skill_view(name='Y')` | ... | ... |
| ... |

## Cách hoạt động

User: "<domain trigger>"
   ↓
System match trigger → load <meta-skill>/SKILL.md (~5KB)
   ↓
SKILL.md nói: "Bước 1: load X"
   ↓
Em chạy skill_view(name='X') → load full skill
   ↓
... tiếp tục workflow ...

## Supporting Skills (KHÔNG thuộc meta-skill này)

| Skill | Domain | Vai trò |
|:------|:-------|:--------|
| X | ... | ... |

## Optional Skills (load khi cần)

| Skill | Khi nào load |
|:------|:-------------|
| Y | Khi <case đặc biệt> |
```

### Khi nào tạo Meta-Skill

**Tạo meta-skill khi:**
- 1 domain có ≥5 supporting skills liên quan
- Có workflow N bước rõ ràng (research → plan → build → verify...)
- User trigger 1 keyword → cần load nhiều skills
- Tái sử dụng pattern: "Tôi muốn làm X" → workflow cố định

**KHÔNG tạo meta-skill khi:**
- Chỉ 1-2 supporting skills → không cần orchestration layer
- Workflow thay đổi liên tục theo task → rigid quá sẽ fail
- Domain quá nhỏ → overkill

### Reference Implementation

`book-factory` (v1.1.1, 2026-06-22) là reference implementation hoàn chỉnh:
- 7 supporting skills trong related_skills
- Workflow 7 bước rõ ràng (brainstorm → book-planning → research → design → render → edit → simulate)
- Output: `.md` → `.docx` → `.pdf`
- Multi-volume support (bộ sách nhiều tập)
- Time estimates, quality gates, troubleshooting sections

Xem: `~/.hermes/skills/productivity/book-factory/SKILL.md`

### Pitfalls

1. **Full-embed (Option A) temptation** — Tưởng an toàn vì "tất cả trong 1 file". Thực tế: 80KB tokens wasted, drift ngay khi sửa supporting skill.
2. **Hub (Option C) over-engineering** — Symlink phức tạp, dễ gãy, không tương thích với skill loader convention.
3. **Meta-skill với workflow quá cứng** — Workflow phải flexible, supporting skill có thể skip được nếu user đã có output.
5. **KHÔNG re-implement supporting skill logic** — Nếu thấy đang copy logic từ skill khác vào meta-skill → STOP, link reference thay vì copy.
6. **Quên pin=true** — Meta-skill tier 1 nên pin=true để curator không xóa nhầm.

## Tier 1 Promotion Criteria (NEW 2026-06-23)

Khi nào promote 1 skill từ Tier 2/3 → Tier 1 (meta-skill)? Verified qua academy-factory v2.0.0 → v3.0.0 promotion ngày 2026-06-23.

### 4 Criteria (ALL phải match)

| # | Criterion | Verify | Example (academy-factory) |
|---|---|---|---|
| 1 | **Critical for workflow** | User mention keyword → skill auto-load | "academy-factory", "meta-factory", "tạo factory" → load |
| 2 | **Orchestrates other skills** | Related skills >= 3 (Tier 2/3) | book-factory + 3, learning-factory + 3 = 7 child skills |
| 3 | **Has CLI tools hoặc automation** | Tools ở `bin/` hoặc `_lib/tools/` | `create-factory.py` + `list-factories.py` |
| 4 | **Domain-level (không task-level)** | "Tôi muốn X" thuộc domain lớn | "tôi muốn sản xuất sách" → book-factory, "tôi muốn học" → learning-factory |

### Frontmatter Template cho Tier 1

```yaml
---
name: <domain>-orchestrator
description: >
  📚 <Domain> — Tier 1 Meta-Skill (entry point) cho <scope>.
  Orchestrate N-step workflow. Coordinates K child skills.
  Triggers: '<trigger1>', '<trigger2>', '<trigger3>'.
version: 1.0.0
tier: 1            # ← PROMOTED to Tier 1
priority: 95      # ← HIGH (Tier 2 = 70, Tier 1 = 95)
pinned: true      # ← REQUIRED cho Tier 1 (curator protection)
lifecycle: active
tags: [domain, meta-skill, orchestrator, 2026-MM-DD]
---
```

### Pitfall: KHÔNG promote quá sớm

Nếu skill chỉ orchestrate 1-2 skills → KHÔNG cần Tier 1. Tier 2 đủ.
Nếu skill không có CLI tools → KHÔNG nên Tier 1 (không auto-orchestrate được).
Nếu skill domain quá nhỏ → KHÔNG nên Tier 1 (over-engineering).

### Migration Workflow (Tier 2 → Tier 1)

1. Verify 4 criteria ✓
2. Update frontmatter: `tier: 1`, `priority: 95`, `pinned: true`, `tags += meta-skill`
3. Add "Meta-Orchestrator" section to SKILL.md body (5-phase pipeline, CLIs, related skills)
4. Update related skills to reference new parent (add `parent: <meta-skill>` to their frontmatter)
5. Update cosmic Tổ(街道) (bump version, note skill_tier)
6. Update ROUTING.md (add keyword row)
7. Update memory (skill count + Tier 1 count)
8. Snapshot baseline
9. Verify: 9Router UP + skills load correctly

**Time**: ~20 phút
**Verified**: academy-factory v2.0.0 → v3.0.0 (2026-06-23)

## Self-Evolution Patterns (2026)

Xem chi tiết + sources: `references/skill-authoring-research-2026-06.md`

- **Skill Factory** (Google ADK): meta-skill tạo skill mới at runtime → agent tự mở rộng
- **EvoSkill** (sentient-agi): synthesize skills từ failed trajectories
- **MUSE-Autoskill**: lifecycle creation→memory→management→evaluation→refinement
- **OpenSpace** (HKUDS): 46% fewer tokens + experience sharing across agents

## Common Pitfalls

1. **Using `skill_manage(action='create')` for an in-repo skill.** It writes to `~/.hermes/skills/`, not the repo tree. Use `write_file` for in-repo creation.
2. **SKILL.md quá lớn (>10KB)** → bị truncate khi viết qua execute_code. Fix: chia thành main SKILL.md gọn (<5KB) + `references/sections/01-xxx.md` riêng lẻ. Viết từng file bằng `write_file` riêng, KHÔNG gộp vào 1 execute_code call.
3. **Subagent delegate_task cũng bị truncate** nếu skill content quá lớn → viết trực tiếp từ parent context thay vì delegate.
4. **Path có space** (vd `/run/media/user/New Volume/`) → dùng `terminal(command=f"cat '{path}'")`  thay vì `read_file()`.

Pattern tốt cho skill lớn:
```
skill/
├── SKILL.md              # gọn, chỉ pipeline + rules + @references list
└── references/
    ├── sections/
    │   ├── 01-overview.md
    │   ├── 02-users.md
    │   └── ...           # mỗi file < 2KB
    ├── rules/
    └── templates/
```

2. **Leading whitespace before `---`.** The validator checks `content.startswith("---")`; any leading blank line or BOM fails validation.

3. **Description too generic.** Peer descriptions start with "Use when ..." and describe the *trigger class*, not the one task. "Use when debugging X" > "Debug X".

4. **Forgetting the author/license/metadata block.** Not validator-enforced, but every peer has it; omitting makes the skill look half-finished.

5. **Writing a skill that duplicates a peer.** Before creating, `ls skills/<category>/` and open 2-3 peers. Prefer extending an existing skill to creating a narrow sibling.

6. **Expecting the current session to see the new skill.** It won't. The skill loader is initialized at session start. Verify in a fresh session or via `skill_view` using the exact path.

7. **Linking to skills that don't exist in-repo.** `related_skills: [some-user-local-skill]` works for you but breaks for other clones. Prefer only in-repo links.

9. **`skill_manage` can't find skills in subdirectories.** When `skill_manage(action='patch', name='ideation')` fails with "Skill not found", the skill may be at a non-standard path (e.g., `creative/creative-ideation/SKILL.md`). Fix: use `patch` directly on the file path instead of `skill_manage`.
10. **`patch()` finds duplicate matches when content appears multiple times.** When using `patch(mode='replace')`, if `old_string` matches 2+ locations → error "Found N matches". Fix: add more surrounding context to make match unique, or use `replace_all=true` intentionally. Đã xảy ra 2026-06-07: template section duplicated because same text appeared in code block AND outside code block. Solution: include surrounding lines for uniqueness.

9. **Batch description fix regex needs multiple patterns.** When batch-fixing descriptions with `execute_code`, YAML descriptions come in 3 formats: quoted (`"desc"`), unquoted (`desc`), and multi-line (`>\n  desc`). Use sequential pattern matching: try quoted first, then unquoted, then multi-line. (Verified 2026-06-04: 148 skills fixed with this approach.)
10. **GitHub search query too long → 0 results.** `mcp_github_search_repositories` fails silently (returns 0) when query has >4-5 words. Fix: use 2-3 word queries (`vertical agent framework`, `domain specific model`), NOT full sentences (`narrow AI specialized agent framework stars:>500`).
11. **Patch creates duplicate content when old_string matches multiple locations.** After patching, always verify with `read_file` around the patched area. If duplicate found → patch again with more surrounding context to disambiguate, or use the unique surrounding lines.
12. **Cross-ref regex must allow digits at start.** Skill names like `9router`, `9router-chat`, `9router-stt` start with digits. Regex `^[a-z][a-z0-9_-]+$` MISSES them. Use `^[a-z0-9][a-z0-9_-]+$` instead. Verified 2026-06-08: 4 skills missed without this fix.
13. **Cross-ref bidirectionality required.** If skill A references skill B in Cross-References, then skill B MUST also reference skill A. When batch-adding cross-refs, always do a bidirectional pass: scan all skills, find A→B where B lacks A, add A to B's cross-refs. Verified 2026-06-08: 580/580 bidirectional after fix.
15. **Registry skill install: maxdepth matters for nested categories.** Skills at `mlops/research/dspy/SKILL.md` are depth 4. `find ~/.hermes/skills -maxdepth 3 -name 'SKILL.md'` MISSES them. Use `-maxdepth 4` or unlimited for accurate counts. Verified 2026-06-24: 251 (maxdepth 3) vs 313 (maxdepth 4).

16. **Registry skill install: check for duplicates before copy.** Copying from registry to local can create duplicates if skill already exists at a different path. Always check: `find ~/.hermes/skills -maxdepth 4 -name 'SKILL.md' -path '*skillname*'` before copying. Verified 2026-06-24: llama-cpp and dspy both duplicated when copied to root AND categorized path.

17. **Removing duplicates: verify BOTH copies before deleting.** Check both copies are identical (`diff`). If different versions (e.g., mcp/9router v1.1.1 vs devops/9router v2.0.0), keep the newer. Don't blindly `rm -rf` — check `head -10 | grep version` first.

14. **Cross-ref extraction must stop at next section.** When parsing cross-refs from SKILL.md, stop reading when hitting `## ` (next section header). Otherwise pitfalls content like "- Verify trước khi apply" gets extracted as a cross-ref "Verify". Pattern: read lines after "
## Examples

```bash
# Trigger: skill_view(name='hermes-agent-skill-authoring')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References", stop at next `##`.

## Verification Checklist

- [ ] File is at `skills/<category>/<name>/SKILL.md` (not in `~/.hermes/skills/`)
- [ ] Frontmatter starts at byte 0 with `---`, closes with `\n---\n`
- [ ] `name`, `description`, `version`, `author`, `license`, `metadata.hermes.{tags, related_skills}` all present
- [ ] Name ≤ 64 chars, lowercase + hyphens
- [ ] Description ≤ 1024 chars and starts with "Use when ..."
- [ ] Total file ≤ 100,000 chars (aim for 8-15k)
- [ ] Structure: `# Title` → `## Overview` → `## When to Use` → body → `## Common Pitfalls` → `## Verification Checklist`
- [ ] `related_skills` references resolve in-repo (or are explicitly OK to be user-local)
- [ ] `git add skills/<category>/<name>/ && git commit` completed on the intended branch

## References (Research 04/06/2026)

- @references/progressive-disclosure.md — 3-tier loading pattern (agentskills.io 19.8k⭐)
- @references/description-optimization.md — Trigger accuracy guide (agentskills.io)
- @references/batch-description-fix.md — Batch fix 100+ skills with execute_code (verified 148 skills)
- @references/skill-creation-workflow.md — 6-step process (EvoSkill + agentskills.io)
- @references/skill-evaluation.md — Dual grading: deterministic + LLM rubric (philschmid.de, mgechev.com)
- @references/skill-security.md — 4-tier trust model, allowed-tools, permission manifest (arxiv 2602.12430)
- @references/composite-skills-evolution.md — Composite skills, AutoSkill self-evolution (arxiv 2603.01145)
- @references/modular-skill-design.md — Chia skill lớn thành files nhỏ
- @references/description-audit-pattern.md — Batch audit & fix descriptions (148 skills/session)

## Quick Reference — Skill Creation

1. **Init**: `python3 ~/.hermes/erza/tools/luna-skill-init.py <name> --template <type>`
2. **Description FIRST**: Viết trigger description trước (xem description-optimization.md)
3. **Body**: <500 lines, chỉ thêm cái agent chưa biết
4. **Gotchas**: Corrections agent sẽ sai nếu ko được told
5. **Success Criteria**: Measurable conditions — "did it succeed or fail?" không mơ hồ
6. **Lessons Learned**: Format `[YYYY-MM-DD] Context → Lesson → Impact`, tích lũy qua mỗi lần dùng
7. **References**: Chi tiết → files riêng, chỉ dẫn rõ khi nào load
8. **Validate**: name ≤64, desc ≤1024, body <5000 tokens
9. **Eval**: `python3 ~/.hermes/erza/tools/luna-skill-eval.py <name> --init` → edit evals.json → `--report`
10. **Security**: `python3 ~/.hermes/erza/tools/luna-skill-security.py <name>` — 4-tier trust scan



## Skill System Audit

5-phase pipeline for comprehensive skill library health (archive cleanup → triggers → cross-refs → pitfalls → simulation). Verified on 269 skills, 1371 scenarios, 100% pass.

Chi tiết: `references/skill-system-audit-pipeline.md`

## Cross-References

- agentic-engineering
- orchestration
- systematic-debugging

- skill-scout

## Pitfalls

- Verify file state trước khi edit (read-first pattern)
- Test changes trước khi commit
- Kiểm tra dependencies trước khi upgrade

## Pitfalls



## Cross-References

- hermes-agent — Hermes configuration and features
- hermes-evolve — auto-evolve skills using DSPy
- skill-health — skill portfolio health dashboard

## Integration

- Works with other skills in the same category
- Can be chained with related workflows
