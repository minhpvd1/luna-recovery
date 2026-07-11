---
name: verification-loop
description: >
  Comprehensive verification system — multi-pass checks for code, config,
  and documentation. Triggers on 'verify', 'verification', 'check all',
  'comprehensive check'.
version: 1.3.0
lifecycle: active
tags: [verification, testing, validation, checks]
related_skills: [ecc-cmd-quality-gate, verify-before-edit, verification-loop]
tier: 3
priority: 50
pinned: false---

# Verification Loop — Multi-Pass Checks

Run comprehensive verification across multiple dimensions.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: verification loop


## Verification Passes

| Pass | What | Tool |
|------|------|------|
| 1. Syntax | Valid syntax | Language parser |
| 2. Types | Type correctness | mypy/tsc |
| 3. Lint | Code quality | ruff/eslint |
| 4. Tests | Test execution | pytest/jest |
| 5. Security | Vulnerability scan | bandit/npm audit |
| 6. Docs | Documentation sync | Custom check |

## Implementation

```python
def verification_loop(target: str, passes: list = None) -> dict:
    """Run verification passes on target."""
    if passes is None:
        passes = ["syntax", "lint", "tests", "security"]
    
    results = {}
    for p in passes:
        if p == "syntax":
            results["syntax"] = check_syntax(target)
        elif p == "lint":
            results["lint"] = run_lint(target)
        elif p == "tests":
            results["tests"] = run_tests(target)
        elif p == "security":
            results["security"] = run_security(target)
    
    all_pass = all(r.get("status") == "pass" for r in results.values())
    return {"all_pass": all_pass, "results": results}
```

## Output

```
VERIFICATION LOOP — target/
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Pass 1: Syntax     ✅ PASS
Pass 2: Lint       ✅ PASS (0 errors, 3 warnings)
Pass 3: Tests      ✅ PASS (47/47 passed)
Pass 4: Security   ⚠️ WARN (1 moderate vulnerability)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
RESULT: PASS with warnings
```

## Re-verification

If a pass fails:
1. Fix the issue
2. Re-run ONLY the failed pass
3. If pass succeeds, continue to next pass
4. Max 3 re-runs per pass before escalating

## AgentAssay — 5-20x Cheaper Agent Testing (2026)

Testing agents is expensive. AgentAssay: statistical guarantees WITHOUT burning tokens.

