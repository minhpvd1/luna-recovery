---
name: agent-harness-construction
description: Design and optimize AI agent action spaces, tool definitions, observation formatting, context engineering, memory architecture, and error recovery for higher completion rates. Based on 2026 industry patterns from Anthropic, OpenAI, Google, Microsoft, Meta, LangChain. Triggers on 'agent harness', 'action space'.
version: 2.3.0
lifecycle: active
tier: 3
priority: 50
pinned: false---

# Agent Harness Construction

Use this skill when you are improving how an agent plans, calls tools, recovers from errors, manages context, and converges on completion.

> "2025 was Agents. 2026 is Agent Harnesses." — The model is the engine, the harness is the car.
> Harness-only changes moved LangChain's coding agent from rank 30 to top 5 on TerminalBench 2.0 (no model swap).
> Microsoft: harness setup alone swings benchmarks 5+ percentage points.
> Upgrade methodology: luna-upgrade Depth Rubric (BUMP/PATCH/REWRITE/MAJOR + Self-Audit).

## Core Model

Agent output quality is constrained by:
1. **Action space quality** — tool design, granularity, schemas
2. **Observation quality** — structured output, error hints, next actions
3. **Recovery quality** — retry, loop detection, graceful degradation
4. **Context budget quality** — compaction, progressive context, autonomous compression
5. **Memory quality** — tiered architecture, freshness, invalidation
6. **Planning quality** — plan-and-execute split, task decomposition

## Action Space Design

1. Use stable, explicit tool names.
2. Keep inputs schema-first and narrow.
3. Return deterministic output shapes.
4. Avoid catch-all tools unless isolation is impossible.
5. **Tool annotations as risk vocabulary** (MCP 2026): readOnlyHint, destructiveHint, idempotentHint, openWorldHint.

## Granularity Rules

- Use micro-tools for high-risk operations (deploy, migration, permissions).
- Use medium tools for common edit/read/search loops.
- Use macro-tools only when round-trip overhead is the dominant cost.
- **"Think in code" pattern** (Anthropic): when needing 5+ sequential tool calls, write a script instead — 98.7% token reduction in experiments.

## Observation Design

Every tool response should include:
- `status`: success|warning|error
- `summary`: one-line result
- `next_actions`: actionable follow-ups
- `artifacts`: file paths / IDs
- **root cause hint** (on error) — "Models are surprisingly good at fixing their own parameters if given the exact error message"
- **safe retry instruction** (on error)
- **explicit stop condition** (on error)

## Context Engineering (2026 — hottest field)

### Progressive Compaction (Claude Code 5-stage)
1. Budget reduction — giảm token budget dần
2. Snip — cắt message cũ
3. Microcompact — tóm tắt nhỏ
4. Context collapse — gộp context
5. Auto-compact — full compress

**Golden rule:** "Never rely on compaction for critical rules — move them to CLAUDE.md/system prompt where they survive any compression."

### Autonomous Context Compression
Agent tự quyết KHI NÀO compress (giữa tasks, trước khi nạp data lớn) thay vì harness ép ở ngưỡng cố định. Kết quả: 22.7% token reduction, không mất accuracy.

### Turn Budget Awareness
Inject "you have N turns remaining" → agent consolidate và prioritize tốt hơn. Claude Code leaked prompt: ≤25 words between tool calls, ≤100 words for final responses. Chi phí gần 0 — chỉ thêm prompt text.

### Token Savior Pattern
Index codebase theo symbol (functions, classes, call graphs) → agent navigate by pointer thay vì đọc whole files. Kết quả: 77% token reduction, 76% wall time reduction.

## Memory Architecture

### 3-Tier Memory (Letta/MemGPT reference)
- **Core:** always in context (identity, current task)
- **Archival:** long-term storage, retrieved on demand
- **Recall:** conversation history, searchable

### 4-Tier Progressive (TencentDB)
Conversation → Atom → Scenario → Persona. Kết quả: **61% token reduction, 51% pass-rate improvement.**

### Freshness & Invalidation
"Memory quality is mostly a freshness and invalidation problem — stale, branch-specific memories are often more dangerous than having no memory at all." — GitHub Copilot team. Memory cần verify against current state trước khi dùng.

## Planning & Task Decomposition

