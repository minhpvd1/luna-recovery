---
name: loop-engine-patterns
description: "7 loop engine patterns (2026): PEV+SelfCorrection, FaultTolerance Triangle, Verification Loop, No-Progress Detector, Ralph PRD Loop, Circuit Breaker+Dual Exit, Cross-Model Review. Agent loops that self-correct, retry, verify."
version: 1.2.0
tags: [loop-engine, self-correction, fault-tolerance, verification, agent-loop, react]
lifecycle: active
author: Luna
license: MIT
metadata:
  hermes:
    tags: [loop-engine, self-correction, fault-tolerance, verification]
    related_skills: [langchain-patterns, agent-harness-construction, simulate, luna-upgrade]
triggers:
  - "loop-engine-patterns"
  - "loop engine patterns"
tier: 3
priority: 50
pinned: false---

# Loop Engine Patterns — 3 Patterns Chôm Từ 25+ Sources (2026)

> "Agent không tự sửa = agent không tin được. Loop = cách agent tự tin."


## When to Use

- Task matches this skill's domain
- Need specialized approach for: loop engine patterns


## Nguồn Research

- GitHub: looper, AgentLoop, agent-flow, loop-agent, looplet, Nous, mc-ai, soothe, long-running-agent, react-agent, reAgent, self_correcting_rag, reasoning-loop, mcp-code-review-agent
- LangChain: fault-tolerance docs, thinking-in-langgraph, cycles docs, fault-tolerance blog
- Web: Callsphere (self-correction + agentic RAG), Medium, arXiv 2605.06737 (self-healing), bestaiweb, antigravitylab, aipatternbook, agntdev, shaneliuyx, rajatpandit
- Research date: 2026-06-08

## Khi nào dùng

- Task phức tạp cần plan → execute → validate → retry
- Tool calls cần fault tolerance (retry + timeout + circuit breaker)
- Code changes cần mandatory verification

## Khi nào KHÔNG dùng

- Task đơn giản 1 lần → skip
- Task đã có simulate engine → dùng simulate

---

## Pattern 1: PEV + SELF-CORRECTION LOOP

### Concept

Plan-Execute-Validate (PEV) với confidence scoring + feedback injection + auto-replan.
Từ: langgraph-plan-execute-validate, Callsphere self-correction, Medium self-correcting research agent.

### Loop Structure

```
Plan → Execute → Validate(score 0-1) → Router
  score ≥ threshold → next step
  score < threshold + retries left → retry + inject feedback
  retries exhausted → replan with failure context
  all limits hit → escalate/fail
```

### Luna Adaptation

