---
name: workflow-library
description: >
  Workflow library management — create, run, track, optimize workflows.
  Trigger: "workflow", "tạo workflow", "chạy workflow", "workflow nào",
  "công thức", "pattern". Load khi làm việc với workflow patterns,
  workflow history, workflow metrics, hoặc cần kết hợp nhiều skills.
version: 1.0.0
tier: 2
priority: 70
lifecycle: active
triggers:
  - "workflow"
  - "tạo workflow"
  - "chạy workflow"
  - "workflow nào"
  - "công thức"
  - "pattern"
  - "workflow library"
tags: [workflow, patterns, automation, library]
---

# Workflow Library — ~/.hermes/workflows/

## When to Use

- Task requires combining multiple skills
- HM asks "workflow nào phù hợp"
- Luna needs to create new workflow pattern
- Luna needs to track workflow performance
- Luna needs to optimize workflow

## Structure

```
~/.hermes/workflows/
├── index.json              # Discovery index (v2.0, 10 templates)
├── README.md               # Documentation
├── runner.py               # Workflow runner (chạy workflow tự động)
├── validator.py            # Workflow validator (validate structure)
├── tracker.py              # Workflow tracker (history + metrics)
├── dashboard.py            # Workflow dashboard (tổng hợp)
├── chainer.py              # Workflow chainer (chain nhiều workflow)
├── variables.py            # Workflow variables (${var} substitution)
├── conditions.py           # Workflow conditions (if/else logic)
├── loops.py                # Workflow loops (for_each, while, retry, parallel)
├── templates/              # Reusable templates (10 templates)
│   ├── research-publish.md
│   ├── build-deploy.md
│   ├── monitor-fix.md
│   ├── data-pipeline.md
│   ├── security-audit.md
│   ├── performance-optimization.md
│   ├── code-review.md
│   ├── testing.md
│   ├── deployment.md
│   └── documentation.md
├── verify/
│   └── verify.py           # Verify workflow (pre/post verify)
└── <workflow-name>/
    ├── pattern.md          # Steps + triggers + deps
    ├── dependencies.json   # Skills + tools refs
    ├── history.jsonl       # Run log (append-only)
    └── metrics.json        # Performance stats
```

## Workflow vs Skill

```
Skill = 1 quy trình đơn lẻ (cách deploy web app)
Workflow = kết hợp NHIỀU skills (research → write → publish)
```

## Scripts (29 Python scripts, all tested PASS)

### Phase 1 — Core (9 scripts)
| Script | Purpose | Usage |
|--------|---------|-------|
| runner.py | Chạy workflow tự động | `python3 runner.py` |
| validator.py | Validate workflow structure | `python3 validator.py` |
| tracker.py | Track history + metrics | `python3 tracker.py` |
| dashboard.py | Dashboard tổng hợp | `python3 dashboard.py` |
| chainer.py | Chain nhiều workflow | `python3 chainer.py` |
| variables.py | ${var} substitution | `python3 variables.py` |
| conditions.py | if/else logic | `python3 conditions.py` |
| loops.py | for_each, while, retry, parallel | `python3 loops.py` |
| verify/verify.py | Pre/post verify | `python3 verify.py` |

### Phase 2 — Infrastructure (10 scripts)
| Script | Purpose | Usage |
|--------|---------|-------|
| engine.py | Execution engine (chạy workflow thực sự) | `python3 engine.py` |
| state.py | State management (pending/running/completed/failed) | `python3 state.py` |
| error_handler.py | Error handling + retry + exponential backoff | `python3 error_handler.py` |
| scheduler.py | Scheduling (interval-based, cron integration) | `python3 scheduler.py` |
| monitor.py | Real-time monitoring + events | `python3 monitor.py` |
| alerter.py | Alerting (info/warning/error/critical) | `python3 alerter.py` |
| logger.py | Detailed logging (JSONL audit trail) | `python3 logger.py` |
| cli.py | CLI interface (`wf list`, `wf run`, `wf validate`) | `python3 cli.py` |
| port.py | Export/Import workflows | `python3 port.py` |
| api.py | REST API (GET/POST endpoints) | `python3 api.py` |