### Plan-and-Execute Split
Planner generates step list ONCE; Executor works through it, replan only when needed. Planner và executor có thể dùng **different model sizes, tool access, reasoning budgets**.

### Task-Decoupled Planning (TDP)
Supervisor → dependency graph → Planner & Executor solve each sub-task independently → Self-Revision updates graph. Key: **localized replanning without cascading failures**.

### State Machine Guardrails
Constrain which tools agent can call in each phase. Result: local models 2/10 → 10/10 on SWE-bench subset. **Loop structure, not model size, is the binding constraint.**

## Architecture Pattern Guidance

- ReAct: best for exploratory tasks with uncertain path.
- Function-calling: best for structured deterministic flows.
- Hybrid (recommended): ReAct planning + typed tool execution.
- **Middleware hooks** (6 composable): before_agent, before_model, wrap_model_call, wrap_tool_call, after_model, after_agent. Enables deterministic PII redaction, dynamic tool injection, mid-task model swapping.
- **Loop detection middleware:** detect repetitive patterns → break with fresh context.
- **PEV Loop** (Plan-Execute-Validate): confidence scoring (0.0-1.0), feedback injection on retry, auto-replan on exhausted retries. Multi-model: cheap for plan/validate, strong for execute. 3 retries = empirical sweet spot.
- **Self-Correction Loop**: Generate → Validate → Reflect on errors → Retry with specific feedback → Escalate after 3. Diversity check: same output 2x = escalate. "Blind retry ≠ self-correction — must have DIAGNOSIS."
- **Fault Tolerance Triangle**: RetryPolicy (exponential backoff + jitter) + TimeoutPolicy (run + idle) + error_handler (Saga compensation). Composable, fixed order: timeout → retry → handler.
- **Circuit Breaker**: CLOSED→OPEN (N failures)→HALF_OPEN (cooldown)→CLOSED (probe success). Prevents cascade failure on sustained outage.
- **Verification Loop**: lint→test→full (fast→slow). MANDATORY after code changes. Max 3 iterations. "Agent confidence ≠ correctness."
- **Context Engineering 3-Tier**: Model (transient, per-call) / Tool (persistent, cross-session) / Lifecycle (permanent, self-evolution). Formalizes what goes where.
- **Auto Summarization**: 80% context threshold → auto compress. Offload >20K chars → file + preview. Keep recent N messages.
- **Typed Error Classification**: 9 FailureTypes (WRONG_TOOL, SCHEMA, TIMEOUT, EXTERNAL, CONSTRAINT, LOOP, INCOMPLETE, OVERFLOW, UNKNOWN) → route to matching recovery strategy. "Errors must arrive as typed events, not opaque strings."
- **Saga Compensation (RAC)**: Transaction log + LIFO rollback. Fail at step 3 → compensate step 2 → compensate step 1. "Decouple reliability from LLM reasoning." 1.5-8X token efficiency vs LLM-based recovery.
- **Graceful Degradation 5 Levels**: Full → Fallback LLM → Cached → Rules → Graceful failure. "Partial service > no service."
- **Goal Re-Injection (Hybrid)**: Task ≤3 steps = skip. Task ≥4 = auto todo.md. Task ≥10 = full goal + recite each step + drift detection. HM says "goal" = force toggle. Drift Detection: dual-signal (alpha coherence + divergence distance) → CONTINUE/WARN/ROLLBACK.
- **Goal Decomposition (DAG)**: Subgoals with dependencies + post-conditions. Replan only affected nodes (KHÔNG global replan). TDP: up to 82% token reduction.

## Benchmarking

Track:
- completion rate
- retries per task
- pass@1 and pass@3
- cost per successful task
- **skill routing accuracy** (target: 85%+ with negative examples)
- **Intent Met score** (Microsoft SRE: 45% → 75% with context engineering)

## Clarification & Human-in-the-Loop (HITL)

### Core Problem (2026 research)
LLMs **recognize** ambiguity but **don't ask** clarification questions — "Knowing but Not Showing" (arXiv 2605.25284). Retrieved context makes this worse (increases confidence → decreases clarification). Solution: encode clarification rules in prompts/skills, don't rely on model initiative.

### SAGE-Agent Uncertainty Framework (Adobe, 2025)
- Model tool-call parameter uncertainty as POMDP with EVPI objective.
- Only clarify when uncertainty > threshold → 1.5-2.7× fewer questions, 7-39% more coverage.
- When2Call accuracy: 36.5% → 65.2% via uncertainty-weighted training.