```python
# pev_loop.py — Plan-Execute-Validate loop cho Luna
from dataclasses import dataclass, field
from typing import Any, Callable, Optional

@dataclass
class StepResult:
    step: str
    score: float  # 0.0 - 1.0
    attempts: int
    feedback: str
    output: Any = None

@dataclass
class PEVConfig:
    pass_threshold: float = 0.80
    max_retries: int = 2
    max_replans: int = 1

@dataclass
class PEVState:
    task: str
    plan: list = field(default_factory=list)
    current_step: int = 0
    step_results: list = field(default_factory=list)
    retry_count: int = 0
    replan_count: int = 0
    status: str = "planning"  # planning/executing/validating/complete/failed

class PEVLoop:
    def __init__(self, config: PEVConfig, planner: Callable, executor: Callable, validator: Callable):
        self.config = config
        self.planner = planner
        self.executor = executor
        self.validator = validator

    def run(self, task: str) -> PEVState:
        state = PEVState(task=task)

        # Plan
        state.plan = self.planner(task)
        state.status = "executing"

        while state.current_step < len(state.plan):
            step = state.plan[state.current_step]

            # Execute
            output = self.executor(step, state)

            # Validate
            score, feedback = self.validator(step, output, state)
            result = StepResult(step=step, score=score, attempts=state.retry_count + 1, feedback=feedback, output=output)
            state.step_results.append(result)

            # Router
            if score >= self.config.pass_threshold:
                # Pass → next step
                state.current_step += 1
                state.retry_count = 0
                state.status = "executing"
            elif state.retry_count < self.config.max_retries:
                # Retry with feedback injection
                state.retry_count += 1
                state.status = "executing"
            elif state.replan_count < self.config.max_replans:
                # Replan with failure context
                state.replan_count += 1
                state.retry_count = 0
                state.plan = self.planner(state.task, failure_context=feedback)
                state.current_step = 0
                state.status = "planning"
            else:
                # All limits exhausted
                state.status = "failed"
                break
        else:
            state.status = "complete"

        return state

# Self-Correction Enhancement
class SelfCorrectionMixin:
    """Thêm reflection + diversity check vào PEV loop."""

    def reflect(self, output: str, errors: list) -> str:
        """Reflect on errors → generate corrective feedback."""
        if not errors:
            return output
        # Tạo feedback cụ thể từ errors
        feedback_parts = []
        for err in errors:
            feedback_parts.append(f"ISSUE: {err}")
        return f"Previous attempt had issues:\n" + "\n".join(feedback_parts) + "\nPlease fix these specific issues."

    def diversity_check(self, outputs: list) -> bool:
        """Check nếu outputs giống nhau → escalate ngay."""
        if len(outputs) < 2:
            return True  # OK
        # So sánh 2 output gần nhất
        last_two = outputs[-2:]
        if last_two[0] == last_two[1]:
            return False  # Same output = stuck
        return True  # Different = progressing
```

### Rules

1. Confidence score PHẢI từ validator, KHÔNG từ generator
2. Feedback injection PHẢI cụ thể ("Missing X" không phải "Try again")
3. Diversity check: nếu 2 lần ra giống nhau → escalate
4. Max 3 retries (empirical sweet spot, <5% improvement sau 3)
5. Audit trail: MỌI attempt được lưu

---

## Pattern 2: FAULT TOLERANCE TRIANGLE

### Concept

3 composable primitives cho tool calls: Retry + Timeout + Error Handler.
Từ: LangGraph fault-tolerance docs + blog, bestaiweb, antigravitylab.

### Structure

```
Tool call → RetryPolicy (exponential backoff + jitter)
         → TimeoutPolicy (run_timeout + idle_timeout)
         → error_handler (compensation after retries exhausted)

Order: timeout → retry → error handler (fixed)
```

### Luna Adaptation

```python
# fault_tolerance.py — Retry + Timeout + Circuit Breaker cho Luna
import time
import random
from dataclasses import dataclass
from typing import Callable, Any, Optional
from enum import Enum

class CircuitState(Enum):
    CLOSED = "closed"      # Normal operation
    OPEN = "open"          # Failing, reject calls
    HALF_OPEN = "half_open"  # Testing recovery

@dataclass
class RetryPolicy:
    max_attempts: int = 3
    initial_interval: float = 1.0
    backoff_factor: float = 2.0
    max_interval: float = 30.0
    jitter: bool = True
    retry_on: tuple = (Exception,)

    def get_delay(self, attempt: int) -> float:
        delay = min(self.initial_interval * (self.backoff_factor ** attempt), self.max_interval)
        if self.jitter:
            delay *= (0.7 + random.random() * 0.6)  # 30% jitter
        return delay

@dataclass
class TimeoutPolicy:
    run_timeout: float = 30.0  # seconds
    idle_timeout: float = 10.0

@dataclass
class CircuitBreaker:
    failure_threshold: int = 5
    recovery_timeout: float = 60.0  # seconds
    state: CircuitState = CircuitState.CLOSED
    failure_count: int = 0
    last_failure_time: float = 0

    def can_execute(self) -> bool:
        if self.state == CircuitState.CLOSED:
            return True
        if self.state == CircuitState.OPEN:
            if time.time() - self.last_failure_time > self.recovery_timeout:
                self.state = CircuitState.HALF_OPEN
                return True
            return False
        return True  # HALF_OPEN

    def record_success(self):
        self.failure_count = 0
        self.state = CircuitState.CLOSED

    def record_failure(self):
        self.failure_count += 1
        self.last_failure_time = time.time()
        if self.failure_count >= self.failure_threshold:
            self.state = CircuitState.OPEN

class FaultTolerantExecutor:
    def __init__(self, retry: RetryPolicy = None, timeout: TimeoutPolicy = None, circuit: CircuitBreaker = None):
        self.retry = retry or RetryPolicy()
        self.timeout = timeout or TimeoutPolicy()
        self.circuit = circuit or CircuitBreaker()

    def execute(self, fn: Callable, *args, **kwargs) -> Any:
        """Execute with retry + timeout + circuit breaker."""
        if not self.circuit.can_execute():
            raise Exception(f"Circuit breaker OPEN — service degraded")

        last_error = None
        for attempt in range(self.retry.max_attempts):
            try:
                result = fn(*args, **kwargs)
                self.circuit.record_success()
                return result
            except self.retry.retry_on as e:
                last_error = e
                self.circuit.record_failure()
                if attempt < self.retry.max_attempts - 1:
                    delay = self.retry.get_delay(attempt)
                    time.sleep(delay)

        raise last_error
```

