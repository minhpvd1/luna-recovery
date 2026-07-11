---
name: multi-agent-patterns
description: "Multi-agent orchestration patterns for Hermes/Luna — supervisor-worker, quality gate, dynamic routing, debate, circuit breaker, recursive decomposition. Based on 50+ sources (MetaGPT 69K, OpenAI Agents 27K, ROMA 5K, AgentArmor, ForgeFlow). 55 scenarios simulated."
version: 1.0.0
triggers:
  - "multi-agent"
  - "orchestrator"
  - "supervisor worker"
  - "delegate task"
  - "quality gate"
  - "agent communication"
  - "parallel agents"
  - "debate pattern"
  - "circuit breaker"
  - "fallback chain"
---

# Multi-Agent Patterns for Hermes/Luna

## When to Use
- Nâng cấp `delegate_task` với quality gate, retry, fallback
- Thiết kế workflow nhiều agents hợp tác
- Cần quyết định kỹ thuật (debate pattern)
- Task phức tạp cần chia nhỏ (recursive decomposition)

## When NOT to Use
- ❌ Task đơn giản (< 3 steps) → tự làm
- ❌ Cần user interaction → tự làm
- ❌ Tasks phụ thuộc nhau → sequential, KHÔNG parallel

## Ecosystem Overview (2026-06-27)

### Top Frameworks by Stars
| Framework | Stars | Core Idea |
|-----------|-------|-----------|
| TradingAgents | 89K | Multi-agent finance |
| MetaGPT | 69K | "Code = SOP(Team)" — PM→Arch→Engineer→QA |
| OpenAI Agents | 27K | Agents-as-tools + Handoffs + Guardrails |
| OpenAI Swarm | 22K | Lightweight ergonomic orchestration |
| CAMEL | 17K | Communication + scaling law of agents |
| MS Agent Framework | 12K | .NET + Python, LangGraph-based |
| PraisonAI | 8K | 5-line deployment, 100+ LLMs |
| Swarms | 7K | Enterprise-grade orchestration |
| ROMA | 5K | Recursive decomposition (Atomizer→Planner→Executor→Aggregator) |
| Omnigent | 5K | Meta-harness for Claude Code, Codex, Cursor |

### Communication Protocols
| Protocol | Owner | Mechanism |
|----------|-------|-----------|
| Google A2A | Google | JSON-RPC 2.0, Agent Cards (discovery), SSE |
| MCP | Anthropic | Tool sharing, context injection (Hermes đã có!) |
| ACP | Community | P2P, zero-server, WebSocket |
| SDAP | Community | Crypto identity, mutual auth, encrypted payloads |

## 6 Core Patterns

### Pattern 1: Supervisor-Worker ⭐ (Priority: HIGH)
```
Supervisor (Luna)
  ├── Nhận task → phân tích → chia nhỏ
  ├── Giao Worker A (code)    ──┐
  ├── Giao Worker B (test)    ──┼── parallel (max 3)
  ├── Giao Worker C (docs)    ──┘
  ├── Quality Gate: chấm điểm kết quả
  └── Tổng hợp → trả user
```
**Hermes hiện tại**: `delegate_task` = basic version
**Cần nâng cấp**: quality gate, dependency graph, checkpoint

### Pattern 2: Quality Gate ⭐⭐ (Priority: HIGHEST — 88/100 score)
```
Worker trả kết quả
  → Supervisor chấm điểm 1-10
  → Score ≥ 7: PASS
  → Score < 7: REJECT + feedback cụ thể → worker làm lại
  → 3 lần reject: ESCALATE to HM
```
**Implement**: Thêm scoring logic vào post-processing của delegate_task
**Dùng**: `no_repeat_ngram.py` để check repetition trước khi pass

### Pattern 3: Dynamic Routing (Priority: HIGH)
```
Task → Router phân tích → chọn specialist
  "Fix bug Python" → coder profile + debugging skill
  "Viết proposal" → writer profile + freelance skill
  "Research X"    → researcher profile + do skill
```
**Hermes hiện tại**: Luna tự quyết định (manual routing)
**Nâng cấp**: Skill-based dispatch + load balancing