### Ask-when-Needed (AwN, EMNLP 2025)
- Prompt LLMs to ask when instructions are unclear.
- Prevents hallucination from auto-generating missing tool-call arguments.
- Key: "ask before acting on ambiguous input" as a system-level rule.

### 6 UX Patterns for Agentic AI (Smashing Magazine, 2026)
| Phase | Pattern | What it does |
|-------|---------|-------------|
| Pre-Action | Intent Preview | Show plan before executing |
| Pre-Action | Autonomy Dial | User controls agent autonomy level |
| In-Action | Explainable Rationale | Show why agent chose this action |
| In-Action | Confidence Signal | Show certainty % |
| Post-Action | Action Audit & Undo | Let user undo after agent acts |
| Post-Action | Escalation Pathway | Auto-escalate high-ambiguity cases |

### HITL Risk Patterns
- **Approval** — gatekeeper before high-risk (deploy, delete, pay)
- **Intervention** — human can pause/redirect during execution
- **Escalation** — agent asks for help when stuck/uncertain
- Anthropic: "Prefer reversible actions over irreversible ones when uncertain."

### Clarify Patterns → DEPLOYED as skill `clarify-ux` (2026-06-02)
5 patterns deployed via skill `clarify-ux` (software-development/) + AGENTS.md section:
1. **Confidence Signal** — Include % certainty in every clarify question
2. **Context Injection** — Reference files/logs/state in the question
3. **Intent Preview** — Show consequences for each choice
4. **Default-If-Timeout** — State what happens if user doesn't respond
5. **Proactive Preference** — Ask recurring preferences, save to memory
Decision tree: ambiguity → missing param → trade-offs → confidence <70% → preference.
Detail: load skill `clarify-ux`. Reference: @references/clarify-research-2026.md

## Tool Selector Cascade — 1000+ Tools in 450ms (2026)

Luna: load all tools into context (wastes tokens). Cascade: filter 1000+ → best match in 450ms.

```
[1000+ tools]
     │
     v  Level 1 — Embedding (~20ms, local, $0)
     |  cosine similarity → top 20
     |
[top 20]
     │
     v  Level 2 — Reranker (~243ms, local, $0)
     |  cross-encoder → top 5
     |
[top 5]
     │
     v  Level 3 — Micro-LLM (~150ms, API, $0.0001)
     |  claude-haiku/gemini-flash → best 1
     |
[1 tool] → execute
```

**Cost: $0.0001/call. Accuracy: near-perfect.**

```python
def cascade_select(query: str, tools: list) -> dict:
    """3-level cascade tool selection."""
    # Level 1: Embedding (fast, free)
    embeddings = encode([query] + [t.description for t in tools])
    scores = cosine_similarity(embeddings[0], embeddings[1:])
    top_20 = [tools[i] for i in sorted(range(len(scores)), key=lambda i: -scores[i])[:20]]
    
    # Level 2: Reranker (accurate, free)
    reranked = cross_encoder_rerank(query, [t.description for t in top_20])
    top_5 = [top_20[i] for i in reranked[:5]]
    
    # Level 3: Micro-LLM (best quality, cheap)
    best = micro_llm_select(query, top_5)
    return best
```

## Load-Aware Scheduling (Loco-Agent, 2026)

Luna: all agents get equal resources. Loco: route to highest-value work.

```
L(i) = alpha * (Qi / max_Qj) + (1 - alpha) * (max_Di / max_Dj)

Where:
  Qi = queue depth of agent i (how much work waiting)
  Di = max wait time of agent i (how long waiting)
  alpha = weight (0.5 default)
```

**Result:** Agent with longest queue + longest wait = highest priority. No manual rules needed.

```python
def schedule_next(agents: list) -> str:
    """Select next agent to receive resources."""
    scores = []
    max_q = max(a.queue_depth for a in agents)
    max_d = max(a.max_wait for a in agents)
    
    for agent in agents:
        q_score = agent.queue_depth / max_q if max_q > 0 else 0
        d_score = agent.max_wait / max_d if max_d > 0 else 0
        score = 0.5 * q_score + 0.5 * d_score
        scores.append((agent, score))
    
    return max(scores, key=lambda x: x[1])[0]
```