### Rules

1. Retry PHẢI có max_attempts (KHÔNG unlimited)
2. Backoff PHẢI có jitter (tránh thundering herd)
3. Circuit breaker: 5 failures → open → 60s cooldown → half-open
4. Error handler chỉ chạy SAU KHI retries exhausted
5. Idempotency: retried operations PHẢI same outcome

---

## Pattern 3: VERIFICATION LOOP

### Concept

Mandatory verification sau MỌI code change. "Agent confidence ≠ correctness."
Từ: aipatternbook, affaan-m/ECC, shaneliuyx curriculum.

### Structure

```
Change → Test → Inspect → Iterate
Fast checks first (lint) → slow checks later (tests) → full verify (simulate)
```

### Luna Adaptation

```python
# verification.py — Mandatory verification loop cho Luna
from dataclasses import dataclass
from typing import Callable, Optional
from enum import Enum

class VerifyLevel(Enum):
    LINT = "lint"        # Fast: syntax, format
    TEST = "test"        # Medium: unit tests
    FULL = "full"        # Slow: integration + simulation

@dataclass
class VerifyResult:
    level: VerifyLevel
    passed: bool
    errors: list
    duration_ms: float

class VerificationLoop:
    def __init__(self, linter: Callable = None, tester: Callable = None, simulator: Callable = None):
        self.linter = linter
        self.tester = tester
        self.simulator = simulator
        self.results: list = []

    def verify(self, change_description: str, max_iterations: int = 3) -> tuple[bool, list]:
        """Run verification loop. Returns (all_passed, results)."""
        for iteration in range(max_iterations):
            # Level 1: Lint (fast)
            if self.linter:
                result = self._run_level(VerifyLevel.LINT, self.linter, change_description)
                self.results.append(result)
                if not result.passed:
                    continue  # Fix and retry

            # Level 2: Test (medium)
            if self.tester:
                result = self._run_level(VerifyLevel.TEST, self.tester, change_description)
                self.results.append(result)
                if not result.passed:
                    continue

            # Level 3: Full (slow)
            if self.simulator:
                result = self._run_level(VerifyLevel.FULL, self.simulator, change_description)
                self.results.append(result)
                if not result.passed:
                    continue

            return True, self.results  # All passed

        return False, self.results  # Max iterations reached

    def _run_level(self, level: VerifyLevel, fn: Callable, desc: str) -> VerifyResult:
        import time
        start = time.time()
        try:
            passed, errors = fn(desc)
            duration = (time.time() - start) * 1000
            return VerifyResult(level=level, passed=passed, errors=errors, duration_ms=duration)
        except Exception as e:
            duration = (time.time() - start) * 1000
            return VerifyResult(level=level, passed=False, errors=[str(e)], duration_ms=duration)
```

### Rules

