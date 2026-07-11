---

## When to Use

- priority: 50
name: agent-os-design
description: "Design and build AI Agent Operating Systems — architecture, components, dashboard, database, API. Research-backed patterns from Fusio, Mission Control, SapienX, Mnemosyne, and 15+ projects. Triggers on agent OS, agent operating system."

version: 1.0.1
tier: 3
priority: 50
lifecycle: active
tags: [agent-os, architecture, dashboard, nextjs, sqlite, ai-agents, mission-control]
pinned: false---

# 🏗️ Agent OS Design

> "Agent OS = lớp điều hành NGƯỜI DÙNG ngồi trên tất cả các AI agent bên dưới."

## When to use

- Designing an operating system for AI agents
- Building a dashboard/mission control for multi-agent systems
- Architecture decisions for agent infrastructure
- Comparing Agent OS approaches (research-backed)

## When NOT to use

- ❌ Building a single agent (use Hermes/Claude Code directly)
- ❌ Simple chatbot (no OS needed)
- ❌ Task already has established framework (use existing)

## Core Architecture: 5 Layers

```
L5: OBSERVABILITY  — Dashboard, Analytics, Cost, Health, Audit
L4: ORCHESTRATION  — Multi-agent missions, Task board, Quality gates, Cron
L3: MEMORY         — 3-tier (working/buffer/long-term), Knowledge graph, Decay
L2: AGENTS         — Registry, Tools, Skills, MCP, Capability grants, Model routing
L1: FOUNDATION     — Next.js, SQLite, Auth, File system, WebSocket/SSE
```

**Dependency chain:** Each layer depends on layer below. Skip 1 → layers above collapse.

## Minimal vs Full (CRITICAL — over-engineering trap)

```
MINIMAL (7 pages):   Home, Chat, Agents, Memory, Skills, Cron, Config
FULL (12 pages):     + Tasks, Files, Stats, Security, MCP, Setup Wizard

RULE: Start MINIMAL. Add pages only when user DEMONSTRATES need.
User feedback: "nhiều tính năng không cần thiết" = ALWAYS over-estimate features needed.
```

**Feature cutting pattern:**
1. List ALL features
2. For each: "Is this NEEDED for v1, or NICE-TO-HAVE?"
3. Cut 40-50% → v1
4. Rest → v2 backlog

## Database Schema (Minimal — 7 tables)

```sql
agents       -- id, name, type, model, status, config, created_at, last_active
sessions     -- id, agent_id→agents, title, messages, tokens, cost, created_at
memories     -- id, tier, title, content, score, use_count, last_used, hash(dedup)
skills       -- id, name, category, path, tier, tools, last_loaded, load_count
cron_jobs    -- id, name, schedule, prompt, agent_id→agents, enabled, last_run, next_run
activities   -- id, type, action, details, created_at (auto-prune 90d)
config       -- key, value, updated_at
```

**Pitfalls:**
- SQLite WAL mode for concurrent reads. OK for 1-user. PostgreSQL for multi-user.
- FTS5 for memory search (not raw LIKE queries)
- Dedup via content hash (SHA-256)
- All timestamps UTC + server time

## Tech Stack (Recommended)

```
Frontend: Next.js 16 + React 19 + TypeScript + Tailwind + shadcn/ui
Backend:  Next.js API Routes (REST) + SSE (realtime)
Database: SQLite + better-sqlite3 (WAL mode)
Auth:     NextAuth.js (Google/GitHub) + RBAC
State:    Zustand
Charts:   Recharts
```

**Why NOT microservices for v1:**
- Single Next.js app = simpler deploy, simpler debug
- SQLite = no external DB dependency
- Single `pnpm start` to run everything

## UI Design with Google Stitch

When building dashboard UI, use external generation tools:
1. Open https://stitch.withgoogle.com/
2. Paste detailed prompt (see references/stitch-workflow.md)
3. Generate → export → integrate into Next.js

**Prompt structure for Stitch:**
- Design system (colors, fonts, spacing)
- Layout (sidebar + main + optional right panel)
- Per-page specs (components, data, interactions)
- Dark theme mandatory (agent dashboards = dark)

## Simulation Pattern (4 rounds)

```
Round 1: Design validation (30 scenarios across 6 categories)
Round 2: Fix warnings + re-validate
Round 3: Adversarial attack (25 scenarios — conflict, scalability, security, edge cases)
Round 4: Extreme stress (20 scenarios — disaster recovery, concurrency, performance)
Target: 80/80+ PASS = 100%
```