## Agent Checkpoint — Durable State (2026)

Luna: crash = lose all progress. Checkpoint = resume from any point.

```
Agent running → checkpoint every N steps
  ├─ State Capture → Serializer → Delta Engine → Storage
  ├─ SHA-256 integrity check on every checkpoint
  ├─ Merkle tree diffing (only save what changed)
  └─ Pluggable storage: local files, S3, SQLite

Crash → restore from latest checkpoint → continue
```

```python
class AgentCheckpoint:
    def save(self, state: dict, step: int):
        """Save agent state with integrity check."""
        serialized = json.dumps(state)
        checksum = hashlib.sha256(serialized.encode()).hexdigest()
        # Only save delta (Merkle tree diff)
        delta = self.compute_delta(state, self.last_state)
        self.storage.write(f"checkpoint-{step}", {
            "delta": delta, "checksum": checksum, "step": step
        })
        self.last_state = state
    
    def restore(self, step: int = None) -> dict:
        """Restore from checkpoint with integrity verification."""
        checkpoint = self.storage.read(f"checkpoint-{step or 'latest'}")
        # Verify integrity
        if not self.verify_checksum(checkpoint):
            raise CorruptedCheckpointError()
        return self.apply_delta(checkpoint["delta"])
```

## Agent Task Queue — Prevent Thrashing (2026, 50⭐)

Multiple agents on same machine = thrashing. Task queue = sequential execution.

```python
# Global queue: all agents share, execute sequentially
run_task("./gradlew test", working_directory="/project")
run_task("npm run build", working_directory="/frontend")  # waits for above

# Custom queues: isolate workloads, parallel where safe
run_task("./gradlew build", queue_name="android")
run_task("npm run build", queue_name="frontend")  # runs in parallel
```

**Why:** 5 concurrent builds = 30min. Queued = 5min each = 25min total (faster than thrashing).

## ToolTree — MCTS Tool Planning (ICLR 2026)

Luna chọn tools theo keyword. ToolTree dùng Monte Carlo Tree Search = explore + exploit optimal tool chains.

```
Query → MCTS Exploration:
  ├─ Pre-Evaluation: Filter incompatible tools BEFORE execution (schema/slot check)
  ├─ Expansion: Try promising tool chains
  ├─ Execution: Run tools, observe results
  ├─ Post-Evaluation: Score actual contribution AFTER execution
  └─ Backward-Propagation: Update tree scores

Result: ~10% improvement on 4 benchmarks (GTA, ToolBench, RestBench, m&m)
```

**Simplified implementation:**

```python
def tool_tree_plan(query: str, tools: list, depth: int = 3) -> list:
    """Plan tool chain using tree search."""
    # Pre-evaluation: filter incompatible tools
    compatible = [t for t in tools if tool_compatible(query, t)]
    
    # Expand: try top-k tool chains
    best_chain = []
    best_score = 0
    
    for tool_combo in combinations(compatible, min(depth, len(compatible))):
        # Execute chain
        results = execute_chain(query, tool_combo)
        # Post-evaluation: score actual contribution
        score = evaluate_contribution(results, query)
        if score > best_score:
            best_score = score
            best_chain = tool_combo
    
    return best_chain
```

## GoEx — Safe Runtime with Undo (Gorilla, 12.9K⭐)

Luna execute = irreversible. GoEx = post-facto validation + undo + sandboxed execution.

```
Tool call requested
  ├─ Pre-check: Validate params against schema
  ├─ Sandbox: Execute in Docker container
  ├─ Post-check: Validate output matches expectations
  ├─ If error → UNDO (reverse the operation)
  └─ If OK → commit to production
```

**Pattern for safe tool execution:**

```python
def safe_execute(tool: str, params: dict, sandbox: bool = True) -> dict:
    """Execute tool with safety net."""
    # Pre-check
    if not validate_params(tool, params):
        return {"error": "Invalid parameters", "undo": None}
    
    # Execute in sandbox
    if sandbox:
        result = docker_execute(tool, params)
    else:
        result = direct_execute(tool, params)
    
    # Post-check
    if result.get("error"):
        undo_fn = get_undo_function(tool)
        if undo_fn:
            undo_fn(result)
            return {"error": result["error"], "undone": True}
    
    return result
```

## Patterns