1. Verify là MANDATORY, KHÔNG optional
2. Fast checks TRƯỚC, slow checks SAU
3. Max 3 iterations (nếu fail 3 lần → escalate)
4. "Agent confidence ≠ correctness" — LUÔN verify
5. Scope calibration: lint mọi lúc, test khi code change, simulate khi major change

---

## Pattern 5: RALPH PRD LOOP (2026)

### Concept

PRD (Product Requirements Document) drives the autonomous loop. Each user story = 1 iteration.
From: snarktank/ralph (20K⭐), Geoffrey Huntley's Ralph Wiggum technique.

### Flow

```
PRD (prd.json) → Loop:
  1. Pick highest-priority story where passes=false
  2. Implement that single story (fresh context)
  3. Run quality checks (typecheck, tests)
  4. Commit if checks pass
  5. Update prd.json → passes=true
  6. Append learnings to progress.txt
  7. Repeat until all passes=true or max iterations
```

### Key Files

| File | Purpose |
|------|---------|
| `prd.json` | User stories with `passes` status |
| `progress.txt` | Append-only learnings (cross-iteration memory) |
| Git history | Actual code state |

### Luna Adaptation

```python
# ralph_loop.py — PRD-driven autonomous loop
import json
from dataclasses import dataclass, field
from pathlib import Path

@dataclass
class UserStory:
    id: str
    description: str
    acceptance: list
    priority: int = 0
    passes: bool = False

@dataclass
class RalphState:
    stories: list = field(default_factory=list)
    progress: list = field(default_factory=list)
    iteration: int = 0

class RalphLoop:
    def __init__(self, prd_path: str, max_iterations: int = 10):
        self.prd_path = Path(prd_path)
        self.max_iterations = max_iterations
        self.state = self._load_prd()

    def _load_prd(self) -> RalphState:
        """Load PRD and initialize state."""
        with open(self.prd_path) as f:
            data = json.load(f)
        stories = [UserStory(**s) for s in data.get("stories", [])]
        return RalphState(stories=stories)

    def _next_story(self) -> UserStory | None:
        """Pick highest-priority incomplete story."""
        incomplete = [s for s in self.state.stories if not s.passes]
        if not incomplete:
            return None
        return min(incomplete, key=lambda s: s.priority)

    def _save_progress(self, learnings: str):
        """Append learnings to progress.txt (never overwrite)."""
        with open("progress.txt", "a") as f:
            f.write(f"\n## Iteration {self.state.iteration}\n{learnings}\n")

    def _update_prd(self):
        """Save updated passes status back to prd.json."""
        with open(self.prd_path) as f:
            data = json.load(f)
        for story in data["stories"]:
            for s in self.state.stories:
                if s.id == story["id"]:
                    story["passes"] = s.passes
        with open(self.prd_path, "w") as f:
            json.dump(data, f, indent=2)

    def run(self):
        """Main Ralph loop."""
        while self.state.iteration < self.max_iterations:
            story = self._next_story()
            if not story:
                break  # All stories pass

            self.state.iteration += 1
            # Fresh context each iteration
            # 1. Implement story
            # 2. Run quality checks
            # 3. If pass: story.passes = True
            # 4. Append learnings to progress.txt
            # 5. Update prd.json

            self._update_prd()
```

### Rules

1. Fresh context each iteration (avoid context pollution)
2. progress.txt = append-only (never overwrite learnings)
3. prd.json updated after each story completion
4. Max iterations = safety limit
5. Git history = actual code state (memory via filesystem)

### When to Use

- Multi-feature projects with clear requirements
- Tasks that can be decomposed into independent stories
- When you want structured progress tracking

---

## Pattern 6: CIRCUIT BREAKER + DUAL EXIT (2026)

### Concept

Dual-condition exit gate prevents both premature stops AND infinite loops.
From: frankbria/ralph-claude-code (9.4K⭐), 784 tests, production-grade.

### Components