### Pattern 4: Debate Pattern (Priority: MEDIUM)
```
  Agent A: "Nên dùng X vì..."
  Agent B: "Không, Y tốt hơn vì..."
  Agent A: "Đúng, nhưng edge case Z..."
  → Max 3 rounds → conclusion
```
**Dùng cho**: Tech decisions, strategy, code review
**KHÔNG dùng cho**: Simple yes/no questions

### Pattern 5: Circuit Breaker + Fallback Chain (Priority: HIGH)
```python
# Circuit Breaker: 4 fail → stop 60s → test lại
# Fallback: mimo → GPT-4o → Claude
# Retry: 3 lần, exponential backoff (1s, 2s, 4s)
```
**AgentArmor pattern** (from microservices → AI agents):
- `failure_threshold=4` → open circuit
- `recovery_timeout=60` → half-open test
- `fallback_chain=[mimo, gpt4o, claude]`

### Pattern 6: Recursive Decomposition (Priority: LOW — Phase 2-3)
```
Task → Atomizer (atomic?)
  Yes → Executor → Result
  No  → Planner → [Subtasks] → solve(each) → Aggregator → Result
```
**ROMA pattern**: Max 3 levels deep, dependency-aware
**Hermes**: Book-factory already partially does this

## Simulation Results (55 scenarios)

| Pattern | PASS | Risk | Verdict |
|---------|------|------|---------|
| Supervisor-Worker | 12/15 | 3 | 🔥 IMPLEMENT NGAY |
| Dynamic Routing | 8/10 | 2 | ✅ IMPLEMENT |
| Quality Gate | 9/10 | 1 | 🔥 IMPLEMENT NGAY |
| Debate Pattern | 8/10 | 2 | ✅ IMPLEMENT |
| Recursive Decompose | 7/10 | 3 | ⏳ PHASE 2 |
| **TOTAL** | **44/55** | **11** | **80% PASS** |

### Key Risks
- Xiaomi 429 khi >2 parallel → throttle max 2
- Cascading failure → timeout + fallback bắt buộc
- Context overflow → truncate strategy cần thiết
- Infinite reject loop → max 3 retries rồi escalate
- Recursive depth → cap 3 levels

## Scoring Matrix (5 Dimensions Weighted)

| Pattern | Impact(30%) | Effort(25%) | Risk(20%) | Reuse(15%) | Speed(10%) | SCORE |
|---------|-------------|-------------|-----------|------------|------------|-------|
| Quality Gate | 9 | 8 | 9 | 9 | 9 | **88** |
| Fallback Chain | 7 | 8 | 9 | 9 | 9 | **80** |
| Supervisor-Worker | 9 | 6 | 7 | 8 | 7 | **76** |
| Dynamic Routing | 8 | 7 | 8 | 7 | 8 | **76** |
| Debate Pattern | 7 | 7 | 8 | 6 | 8 | **71** |
| Circuit Breaker | 8 | 5 | 9 | 8 | 6 | **71** |
| Agent-as-Tool | 7 | 6 | 7 | 8 | 7 | **69** |
| HITL Approval | 5 | 8 | 9 | 6 | 8 | **67** |
| Recursive Decompose | 9 | 4 | 5 | 7 | 4 | **62** |
| Shared Memory | 6 | 5 | 6 | 7 | 5 | **58** |

## Implement Roadmap

### Phase 1: NGAY (1-2 ngày)
1. **Quality Gate** cho delegate_task — scoring + reject + feedback
2. **Fallback Chain** — mimo → GPT-4o → Claude
3. **Circuit Breaker** — 4 fail → stop 60s → test

### Phase 2: TUẦN SAO (3-5 ngày)
4. **Supervisor-Worker** upgrade — parallel 3-5, dependency graph
5. **Dynamic Routing** — skill-based dispatch
6. **Debate Pattern** — 2-agent, 3 rounds max