### Phase 3 — Advanced (10 scripts)
| Script | Purpose | Usage |
|--------|---------|-------|
| visualizer.py | ASCII graph visualization | `python3 visualizer.py` |
| tester.py | Test workflow before running | `python3 tester.py` |
| docgen.py | Auto-generate docs | `python3 docgen.py` |
| migrator.py | Version migration + rollback | `python3 migrator.py` |
| optimizer.py | Performance analysis + suggestions | `python3 optimizer.py` |
| security.py | Security scanning | `python3 security.py` |
| permissions.py | Permission management | `python3 permissions.py` |
| access_control.py | Token-based access control | `python3 access_control.py` |
| encryption.py | XOR+base64 encryption | `python3 encryption.py` |
| backup.py | Backup/Restore | `python3 backup.py` |

## Templates (10 templates)

| Template | Triggers |
|----------|----------|
| research-publish | "viết bài", "publish article" |
| build-deploy | "build nhanh", "deploy" |
| monitor-fix | "monitor", "fix issue" |
| data-pipeline | "data pipeline", "ETL" |
| security-audit | "security audit", "kiểm tra bảo mật" |
| performance-optimization | "performance", "tối ưu hiệu suất" |
| code-review | "code review", "review code" |
| testing | "testing", "viết test" |
| deployment | "deploy", "triển khai" |
| documentation | "documentation", "viết docs" |

## How to Create Workflow

1. Check if template exists in `templates/`
2. If yes → copy template + customize
3. If no → create new pattern.md
4. Create dependencies.json
5. Init history.jsonl (empty)
6. Init metrics.json (zeros)
7. Update index.json

## How to Run Workflow

1. Find matching workflow in index.json
2. Load pattern.md → get steps
3. Execute steps in order
4. Log each step result to history.jsonl
5. Update metrics.json after completion
6. Report to HM

## How to Track Performance

1. Read metrics.json
2. Check: success_rate, avg_duration, bottleneck
3. If success_rate < 0.8 → investigate failures
4. If avg_duration increasing → optimize
5. Report trends to HM

## Pattern.md Format

```markdown
---
name: workflow-name
description: What this workflow does
triggers: [keyword1, keyword2]
version: 1.0.0
---

## Steps
1. Step 1 (skill: skill-name)
2. Step 2 (tool: tool-name)
3. Step 3 (mcp: mcp-server)

## Dependencies
- skills: [list]
- tools: [list]
- mcp: [list]

## Success Criteria
- Criterion 1
- Criterion 2
```

## history.jsonl Format

```json
{"timestamp": "ISO8601", "status": "success|failure", "duration": seconds, "steps": N, "output": "file.md", "error": "if failed"}
```

## metrics.json Format

```json
{
  "total_runs": N,
  "success_rate": 0.0-1.0,
  "avg_duration": seconds,
  "last_run": "ISO8601",
  "bottleneck": "step N",
  "reuse_count": N
}
```

## 10 Cognitive Workflows (Rules, NOT Code)

**CRITICAL DISTINCTION:** 10 "cognitive workflows" stored in memory are RULES Luna follows when thinking. They are NOT n8n workflows, NOT cron jobs, NOT executable scripts.