```
┌─────────────────────────────────────────────────┐
│ 1. DUAL EXIT GATE                               │
│    completion_indicators accumulate             │
│    BUT only exit when EXIT_SIGNAL=true          │
│                                                 │
│ 2. CIRCUIT BREAKER                              │
│    5 consecutive completions → force stop       │
│                                                 │
│ 3. RATE LIMITER                                 │
│    100 calls/hour, configurable reset           │
│                                                 │
│ 4. RESPONSE ANALYZER                            │
│    Semantic understanding + error filtering     │
│                                                 │
│ 5. SESSION MANAGEMENT                           │
│    --resume flag, 24h expiration                │
│                                                 │
│ 6. METRICS                                      │
│    JSON Lines per-loop tracking                 │
└─────────────────────────────────────────────────┘
```

### Luna Adaptation

```python
# circuit_breaker_loop.py — Dual exit + circuit breaker
from dataclasses import dataclass, field
from datetime import datetime, timedelta
from enum import Enum
import json

class LoopState(Enum):
    RUNNING = "running"
    COMPLETING = "completing"  # Has completion signals but not exit signal
    COMPLETE = "complete"
    CIRCUIT_OPEN = "circuit_open"
    RATE_LIMITED = "rate_limited"

@dataclass
class DualExitGate:
    """Requires BOTH completion indicators AND explicit EXIT_SIGNAL."""
    completion_indicators: int = 0
    exit_signal: bool = False
    circuit_threshold: int = 5  # Force stop after N completions

    def check(self) -> tuple[bool, str]:
        # Circuit breaker: force stop after N consecutive completions
        if self.completion_indicators >= self.circuit_threshold:
            return True, "CIRCUIT_BREAKER: 5 consecutive completions"

        # Dual gate: need BOTH signals
        if self.completion_indicators > 0 and self.exit_signal:
            return True, "DUAL_GATE: completion + exit signal"

        return False, "CONTINUE"

    def record_completion(self, is_exit_signal: bool = False):
        self.completion_indicators += 1
        if is_exit_signal:
            self.exit_signal = True

    def reset(self):
        """Reset on genuine progress."""
        self.completion_indicators = 0
        self.exit_signal = False

@dataclass
class RateLimiter:
    max_calls: int = 100
    window_hours: float = 1.0
    calls: list = field(default_factory=list)

    def can_proceed(self) -> bool:
        now = datetime.now()
        cutoff = now - timedelta(hours=self.window_hours)
        self.calls = [t for t in self.calls if t > cutoff]
        return len(self.calls) < self.max_calls

    def record(self):
        self.calls.append(datetime.now())

@dataclass
class MetricsTracker:
    """JSON Lines per-loop metrics."""
    iterations: int = 0
    total_tokens: int = 0
    total_cost: float = 0.0
    errors: list = field(default_factory=list)

    def record_iteration(self, tokens: int, cost: float, success: bool):
        self.iterations += 1
        self.total_tokens += tokens
        self.total_cost += cost
        entry = {
            "iteration": self.iterations,
            "tokens": tokens,
            "cost": cost,
            "success": success,
            "timestamp": datetime.now().isoformat()
        }
        with open("loop-metrics.jsonl", "a") as f:
            f.write(json.dumps(entry) + "\n")
```

### Dual Exit Logic

```
Iteration N:
  1. Execute task
  2. Analyze response
  3. If looks complete → completion_indicators += 1
  4. If explicit EXIT_SIGNAL → exit_signal = true
  5. Check gate:
     - circuit_breaker (5 completions) → STOP
     - dual_gate (completions + exit) → STOP
     - neither → CONTINUE
  6. If no genuine progress → don't reset counters
```

### Rules

1. Dual-condition prevents premature stops (completion without exit signal = keep working)
2. Circuit breaker prevents infinite loops (5 completions = force stop)
3. Rate limiter prevents API abuse (100 calls/hour default)
4. Metrics track every iteration (JSON Lines for analysis)
5. Session resume preserves context across restarts
6. Log rotation prevents disk bloat (10MB max, 4 archives)

---

## Pattern 7: CROSS-MODEL REVIEW (2026)

### Concept