Categories: Architecture, Database, API Routes, UI/UX, Integration, Security

## Research Sources (2026-06)

Top GitHub repos:
- rivet-dev/agent-os (2.9k⭐) — WASM+V8, 6ms coldstart
- Fusio — Next.js 15, SQLite, multi-agent missions
- Mission Control (builderz-labs) — 32 panels, quality gates
- SapienX AgentOS — OpenClaw mission control
- AIOS (mikecutillo) — Mac Mini, 16+ modules, multi-provider routing

Top patterns:
- Goldie Mission Stack: Intelligence + Execution + Research + Self
- 5-layer orchestration (amux): Runtime → Isolation → Communication → Coordination → Observability
- Agent-as-YAML (dullfig/AgentOS) — structural security

## Dashboard Implementation (from agentic-os-dashboard)

When building the dashboard component of an Agent OS, follow these patterns:

### Core Principle
**Agent OS ≠ Dashboard.** A dashboard SHOWS data. An Agent OS lets you ACT on data.
Must have at least 2 of these 4 layers:
1. 🤖 Chat — Talk to the agent directly
2. ⚡ Actions — Trigger skills/tasks from UI
3. 📋 Kanban — Task management board
4. 🔄 Workflows — Trigger cron/n8n/scripts

### Tech Stack for Dashboard
```
Frontend: Next.js 15+ (App Router) + Tailwind 4 + React 19
Backend:  API routes (serverless functions)
Data:     READ-ONLY from existing infrastructure (state.db, kanban.db, etc.)
Chat:     Hermes API at http://127.0.0.1:8642/v1/chat/completions (OpenAI-compatible)
Actions:  POST to Hermes API with skill-specific prompts
```

### SQLite Reader — Use sql.js (NOT better-sqlite3)
`better-sqlite3` needs native compilation — fails if Node version mismatch.
Use `sql.js` (pure WASM, no native deps):

```typescript
const initSqlJs = require("sql.js");
const db = new SQL.Database(fs.readFileSync(DB_PATH));
const rows = db.exec("SELECT * FROM sessions LIMIT 5");
```

pnpm pitfall: WASM file path is wrong by default. Must set `locateFile`:
```typescript
initSqlJs({
  locateFile: (f) => path.join(process.cwd(),
    "node_modules/.pnpm/sql.js@1.14.1/node_modules/sql.js/dist", f)
})
```

### Chat via Hermes API
Hermes gateway API server runs at `http://127.0.0.1:8642`.
OpenAI-compatible `/v1/chat/completions` endpoint.
Auth: `API_SERVER_KEY` from `~/.hermes/.env`.

### Actions via Prompts
Don't build complex action frameworks. Just send a well-crafted prompt to the agent:
```typescript
const prompt = `Load skill "${skillName}" and execute it. ${context}`;
const result = await chatWithAgent([{ role: "user", content: prompt }]);
```

### Key Dashboard Pitfalls
1. **better-sqlite3 Node version mismatch** → Use sql.js instead
2. **pnpm WASM path wrong** → Set `locateFile` explicitly
3. **Read-only dashboard rejected** → Must have action layer from start
4. **Streaming response** → Must parse SSE format: `data: {json}\n\n` + `data: [DONE]`

## Pitfalls

- **Over-engineering:** 12 pages when 7 suffice. Always start minimal.
- **SQLite for multi-user:** OK for 1-user, bottleneck for teams. Plan PostgreSQL path.
- **Realtime complexity:** SSE is simpler than WebSocket. Use SSE for v1.
- **Next.js vs plain HTML:** Next.js = better DX but heavier. Plain HTML for quick prototype.
- **Knowledge graph visualization:** Looks cool but low ROI for 1-user. Skip v1.
- **A2A protocol:** Only needed when 2+ agents collaborate. Skip for single-agent OS.
- **Stitch output quality:** May need significant cleanup. Use as starting point, not final.

## Verification

```bash
# Check skill completeness
grep -c "Pitfall" ~/.hermes/skills/software-development/agent-os-design/SKILL.md
grep -c "Layer" ~/.hermes/skills/software-development/agent-os-design/SKILL.md
ls ~/.hermes/skills/software-development/agent-os-design/references/
```

## References

- @references/research-sources.md — full research (10 YouTube + 10 web + 8 GitHub)
- @references/stitch-workflow.md — Google Stitch prompt patterns
- @references/database-schema.md — full 11-table schema (for when expanding beyond minimal)




## Examples

```bash
# Trigger: skill_view(name='agent-os-design')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- systematic-debugging
- orchestration
- agent-harness-construction
