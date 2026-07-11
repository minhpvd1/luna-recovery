---
name: cost-aware-llm-pipeline
description: >
  Cost optimization patterns for LLM API usage — model routing, caching,
  batching, and prompt compression. Triggers on 'cost optimization', 'reduce
  llm cost', 'cheaper model', 'token optimization'.
version: 1.5.0
lifecycle: active
tags: [cost, llm, optimization, tokens, pipeline, headroom, output-reduction]
related_skills: [cost-report, session-metrics, ai-model-comparison, context-compression-protocol]
tier: 3
priority: 50
pinned: false---

# Cost-Aware LLM Pipeline

Optimize LLM API costs through smart routing, caching, and compression.

## Output Token Reduction (Headroom Output Shaper)

Output tokens cost **5× more** than input on Opus-class models. Most agents waste output on ceremony.

```
Output waste patterns:
  ├─ Restating code that already exists → skip
  ├─ "Let me explain..." preamble → cut
  ├─ Deep thinking on routine steps (file read, passing test) → reduce effort
  └─ Verbose error explanations → keep root cause only
```

**3 techniques (stackable, 31.7% avg savings):**

### 1. Verbosity Steering
Append to system prompt:
```
Be terse. Omit preambles, restatements, and ceremony. 
Lead with the result. Explain only what's non-obvious.
```
Savings: 10-20% with zero quality loss.

### 2. Effort Routing
Dial down "thinking" for routine tasks:
```python
# See references/code-samples.py — Block 1: def get_effort_level(task_type: str) -> str:
```

### 3. Auto-Learning Terseness
Mine past sessions to find optimal output length:
```bash
headroom learn --verbosity
# Analyzes: which verbose responses were useful vs wasteful
# Writes: optimal terseness settings per task type
# Result: -31.7% output tokens (95% CI: 27.7%–35.7%)
```

## Cross-Agent Memory (Headroom Shared Store)

Share memory across agents (Claude, Codex, Gemini) with auto-dedup.

```
Agent A learns: "Redis connection at localhost:6379"
Agent B learns: "Redis is at localhost:6379"
Shared store: deduplicates → single fact: "Redis: localhost:6379"
Both agents access same memory → no re-learning
```

**Pattern:**
```python
# See references/code-samples.py — Block 2: SHARED_MEMORY_DIR = Path.home() / ".hermes" / "shared_memory
```

## When to Use

- Task matches this skill's domain
- Need specialized approach for: cost aware llm pipeline


## Tokencast — Pre-Flight Cost Estimation (2026)

Luna:不知道 task 会花多少钱直到做完. Tokencast: estimate BEFORE execution.

```
Task arrives → Tokencast estimates:
  ├─ Input tokens: based on task complexity + context size
  ├─ Output tokens: based on expected response length
  ├─ Cost: based on model pricing
  ├─ Confidence: learned from actual past usage
  └─ Decision: proceed / ask for approval / reject
```

**Learning from usage:** Each task execution → compare estimate vs actual → improve next estimate.

```python
# See references/code-samples.py — Block 3: def preflight_estimate(task: str, model: str) -> dict:
```

## LLM Budget — One-Line Smart Routing (2026)

Luna: manual model selection. LLM Budget: auto-select cheapest that fits.

```python
# See references/code-samples.py — Block 4: # BEFORE: Always expensive ($9/day)
```

**269 tests, 91% coverage.** Supports OpenAI, Anthropic, LangChain, CrewAI.

## Semantic Caching (llm-cacher, 2026)

Luna: cache exact matches only. Semantic: similar prompts share cache.

```
Prompt A: "What is the capital of France?" → cached → "Paris"
Prompt B: "Tell me France's capital city"  → cache HIT (semantic match)
Prompt C: "What is Python?"               → cache MISS (different topic)
```

**3 caching levels:**
1. **Exact** — SHA-256 hash of request (100% precision)
2. **Semantic** — embedding similarity (catches paraphrases)
3. **Streaming** — chunks stored and replayed as AsyncGenerator

**Storage backends:** Memory, File, Redis, SQLite, DynamoDB

```python
# See references/code-samples.py — Block 5: from llm_cacher import Cacher
```

## Mnemon — Execution Caching (93% Token Reduction, 2026)

Luna: every task starts from scratch. Mnemon: cache what agents DID, not just what they SAID.

```
First run: Agent executes task → cache the execution plan
Next run: Similar task → retrieve cached plan → execute in 2.66ms (vs 20s)
```