Executor writes code. Different model reviews it. Blind review = no author bias.
From: wanshuiyin/ARIS (12.4K⭐), HuggingFace #1 Paper of the Day.

### Architecture

```
Executor (Claude Code)          Reviewer (External LLM)
┌────────────────────┐         ┌────────────────────┐
│ Write code          │         │ Read code           │
│ Run tests           │ ──────→ │ Critical review     │
│ Generate output     │ (blind) │ Security check      │
└────────────────────┘         │ Quality gate        │
                               └────────────────────┘
                                      │
                                      ▼
                               GO / NO-GO / Rework
```

### Self-Evolution (Meta-Optimize)

```
1. Analyze session logs
2. Identify patterns (what worked, what failed)
3. Propose patches to SKILL.md files
4. Apply patches
5. Verify improvements
```

### Rules

1. Reviewer NEVER sees executor's intermediate output (blind review)
2. Different model for reviewer (eliminates same-model bias)
3. GO/NO-GO decision = binary (no "maybe")
4. Self-evolution: analyze logs → patch skills → verify
5. Research Wiki: persistent knowledge base across sessions

---

## Pattern 4: NO-PROGRESS DETECTOR (2026)

### Concept
If agent's plan/summary hasn't changed in N steps → stop and escalate. Prevents infinite loops.

```python
class NoProgressDetector:
    def __init__(self, window=3):
        self.history = []
        self.window = window
    
    def check(self, current_state: str) -> bool:
        """Returns True if progress detected, False if stuck."""
        self.history.append(hash(current_state))
        if len(self.history) < self.window:
            return True  # Not enough data
        recent = self.history[-self.window:]
        if len(set(recent)) == 1:
            return False  # All identical = stuck
        return True  # Different = progressing
```

**Luna use case:** Khi chạy loop mà output không thay đổi qua 3 lần → dừng lại, báo HM.


## Examples

```bash
# Trigger: skill_view(name='loop-engine-patterns')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- agentic-engineering (Generator-Evaluator Harness — separate doer from judge)
- error-recovery-patterns — Typed Error, Saga Compensation, Graceful Degradation
- agent-harness-construction — 16 harness patterns
- simulate — simulation engine
- luna-upgrade — upgrade pipeline
- goal-re-injection — goal persistence across turns (Ralph progress.txt pattern)
- autonomous-loops — sequential pipeline, infinite loop, Ralphinho DAG
- luna-evolution-loop — apply circuit breaker + dual exit pattern
- chom — cross-model review pattern from ARIS
- deerflow-patterns — context summarization for long loops

## Pitfalls

1. **Blind retry ≠ self-correction** — Phải có DIAGNOSIS, không chỉ retry
2. **Infinite loops** — LUÔN có max_iterations + circuit breaker
3. **Diversity check** — Nếu retry ra output giống → escalate ngay
4. **Confidence từ validator** — KHÔNG từ generator (self-assessment unreliable)
5. **Timeout async-only** — TimeoutPolicy chỉ work với async nodes (LangGraph limitation)
6. **Circuit breaker cooldown** — Quá ngắn = false positive, quá dài = slow recovery. 60s default.
7. **No-progress = hard stop** — KHÔNG retry khi stuck. Dừng + báo cáo.
8. **Verification is mandatory** — "Agent confidence ≠ correctness." LUÔN verify.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.
9. **Dual exit prevents premature stop** — completion signals alone KHÔNG đủ. Phải có explicit EXIT_SIGNAL.
10. **Circuit breaker ≠ max_iterations** — breaker fires on consecutive completions, not total count. Agent completing 5 times in a row = something is off.
11. **progress.txt = append-only** — KHÔNG overwrite. Learnings accumulate across iterations.
12. **Cross-model reviewer = blind** — Reviewer KHÔNG thấy executor's intermediate output. Final output only.
13. **Ralph fresh context** — Mỗi iteration = fresh context window. Memory qua filesystem (prd.json + progress.txt), KHÔNG qua context accumulation.

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

# Verify: skill loaded successfully if this section appears.