### Phase 3: THÁNG SAO (1-2 tuần)
7. **Recursive Decomposition** — ROMA-style, 3 levels
8. **Agent-as-Tool** — OpenAI handoff pattern
9. **Observability** — metrics + tracing

## 3 Patterns đã implement (2026-06-27)

### 1. Quality Gate
**Script**: `~/.hermes/scripts/quality_gate.py`

Chấm điểm output từ workers trên 10 tiêu chí (weighted):
- Completeness (15%), Accuracy (15%), Relevance (12%), Clarity (10%)
- Structure (10%), No-repetition (10%), Language (8%), Format (8%)
- Depth (7%), Actionability (5%)

```python
from quality_gate import QualityGate, quick_score
result = quick_score("Write a chapter", output_text, threshold=7.0)
if not result['passed']:
    print("REJECT:", result['feedback'])
```

### 2. Fallback Chain
**Script**: `~/.hermes/scripts/fallback_chain.py`

Execute qua fallback chain: primary → secondary → tertiary.
Tích hợp circuit breaker tự động.

```python
from fallback_chain import FallbackChain, get_default_chain
chain = get_default_chain()  # mimo → gpt-4o-mini → claude
result = chain.execute(fn=my_function, args=("input",))
```

### 3. Circuit Breaker
**Included in**: `fallback_chain.py` (CircuitBreakerState)

4 fail liên tiếp → circuit OPEN → chờ 60s → half-open → test 1 lần.

```python
from fallback_chain import CircuitBreakerState
breaker = CircuitBreakerState(failure_threshold=4, recovery_timeout=60)
```

## Pitfalls
- Quality Gate dùng heuristic (không phải LLM judge) → có thể false positive/negative
- **delegate_task timeout 120s quá ngắn**: Content writing cần 300s+. Fix: tăng timeout hoặc tự làm
- **Delegation.api_key=''**: BLOCKS provider inheritance. Fix: `hermes config set delegation.api_key "<key>"`
- **max_spawn_depth=1**: Subagents KHÔNG thể delegate tiếp. Flat hierarchy only
- **Context overflow**: 3 workers × large context > token limit. Fix: truncate per-worker context
- **Infinite reject loop**: Quality gate reject mãi. Fix: max 3 retries → escalate to HM
- **Never converge debate**: Agents disagree mãi. Fix: max 3 rounds → report disagreement
- **Recursive depth**: Quá sâu = stack overflow. Fix: cap 3 levels

## Hermes Current State vs Ultimate

| Feature | Hiện tại | Tối thượng |
|---------|----------|-----------|
| Orchestration | delegate_task | Supervisor + QGate |
| Max workers | 3 | 5 (throttled) |
| Retry | 1 lần | 3 + exponential |
| Quality check | Không | LLM-as-Judge |
| Fallback | Không | Chain 3 models |
| Circuit breaker | Không | 4 fail → open |
| Routing | Manual | Dynamic theo skill |
| Debate | Không | 2-agent perspective |
| Recursive | 1 level | 3 levels |

## References
- MetaGPT: github.com/FoundationAgents/MetaGPT (69K⭐)
- OpenAI Agents: github.com/openai/openai-agents-python (27K⭐)
- ROMA: github.com/sentient-agi/ROMA (5K⭐) — recursive decomposition
- AgentArmor: github.com/Ismail-2001/agent-armor — circuit breaker + fallback
- ForgeFlow: github.com/JoelJohnsonThomas/ForgeFlow — production multi-agent
- Google A2A: github.com/a2aproject/A2A — agent-to-agent protocol
- Wikipedia: Multi-agent system, Swarm intelligence, Microservices
- @references/simulation-55-scenarios.md — full 55 scenario stress test data
# Verify: skill loaded successfully if this section appears.

## Example

```bash
# Load this skill
skill_view(name='multi-agent-patterns')
# Apply the patterns described in the skill
```