**3 components:**
1. **Execution Memory Engine** — caches agent actions, not just LLM responses
2. **Experience Bus** — background learning loop that strengthens patterns
3. **Semantic Matcher** — similar tasks share cache entries

**Impact:**
- 7,500x faster on cache hits (2.66ms vs 20s)
- 93% fewer tokens
- Up to $5,034/month savings at 10K daily runs

```python
# See references/code-samples.py — Block 6: import mnemon
```

**Research:** Stanford "Agentic Plan Caching" (NeurIPS 2025) = 50.31% cost reduction.

## Prompt Caching — 90% Cost Reduction (Anthropic, 2026)

Anthropic API supports server-side prompt caching. Cache reads = 0.1× price (90% off).

```
Without caching: System prompt (2K tokens) × 100 calls = 200K tokens @ $3/M = $0.60
With caching:    System prompt cached after 1st call = 1 × $3/M + 99 × $0.30/M = $0.09
Savings: 85%
```

**How it works:**
- Server caches prefix automatically (5min TTL, 1hr available)
- Cache reads cost 0.1× normal price
- Cache writes cost 1.25× normal price (first call only)
- Break-even: 2+ calls with same prefix = savings

**Luna integration:**
```python
# See references/code-samples.py — Block 7: # Structure messages for maximum cache hits:
```

## LLM Router — Multi-Provider Fallback (reaatech, 2026)

Luna: single provider, no fallback. Router: try provider A → B → C with cost tracking.

```python
# See references/code-samples.py — Block 8: class LLMRouter:
```

**4 routing strategies:**
1. **Cost-optimized** — cheapest first
2. **Quality-optimized** — most expensive first
3. **Latency-optimized** — fastest response first
4. **Judgment-based** — escalate if quality below threshold

## AgentLedger — Real-Time Cost Tracking (2026)

Luna: blind on costs until session end. AgentLedger: real-time per-request tracking + budget enforcement.

```
Agent → AgentLedger (reverse proxy) → LLM Provider
         │
         ├─ Token counting per request
         ├─ Real-time cost display ($0.003 per call)
         ├─ Budget enforcement: daily/monthly limits
         ├─ Pre-flight estimation: reject BEFORE API call if over budget
         ├─ Session tracking: group multi-call runs
         └─ MCP tool metering: track tool costs too

Zero code changes — just change base URL
```

**Pre-flight budget check:**
```python
# See references/code-samples.py — Block 9: def preflight_check(estimated_tokens: int, model: str) -> bo
```

## Prompt Version Control (reaatech, 2026)

Luna: prompts in memory, no versioning. PVC: Git-like versioning + eval-gated promotion.

```
Prompt lifecycle:
  draft → staging → production

Each version has:
  - SHA-256 checksum
  - Automatic version number
  - Eval score (must pass gate to promote)
  - A/B traffic weight
  - Cost/latency/quality metrics
```

```bash
# Create prompt
pvc prompt create -n customer-support -t "You are a helpful agent: {{issue}}"

# Create new version
pvc version create -p customer-support -c "You are a SENIOR agent: {{issue}}"

# Eval gate: only promote if score > 0.8
pvc eval run -p customer-support -v 2 --threshold 0.8

# Promote if passed
pvc tag set -p customer-support -v 2 -t production

# A/B test: 80% old, 20% new
pvc ab set -p customer-support -v 1 --weight 80 -v 2 --weight 20
```

## Per-Step Model Routing (AgentOpt, Columbia Univ, 2026)

Luna dùng 1 model cho MỌI task. AgentOpt route model phù hợp từng bước = 20-100x rẻ hơn, SAME accuracy.

**Benchmark (verified):**

| Benchmark | Expensive | Accuracy | Budget | Accuracy | Savings |
|-----------|-----------|----------|--------|----------|---------|
| BFCL (Tools) | Opus | 72% | Qwen3 Next | 71% | **32x** |
| HotpotQA | Opus+Opus | 73% | Qwen3+gpt-oss | 71.3% | **21x** |
| MathQA | Opus+Opus | 98.5% | Ministral+Haiku | 94% | **118x** |

**3 Routing Strategies:**

```python
# See references/code-samples.py — Block 10: # Strategy 1: Length-based routing
```

**Implementation — intercept and route:**

```python
# See references/code-samples.py — Block 11: import os
```

**Luna integration:** Cron jobs (simple) → gemini-flash. Research (complex) → sonnet. Daily tasks → mimo-v2.5-pro.

## Cost Optimization Strategies

### 1. Model Routing

Route simple tasks to cheaper models:

```
Complex reasoning → Claude Sonnet ($3/$15 per 1M)
Simple classification → Claude Haiku ($0.25/$1.25 per 1M)
Data extraction → Gemini Flash ($0.10/$0.40 per 1M)
```

Savings: 60-90% on simple tasks.

### 2. Prompt Compression

Reduce input tokens:

| Technique | Savings | Quality Impact |
|-----------|---------|---------------|
| Remove filler words | 10-15% | None |
| Abbreviate context | 20-30% | Low |
| Summarize history | 40-60% | Medium |
| Use structured output | 10-20% | None |

### 3. Caching

Cache identical or similar requests:

```python
# See references/code-samples.py — Block 12: import hashlib
```

### 4. Batching

Batch multiple small requests:

```python
# See references/code-samples.py — Block 13: # BAD: 10 separate API calls
```

### 5. Structured Output

Use JSON mode to reduce output tokens:

```python
# See references/code-samples.py — Block 14: # Unstructured: ~200 tokens
```

## Cost per Task Type

| Task | Recommended Model | Est. Cost |
|------|------------------|-----------|
| Classification | Haiku/Flash | $0.001 |
| Summarization | Haiku/Sonnet | $0.005 |
| Code generation | Sonnet | $0.02 |
| Complex reasoning | Sonnet/Opus | $0.05 |
| Research synthesis | Sonnet | $0.10 |

## Cost Calculator

```python
# See references/code-samples.py — Block 15: def calculate_cost(model: str, input_tokens: int, output_tok
```

## Cost Optimization Decision Tree

```
Task received
  │
  ├─ Is it simple classification/extraction?
  │   └─ YES → Use Gemini Flash ($0.10/$0.40) or Claude Haiku ($0.25/$1.25)
  │
  ├─ Does it need complex reasoning?
  │   └─ YES → Use Claude Sonnet ($3/$15) or GPT-4o ($2.5/$10)
  │
  ├─ Is it code generation?
  │   └─ YES → Use Claude Sonnet ($3/$15)
  │
  ├─ Is it a long document?
  │   └─ YES → Summarize first, then process (saves input tokens)
  │
  └─ Is it a batch of similar tasks?
      └─ YES → Batch into single prompt (saves API calls)
```

## Caching Strategy

```python
# See references/code-samples.py — Block 16: import hashlib
```

## Monthly Budget Tracker

```python
# See references/code-samples.py — Block 17: def track_monthly_budget(budget_usd: float) -> dict:
```

## Pitfalls

1. Quality vs cost — cheapest model may produce poor results. Test quality before switching.
2. Hidden costs — system prompt, memory injection, tool calls all count as input tokens.
3. Cache invalidation — cached results may become stale. Set TTL for time-sensitive data.
4. Batch size limits — too many items in one prompt may exceed context window or reduce quality.
5. **Code samples** — full implementations in `references/code-samples.py`. SKILL.md keeps pseudocode for readability.
6. **Progressive disclosure** — load SKILL.md for overview, load references for implementation details.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Check current model costs
hermes status 2>/dev/null | grep -i model || echo "Check hermes status"
```

## LLM Provider Integration — Vilao.ai Pattern (2026-06)

Khi cần LLM API giá rẻ (VN-based, VND pricing, OpenAI-compatible):

```
Discovery: curl -s -o /dev/null -w "%{http_code}" -X POST -H "Authorization: Bearer <key>" -H "Content-Type: application/json" -d '{"model":"test","messages":[{"role":"user","content":"hi"}],"max_tokens":5}' https://api.vilao.ai/v1/chat/completions
```

Key patterns:
- **Endpoint discovery**: Try `api.<domain>/v1/chat/completions` (subdomain pattern, not main domain)
- **Combo routing**: Multiple models under one key, priority-based fallback
- **Cloudflare blocking**: Use `curl -H "User-Agent: Mozilla/5.0"` instead of Python urllib

Chi tiết: `references/vilao-api-integration.md`

## Honest Tool Evaluation Pattern

Khi user hỏi "tool X có ích không?" → đánh giá TRUNG THỰC:
1. Stack hiện tại cover bao nhiêu %?
2. Tool X thêm gì MỚI?
3. Tốc độ/chi phí so với hiện tại?
4. Có giải quyết vấn đề gì mới không?

→ Nếu <10% giá trị mới → nói thẳng "không cần thiết". KHÔNG oversell.


## Examples

```bash
# Trigger: skill_view(name='cost-aware-llm-pipeline')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- cost-report — weekly cost breakdown
- session-metrics — per-session token tracking
- ai-model-comparison — model selection guide

## Integration

- Works with other skills in the same category
- Can be chained with related workflows