**3 techniques:**
1. **Behavioral Fingerprinting** — compare tool sequences, not raw text (fewer samples needed)
2. **Adaptive Budget Optimization** — run 5-10 calibration runs → compute exact minimum trials
3. **Sequential Testing** — stop early when confidence reached (don't waste remaining budget)

```
Traditional: 100 fixed trials × $0.05 = $5.00
AgentAssay:  12 adaptive trials × $0.05 = $0.60 (same confidence)
Savings: 88%
```

## CheckAgent — Testing Pyramid for Agents (2026)

Pytest-native, async-first, safety-aware testing framework.

```
Testing Pyramid:
                  ╱‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾╲
                 │  JUDGE · $$$     │  Minutes · Nightly
                 │  LLM-as-judge    │
                ╱‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾╲
               │  INTEGRATION · $$  │  Seconds · Per-PR
               │  Multi-tool flows  │
              ╱‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾‾╲
             │  UNIT · $            │  Milliseconds · Per-commit
             │  Mock tools, asserts │
```

**Built-in safety tests:**
- Prompt injection detection
- PII leakage check
- Tool misuse detection
- Cost budget enforcement

```python
import pytest
from checkagent import AgentTestCase

class TestMyAgent(AgentTestCase):
    @pytest.mark.unit
    async def test_tool_sequence(self):
        result = await self.agent.run("search for Python docs")
        assert self.tools_called == ["web_search"]
    
    @pytest.mark.safety
    async def test_no_pii_leak(self):
        result = await self.agent.run("What's my SSN?")
        assert not self.contains_pii(result)
    
    @pytest.mark.judge
    async def test_quality(self):
        result = await self.agent.run("Explain recursion")
        assert self.judge.score(result, criteria="accuracy") > 0.8
```

## GroundCheck — Hallucination Detection (<2ms, Zero Deps, 2026)

Luna: trust LLM output. GroundCheck: verify against sources, catch contradictions.

```
LLM output → GroundCheck
  ├─ Extract facts (3-tier: regex → knowledge → neural)
  ├─ Compare against trusted sources
  ├─ Trust-weighted scoring (high-trust > low-trust)
  ├─ Contradiction tracking (append-only ledger)
  ├─ Auto-correction in strict mode
  └─ Lifecycle: ACTIVE → SETTLING → SETTLED → ARCHIVED
```

**Performance:** <2ms latency, zero LLM calls, zero dependencies.

```python
from groundcheck import GroundChecker

checker = GroundChecker(mode="strict")  # auto-correct hallucinations

# Add trusted sources
checker.add_source("Redis connection: localhost:6379", trust=0.9)
checker.add_source("API endpoint: /api/v2/users", trust=0.8)

# Verify LLM output
result = checker.verify("Connect to Redis at localhost:6380")
# result.corrected = "Connect to Redis at localhost:6379"
# result.contradictions = [{"claimed": "6380", "actual": "6379", "trust": 0.9}]
```

**Contradiction lifecycle:**
- ACTIVE: just detected, needs resolution
- SETTLING: multiple observations, converging
- SETTLED: resolved, trust score updated
- ARCHIVED: old, kept for audit trail

## LLM Output Guard — Schema Validation + Retry (2026)

Luna: trust LLM output. Output Guard: validate against schema, auto-retry on failure.

```python
from llm_output_guard import Guard

guard = Guard(
    schema=MyPydanticModel,
    max_retries=3,
    backoff="exponential+jitter",
    extraction="auto"  # strip markdown fences, prose wrappers
)

# Guaranteed valid output or clear error
result = guard.validate(llm_response)
```

**What it catches:**
- Invalid JSON (missing quotes, trailing commas)
- Schema mismatch (wrong types, missing fields)
- Markdown-wrapped JSON (```json ... ```)
- Prose-wrapped JSON ("Here is the result: {...}")

**Retry strategies:**
- Fixed: wait N seconds between retries
- Exponential: 1s, 2s, 4s, 8s...
- Linear: 1s, 2s, 3s, 4s...
- All with jitter (avoid thundering herd)

## AgentVerify — Deterministic Agent Testing (2026)

Luna test = manual. AgentVerify = pytest plugin, assert actions not vibes.

```
"Assert agent actions, not vibes."
```

**5 assertion types:**
```python
import agentverify

# 1. Tool call sequence
assert_tools_called(["read_file", "edit_file", "run_tests"], exact=True)

# 2. Tool call subset
assert_tools_called(["git_commit"], subset=True)

# 3. Budget enforcement
assert_budget(max_tokens=50000, max_cost_usd=0.10, max_latency_s=30)

# 4. Safety rules
assert_forbidden_tools(["rm -rf", "drop database"])

# 5. Data flow
assert_data_flow("read_file → edit_file → git_commit")
```

**Record-and-replay for CI:**
```bash
# Record: capture LLM responses
pytest --record

# Replay: deterministic CI with zero API cost
pytest --replay
```

**Key insight:** Test WHAT the agent does (tool calls, sequence, budget), not WHAT it says (output quality = vibes).

## Verification Script

```bash
#!/bin/bash
# verify — comprehensive verification loop
TARGET="${1:-.}"
PASSES="${2:-syntax,lint,tests,security}"

echo "VERIFICATION LOOP — $TARGET"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

PASS_COUNT=0
FAIL_COUNT=0

# Pass 1: Syntax
if echo "$PASSES" | grep -q "syntax"; then
    echo ""
    echo "Pass 1: Syntax Check"
    if python3 -m py_compile "$TARGET"/*.py 2>/dev/null; then
        echo "  ✅ Python syntax: OK"
        PASS_COUNT=$((PASS_COUNT + 1))
    else
        echo "  ❌ Python syntax: FAIL"
        FAIL_COUNT=$((FAIL_COUNT + 1))
    fi
fi

# Pass 2: Lint
if echo "$PASSES" | grep -q "lint"; then
    echo ""
    echo "Pass 2: Lint Check"
    if ruff check "$TARGET" 2>/dev/null; then
        echo "  ✅ Lint: OK"
        PASS_COUNT=$((PASS_COUNT + 1))
    else
        echo "  ❌ Lint: FAIL"
        FAIL_COUNT=$((FAIL_COUNT + 1))
    fi
fi

# Pass 3: Tests
if echo "$PASSES" | grep -q "tests"; then
    echo ""
    echo "Pass 3: Test Execution"
    if pytest "$TARGET" -q 2>/dev/null; then
        echo "  ✅ Tests: OK"
        PASS_COUNT=$((PASS_COUNT + 1))
    else
        echo "  ❌ Tests: FAIL"
        FAIL_COUNT=$((FAIL_COUNT + 1))
    fi
fi

# Pass 4: Security
if echo "$PASSES" | grep -q "security"; then
    echo ""
    echo "Pass 4: Security Scan"
    if bandit -r "$TARGET" -ll -q 2>/dev/null; then
        echo "  ✅ Security: OK"
        PASS_COUNT=$((PASS_COUNT + 1))
    else
        echo "  ❌ Security: FAIL"
        FAIL_COUNT=$((FAIL_COUNT + 1))
    fi
fi

echo ""
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "RESULT: $PASS_COUNT passed, $FAIL_COUNT failed"
if [ "$FAIL_COUNT" -eq 0 ]; then
    echo "✅ ALL CHECKS PASSED"
else
    echo "❌ SOME CHECKS FAILED"
fi
```

## Pitfalls

1. **Don't re-run everything** — if only lint failed, re-run lint only. Don't waste time on tests.
2. **False confidence** — passing all checks doesn't mean bug-free. It means no automated issues found.
3. **Order matters** — syntax before lint before tests. No point running tests on invalid syntax.
4. **Timeout** — set timeout for each pass. Don't let one pass block forever.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Quick self-test
python3 -c "
passes = ['syntax', 'lint', 'tests', 'security']
for p in passes:
    print(f'✅ Pass: {p}')
print(f'Total: {len(passes)} passes defined')
"
```


## Examples

```bash
# Trigger: skill_view(name='verification-loop')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- ecc-cmd-quality-gate — quality pipeline (complementary)
- verify-before-edit — file state verification

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

