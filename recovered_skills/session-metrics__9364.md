---
name: session-metrics
description: >
  Lightweight token/cost/error tracking from session logs. Track per-session
  token usage, tool failure rates, skill usage frequency. Triggers on
  'session metrics', 'token usage', 'cost tracking', 'tool stats'.
version: 1.2.0
lifecycle: active
tags: [metrics, tokens, cost, observability, tracking]
related_skills: [cost-report, luna-evolution-loop, capability-assessment]
tier: 3
priority: 50
pinned: false---

# Session Metrics — Lightweight Observability

> "Traces show individual requests. Metrics show aggregate trends." — OpenTelemetry GenAI


## When to Use

- Task matches this skill's domain
- Need specialized approach for: session metrics


## Metrics Tracked

### Per Session

| Metric | Description | Source |
|--------|-------------|--------|
| Input tokens | Total tokens sent to model | API response |
| Output tokens | Total tokens received | API response |
| Total cost | Estimated cost in USD | token × price |
| Tool calls | Number of tool invocations | session log |
| Tool failures | Failed tool calls | session log |
| Skills loaded | Which skills were loaded | skill_view calls |
| Duration | Session start to end | timestamps |

### Aggregate (across sessions)

| Metric | Description |
|--------|-------------|
| Avg tokens/session | Rolling 7-day average |
| Cost/day | Daily total cost |
| Top failing tools | Tools with highest failure rate |
| Top used skills | Most frequently loaded skills |
| Error patterns | Recurring error types |

## Token Cost Estimation

```python
# Approximate costs (USD per 1M tokens)
MODEL_COSTS = {
    "claude-sonnet-4": {"input": 3.0, "output": 15.0},
    "claude-haiku": {"input": 0.25, "output": 1.25},
    "gpt-4o": {"input": 2.5, "output": 10.0},
    "gemini-2.0-flash": {"input": 0.1, "output": 0.4},
}

def estimate_cost(model, input_tokens, output_tokens):
    costs = MODEL_COSTS.get(model, {"input": 3.0, "output": 15.0})
    return (input_tokens * costs["input"] + output_tokens * costs["output"]) / 1_000_000
```

## Implementation

```python
#!/usr/bin/env python3
"""Session metrics extractor from Hermes session logs."""
import json
from pathlib import Path
from datetime import datetime, timedelta

SESSIONS_DIR = Path.home() / ".hermes/sessions"

def extract_session_metrics(session_id: str) -> dict:
    """Extract metrics from a session log file."""
    session_file = SESSIONS_DIR / f"{session_id}.json"
    if not session_file.exists():
        return {"error": "session not found"}
    
    data = json.loads(session_file.read_text())
    
    metrics = {
        "session_id": session_id,
        "input_tokens": 0,
        "output_tokens": 0,
        "tool_calls": 0,
        "tool_failures": 0,
        "skills_loaded": [],
        "duration_seconds": 0,
    }
    
    for msg in data.get("messages", []):
        if msg.get("role") == "assistant":
            usage = msg.get("usage", {})
            metrics["input_tokens"] += usage.get("input_tokens", 0)
            metrics["output_tokens"] += usage.get("output_tokens", 0)
        
        if msg.get("type") == "tool_call":
            metrics["tool_calls"] += 1
            if msg.get("error"):
                metrics["tool_failures"] += 1
        
        if msg.get("type") == "skill_view":
            skill_name = msg.get("skill_name")
            if skill_name and skill_name not in metrics["skills_loaded"]:
                metrics["skills_loaded"].append(skill_name)
    
    return metrics

def aggregate_metrics(days: int = 7) -> dict:
    """Aggregate metrics across recent sessions."""
    cutoff = datetime.now() - timedelta(days=days)
    total_input = 0
    total_output = 0
    total_cost = 0
    tool_stats = {}
    
    for session_file in SESSIONS_DIR.glob("*.json"):
        try:
            data = json.loads(session_file.read_text())
            # ... aggregate logic
        except:
            pass
    
    return {
        "period_days": days,
        "total_input_tokens": total_input,
        "total_output_tokens": total_output,
        "estimated_cost_usd": total_cost,
    }
```

## Agent-Trace — strace for AI Agents (2026)

Luna: blind on what agent did. Agent-trace: capture EVERY tool call, prompt, response.

```
Agent session → agent-trace captures:
  ├─ Every tool call (name, params, result, duration)
  ├─ Every prompt and response
  ├─ Decision points (why agent chose this path)
  ├─ Error recovery (what failed, how fixed)
  ├─ File operations (read, write, delete)
  └─ Actual commands run

Export to: Datadog, Honeycomb, New Relic, Splunk
```