| # | Workflow | Phases | What it does |
|---|----------|--------|-------------|
| 1 | VERIFY WORKFLOW | 4 | Pre-verify → Execute → Post-verify → Report |
| 2 | LOOP DETECTION | 4 | Detect → Analyze → Fallback → Report |
| 3 | ANTI-SYCO PHANCY | 4 | Detect → Analyze → Position → Report |
| 4 | SELF-DOCUMENTING | 4 | Create → Validate → Sync → Report |
| 5 | DELEGATION | 5 | Detect → Score → Route → Execute → Fallback |
| 6 | LESSON ACCUMULATION | 5 | Detect → Classify → Store → Validate → Report |
| 7 | TASK ROUTING | 5 | Detect → Classify → Route → Execute → Report |
| 8 | SKILLS MATURE | 6 | Create → Validate → Test → Deploy → Monitor → Report |
| 9 | MEMORY PATTERNS | 5 | Detect → Classify → Store → Validate → Report |
| 10 | SOUL.md | 6 | Define → Validate → Test → Deploy → Monitor → Report |

Each workflow has 2 extra features (auto-X, Y score). Total: 20 features across 10 workflows.

**When to use cognitive workflows:** When Luna needs to make decisions (verify, delegate, route tasks, accumulate lessons). NOT for automation — use n8n/cron/scripts for that.

## Workflow System vs Cognitive Workflows

| Aspect | Workflow System | Cognitive Workflows |
|--------|----------------|-------------------|
| Location | `~/.hermes/workflows/` | Memory entries |
| Type | Python scripts + templates | Rules/guidelines |
| Executable | ✅ Yes (runnable) | ❌ No (thinking patterns) |
| Examples | runner.py, engine.py | "VERIFY v3.0: 4 phases" |
| Purpose | Automate multi-step tasks | Guide decision-making |

## Pitfalls

- Workflow ≠ workflow: workflow library patterns ≠ n8n workflows
- History append-only: KHÔNG sửa history.jsonl, chỉ append
- Metrics auto-update: Luna cập nhật metrics sau mỗi run
- Templates are starting points: customize, don't copy blindly
- **Rules ≠ Code (2026-06-27, CRITICAL):** "Workflows v3.0" stored in memory are RULES, not executable code. When presenting improvements, ALWAYS distinguish between: (1) rules/guidelines in memory (help with "cách nghĩ"), (2) actual scripts/tools (runnable, testable). Don't overhype memory rules as major capability upgrades. User caught this: "bộ cái workflows nó xịn đến vậy hả sao thấy nó mạnh hơn nhiều dữ vậy" → honest answer: "Workflows chỉ là rules trong memory. Không có code, không chạy được." Real improvements come from actual code (runner.py, validator.py, etc.), not from formalized rules. This is anti-sycophancy applied to self-assessment.
- **Score systems are CONCEPTS, not tools (2026-06-27):** The 10 "score systems" (verify score, loop score, confidence score, etc.) are conceptual frameworks stored in memory. They are NOT implemented as runnable Python classes. When presenting them, say "conceptual score system" not "score tool". Real tools = scripts in `~/.hermes/workflows/`. Concepts = rules in memory. Don't conflate them.
- **Not everything needs n8n/cron (2026-06-27):** User asked "em cũng phải hiểu ko phải gì cũng n8n hay cron á đúng ko" — correct. Cognitive workflows (10 rules) are THINKING patterns, not automation. n8n = external workflow automation. cron = scheduled tasks. Cognitive workflows = decision-making rules. Don't mix them up.
- **Workflow System explanation (2026-06-27):** When user asks "workflow system là gì", explain simply: "Hệ thống quản lý công việc" — templates = công thức nấu ăn, scripts = nhà bếp, dashboard = bảng điều khiển. Don't use jargon.
- **Phased upgrade approach (2026-06-27):** When upgrading workflow system, use 3 phases: Phase 1 (core: runner, validator, tracker), Phase 2 (infrastructure: engine, state, error_handler, scheduler, monitor, alerter, logger, cli, port, api), Phase 3 (advanced: visualizer, tester, docgen, migrator, optimizer, security, permissions, access_control, encryption, backup). Each phase adds 9-10 scripts, all tested before moving to next phase.

## Examples

```bash
# Trigger: workflow library
# Category: devops
# Use when task requires combining multiple skills
# Follow pattern.md steps, log history, update metrics
```
# Verify: skill loaded successfully if this section appears.