- Too many tools with overlapping semantics.
- Opaque tool output with no recovery hints.
- Error-only output without next steps.
- Context overloading with irrelevant references.
- **Static system prompts** — don't adapt to task complexity.
- **Passive context accumulation** — let context grow without pruning.
- **No observability** — can't trace why agent made decisions.
- **Approval fatigue** — users approve 93% of prompts, making approvals meaningless (Anthropic Auto Mode).
- **Silent assumption** — agent silently assumes instead of asking (2026 research: LLMs know ambiguity but don't ask).

## Code Execution Tool Patterns (2026 Research)

Full report: @references/code-execution-tool-research-2026.md (34 sources)

### Code Mode — Paradigm Shift
MCP tools → code API files. Agent writes code calling tools instead of direct tool calls.
**98.7% token reduction** when chaining 5+ tool calls (Anthropic measured).
Data never touches model context → privacy + speed. Cloudflare: V8 isolates, 100x faster than containers.

### 6-Stage Shell Pipeline (OpenDev/arxiv 2603.05344)
Safety gates → Command prep (PYTHONUNBUFFERED=1) → Server detection (16 patterns) →
Execution fork (PTY for bg, start_new_session for fg) → Output mgmt (head-tail 10K+10K truncation) →
Timeout (idle 60s + absolute 600s) + Interrupt (os.killpg process group).

### Sandbox: Docker KHÔNG ĐỦ
CVE-2025-59528 (CVSS 10.0), Google Antigravity escape, vm2 CVEs. Need: microVM / gVisor / V8 isolates.

### Stateful Execution
Perpetual standby (sub-25ms resume), warm pools, durable execution with checkpoint resume.
Idempotent operations: recover without duplicate side effects.

### Error Recovery
Structured stderr parsing → error classification → circuit breaker (Closed→Open→Half-Open→Degraded).
Recursive debugging: execute→capture→patch→re-execute (max 3).

## Quick Wins for Luna (CHOM-able patterns)

1. **Turn Budget Awareness** — add "N turns remaining" to context. Cost: ~0.
2. **Skill Negative Examples** — add "when NOT to use" to SKILL.md. Routing: 73%→85%.
3. **Loop Detection** — detect stuck patterns, break with fresh context.
4. **Error Recovery Contract** — tool output must include root cause hint + retry instruction.
5. **"Think in code"** — write script instead of 5+ sequential tool calls.

## GitHub Repos Analysis (10 repos, 910K+ stars, 2026-06-02)

| Repo | Stars | Key Pattern |
|------|-------|------------|
| superpowers | 215K | Skills methodology: brainstorm→plan→TDD→subagent 2-stage review |
| ECC | 202K | 249 skills, instinct learning (confidence+TTL), AgentShield security |
| gstack | 106K | 23 specialist roles (CEO/Designer/QA/CSO), role-based routing |
| claude-mem | 80K | Progressive disclosure memory (3-layer search, 10x token savings) |
| deer-flow | 70K | ByteDance long-horizon SuperAgent harness |
| caveman | 68K | 65% output token reduction, brevity improves accuracy +26pts |
| oh-my-openagent | 61K | Hash-anchored edits (6.7%→68.3%), category orchestration, todo enforcement |
| learn-claude-code | 64K | Educational harness built from scratch |
| CowAgent | 45K | Multi-channel agent harness |

### Progressive Disclosure Memory (claude-mem)
3-layer search: (1) compact index 50-100 tok/result → (2) timeline context → (3) full details only for filtered IDs. **~10x token savings** by filtering before fetching.

### Hash-Anchored Edit (oh-my-openagent)
Every code line tagged with content hash. Edits reference hashes, not content. File changed → hash mismatch → reject. **Success rate: 6.7% → 68.3%.**

### Todo Enforcement + Discipline (oh-my-openagent)
Agent KHÔNG được stop sớm. Todo Enforcer: idle + incomplete → yank back. Ralph Loop: self-referential, KHÔNG stop until 100% done with evidence.

### Specialist Role Routing (gstack)
23 roles: CEO (product interrogation), Designer (catch AI slop), CSO (OWASP+STRIDE), QA (real browser testing), Release Engineer (ship PR). Each role has expertise, KHÔNG overlap.

### AgentShield Security (ECC)
1282 tests, 102 rules. Scan configs/hooks/skills for secrets (14 patterns), permission issues, hook injection. File guards: blocks .env/.key/.pem reads.

## Verification

```bash
# Skill integrity check
test -f /home/hoangminh/.hermes/skills/software-development/agent-harness-construction/SKILL.md && echo "✅ agent-harness-construction: file exists" || echo "❌ agent-harness-construction: missing"
grep -q "name:" /home/hoangminh/.hermes/skills/software-development/agent-harness-construction/SKILL.md && echo "✅ frontmatter: valid" || echo "⚠️ frontmatter: missing"
grep -q "version:" /home/hoangminh/.hermes/skills/software-development/agent-harness-construction/SKILL.md && echo "✅ version: defined" || echo "⚠️ version: missing"
wc -l < /home/hoangminh/.hermes/skills/software-development/agent-harness-construction/SKILL.md | xargs -I{} echo "✅ size: {} lines"
```
```bash
# Structure validation
python3 -c "
import os
path = os.path.expanduser('/home/hoangminh/.hermes/skills/software-development/agent-harness-construction/SKILL.md')
with open(path) as f: c = f.read()
sections = [l for l in c.split(chr(10)) if l.startswith('## ')]
lines = c.count(chr(10))
print(f'✅ agent-harness-construction: {lines}L, {len(sections)} sections')
" 2>&1
```
## References

- @references/harness-patterns-2026.md — 30-source research on top harness patterns (2026-06-02)
- @references/github-repos-analysis.md — 10 repos deep analysis (2026-06-02)
- @references/clarify-research-2026.md — 25+ source research on clarification/HITL patterns, gap analysis for Hermes clarify tool (2026-06-02)
- @references/code-execution-tool-research-2026.md — 34-source research on code execution tools: Code Mode, 6-stage pipeline, sandbox security, stateful execution, error recovery (2026-06-02)




## Examples

```bash
# Trigger: skill_view(name='agent-harness-construction')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- langchain-patterns (middleware, summarization, tool selector, context 3-tier)
- loop-engine-patterns (PEV loop, fault tolerance triangle, verification loop)
- error-recovery-patterns (typed error classification, saga compensation, graceful degradation)
- goal-re-injection (goal recitation, goal externalization, drift detection, goal DAG, progress file, feature list, pre-completion, escape hatch)
- clarify-ux
- python-debugpy
- release-notes
- cost-aware-llm-pipeline
- ecc-cmd-feature-dev
- ecc-cmd-resume-session
- agent-os-design
- hermes-s6-container-supervision
- node-inspect-debugger
- knowledge-ops
- hermes-desktop
- test-driven-development
- audit-approval-bypass
- santa-method
- terminal-ops
- code-wiki
- spike
- ecc-cmd-harness-audit
- architecture-thinking
- debugging-hermes-tui-commands
- ecc-cmd-skill-health
- rotate-secrets
- search-first
- spam-trap
- autonomous-loops
- system-instruction-design
- ecc-cmd-update-docs
- agentic-engineering
- ecc-cmd-quality-gate
- meeting-prep
- orchestration
- dispatch-engine

## Pitfalls

- **Research→Implement→Simulate pipeline:** Khi HM nói "research X + upgrade" → KHÔNG dừng ở research. Pipeline: (1) research 20+ sources, (2) GATE filter (3 câu: hữu ích? rẻ? reversible?), (3) implement skill + code, (4) simulate 50+ scenarios, (5) fix failures, (6) re-simulate đến 100%, (7) update memory. "Research xong mà không implement = wasted research." Đã verify 2026-06-08: 4 skills (langchain-patterns + loop-engine-patterns + error-recovery-patterns + goal-re-injection) = 241 scenarios, 100% pass.
- **Circuit breaker cooldown tuning:** Quá ngắn (<10s) = false positive (probe khi service chưa recovery). Quá dài (>5min) = slow recovery. Default 60s cho大多数 cases. Đã verify 2026-06-08: test recovery_timeout=0.01s → HALF_OPEN transition OK.
- Verify file state trước khi edit (read-first pattern)
- Test changes trước khi commit
- Kiểm tra dependencies trước khi upgrade

## When to Use

- Task matches description/tags
- User explicitly requests
- No better-fit skill available

## When NOT to Use

- Simpler direct tool call suffices
- More specific skill exists

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