**Zero dependencies** — pure Python stdlib.

```bash
# Install
pip install agent-strace

# Capture session
agent-strace capture --session my-session

# Replay session
agent-strace replay --session my-session

# Diff two sessions
agent-trace diff --session-a v1 --session-b v2

# Export to Datadog
agent-trace export --format datadog --session my-session
```

**Use cases:**
- Debug: "Why did agent call web_search 3 times?"
- Audit: "What files did agent modify?"
- Reproduce: "Replay exact same steps"
- Diff: "What changed between v1 and v2?"

## AgentTelemetry — 9 Agent-Specific Spans (OpenTelemetry, 2026)

Luna metrics = basic token counting. AgentTelemetry = full observability with 9 span kinds.

**9 Agent-Specific Span Kinds:**
```
AGENT        — top-level agent execution
LLM_CALL     — individual model calls (input/output tokens, latency)
TOOL_CALL    — tool executions (name, params, result, duration)
PLANNING     — planning phase (strategy selection, decomposition)
REASONING    — reasoning steps (chain-of-thought, reflection)
RETRIEVAL    — memory/RAG retrieval (query, results, relevance)
GUARD_RAIL   — safety checks (passed/blocked, reason)
DELEGATION   — sub-agent delegation (parent→child)
MEMORY       — memory operations (store, retrieve, consolidate)
```

**3 Privacy Levels:**
- NONE: structural spans only (what happened, no content)
- METADATA_ONLY: + parameters, no sensitive data
- FULL: + content capture (debugging only)

**4 Analysis Modules:**
1. Anomaly detection: unusual patterns in tool calls, latency spikes
2. Cost aggregation: per-task, per-model, per-session breakdown
3. Decision attribution: which step caused the final answer?
4. Hallucination tracing: trace unsupported claims back to source

```python
from agenttelem import AgentTracer

tracer = AgentTracer(privacy="METADATA_ONLY")

with tracer.span("AGENT", name="luna-session") as root:
    with tracer.span("PLANNING") as plan:
        strategy = plan_task(query)
    
    with tracer.span("TOOL_CALL", tool="web_search") as tool:
        results = web_search(query)
    
    with tracer.span("LLM_CALL", model="mimo-v2.5-pro") as llm:
        response = llm_call(results)

# Export to Jaeger, Grafana, Datadog
tracer.export("http://localhost:4318")
```

## Cost Optimization Tips

1. **Load skills on-demand** — don't preload all skills. Each loaded skill = tokens consumed.
2. **Use compact mode** — `browser_snapshot(full=false)` saves tokens vs `full=true`.
3. **Consolidate tool calls** — `execute_code` with multiple operations < multiple individual tool calls.
4. **Compress context** — use `context-compression-protocol` for long sessions.
5. **Choose cheaper models** — route simple tasks to cheaper models when possible.

## Pitfalls

1. **Token counts may be estimates** — API providers round token counts. Don't rely on exact numbers for billing.
2. **Cost varies by provider** — same model may have different prices on different providers. Use actual provider pricing.
3. **Session logs may be compressed** — older sessions get compressed by `session-compress` cron job. Metrics extraction needs decompression.
4. **Tool failure ≠ tool error** — a tool that returns an error message but exits 0 is not a failure. Check both exit code and error content.
5. **Skill loading overhead** — `skill_view` itself consumes tokens. Track skill loading cost separately from task execution cost.
6. **Multi-turn accumulation** — long sessions accumulate significant tokens. Set alerts for sessions > 50K tokens.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Check sessions directory
ls ~/.hermes/sessions/ 2>/dev/null | head -5
echo "Session count: $(ls ~/.hermes/sessions/*.json 2>/dev/null | wc -l)"

# Quick metrics test
python3 -c "
from pathlib import Path
sessions = list(Path.home().joinpath('.hermes/sessions').glob('*.json'))
print(f'✅ {len(sessions)} session files found')
if sessions:
    import json
    data = json.loads(sessions[0].read_text())
    print(f'✅ Sample session has {len(data.get(\"messages\", []))} messages')
"
```


## Examples

```bash
# Trigger: skill_view(name='session-metrics')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- cost-report — weekly cost breakdown by provider/gateway
- luna-evolution-loop — uses metrics to identify optimization opportunities
- capability-assessment — system-wide capability scoring

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

