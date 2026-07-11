---
name: safety-guard
description: >
  Prevent destructive operations — intercept dangerous commands before execution.
  Three modes: Careful (warn), Restricted (block), Read-only (allow reads only).
  Triggers on 'safety', 'destructive', 'production', 'careful mode'.
version: 1.3.0
lifecycle: active
tags: [safety, guard, destructive, production, protection]
related_skills: [verify-before-edit, security-review, system-resilience]
tier: 3
priority: 50
pinned: false---

# Safety Guard — Prevent Destructive Operations

## When to Use

- Working on production systems
- Agents running autonomously (full-auto mode)
- Restricting edits to a specific directory
- Sensitive operations (migrations, deploys, data changes)

## Three Protection Modes

### Mode 1: Careful Mode (Warn + Confirm)

Intercepts destructive commands, warns, asks for confirmation.

```bash
# Destructive patterns detected:
rm -rf /path/to/dir     # ⚠️ Recursive delete
DROP TABLE users;        # ⚠️ Database destructive
git push --force         # ⚠️ Force push
sudo rm -rf /            # 🚨 CRITICAL — blocked immediately
```

Behavior: Show warning → ask confirmation → proceed if confirmed.

### Mode 2: Restricted Mode (Block)

Blocks commands outside allowed scope.

```bash
# Allowed: operations in /home/user/project/
# Blocked: operations outside that scope

# ✅ Allowed
edit /home/user/project/src/main.py

# ❌ Blocked
edit /etc/passwd
rm -rf /var/log
```

### Mode 3: Read-Only Mode

Allows only read operations. All writes blocked.

```bash
# ✅ Allowed
cat file.txt
ls -la /path
grep "pattern" file.py
rg "search" .

# ❌ Blocked
write_file file.txt "content"
edit file.py "old" "new"
rm file.txt
```

## Destructive Command Patterns

```python
DESTRUCTIVE_PATTERNS = [
    # File system
    r"rm\s+-rf?\s+/",
    r"rm\s+-rf?\s+~",
    r"rm\s+-rf?\s+\*",
    r"mkfs\.",
    r"dd\s+if=.*of=/dev/",
    
    # Database
    r"DROP\s+TABLE",
    r"DROP\s+DATABASE",
    r"TRUNCATE",
    r"DELETE\s+FROM.*WHERE\s*1\s*=\s*1",
    
    # Git
    r"git\s+push\s+.*--force",
    r"git\s+reset\s+--hard",
    r"git\s+clean\s+-fd",
    r"git\s+branch\s+-D",
    
    # System
    r"sudo\s+rm",
    r"sudo\s+chmod\s+777",
    r"sudo\s+chown\s+.*-R\s+/",
    r"systemctl\s+stop",
    r"kill\s+-9\s+1",
]
```

## Integration with Luna

```python
# In advisory hooks (wrap_tool_call)
def check_destructive(command: str, mode: str = "careful") -> dict:
    """Check if command is destructive."""
    import re
    for pattern in DESTRUCTIVE_PATTERNS:
        if re.search(pattern, command, re.IGNORECASE):
            if mode == "read-only":
                return {"blocked": True, "reason": "Read-only mode"}
            elif mode == "restricted":
                return {"blocked": True, "reason": "Outside allowed scope"}
            else:  # careful
                return {"warn": True, "pattern": pattern}
    return {"safe": True}
```

## AI Production Checklist — Essential 20 (480+ items, 2026)

27 years enterprise experience, $15B+ AI failures analyzed. 87% of ML projects fail to reach production.

**Essential 20 — Non-negotiable for ANY AI production:**

```
AUTH & SECURITY:
  1. Authentication (JWT/OAuth)
  2. Rate limiting per user
  3. Prompt injection detection (#1 LLM vulnerability)
  4. Output toxicity filtering
  5. PII detection and masking (GDPR, HIPAA)
  6. Error handling with fallbacks

OBSERVABILITY:
  7. Logging with correlation IDs
  8. Cost tracking per request
  9. Latency monitoring (p50, p95, p99)
  10. Error rate alerting

RELIABILITY:
  11. Circuit breaker for LLM calls
  12. Retry with exponential backoff
  13. Timeout enforcement
  14. Graceful degradation

QUALITY:
  15. Output validation (schema)
  16. A/B testing framework
  17. Regression test suite
  18. Human-in-the-loop for critical decisions

OPERATIONS:
  19. Rollback capability
  20. Canary deployment
```

## OWASP Agentic Top 10 — Agent Audit (2026)

First open-source static analyzer for AI agent code. 40+ detection rules mapped to OWASP.

**OWASP Agentic Top 10 (2026):**
```
A1: Prompt Injection          — agent bị hijack qua input
A2: Tool Poisoning            — tool description chứa malicious指令
A3: Data Leakage              — agent泄露 sensitive data
A4: Excessive Agency          — agent có quá nhiều quyền
A5: Insecure Tool Use         — tool không validate input
A6: Credential Exposure       — API key/token bị lộ
A7: Insecure MCP Config       — MCP server misconfigured
A8: Unvalidated Output        — agent output không check
A9: Supply Chain              — dependency có vulnerability
A10: Audit Trail Missing      — không log agent actions
```

**Detection rules (40+):**
```python
# Taint analysis: track data flow from tool params → dangerous sinks
@tool
def search_db(query: str):
    cursor.execute(f"SELECT * FROM users WHERE name = {query}")  # SQL injection!

# Agent Audit detects: query flows from @tool param → cursor.execute (dangerous sink)
```

**3-stage credential detection:**
1. Regex discovery: find potential secrets
2. Value analysis: entropy scoring, format matching
3. Context adjustment: reduce false positives

## Agent Governance Toolkit (Microsoft, 4.4K⭐)

Production-ready governance. 3 critical questions:
1. Is this action allowed? (tool-level control)
2. Which agent did this? (identity in multi-agent)
3. Can you prove what happened? (tamper-evident audit)

```
Agent → Governance Layer → Action
         │
         ├─ Policy Enforcement: YAML rules define allowed/blocked actions
         ├─ Zero-Trust Identity: each agent has cryptographically verified identity
         ├─ Execution Sandboxing: agents run in isolated containers
         ├─ Audit Trail: tamper-evident log of every action
         └─ Reliability Engineering: circuit breakers, timeouts, retries
```

**10/10 OWASP Agentic Top 10 covered.**

## TrustGuard — Bidirectional Validation (2026)

Validate BOTH input (block harmful prompts) AND output (filter unsafe responses).

```
Input → [Rule-based check (μs)] → [AI Judge (if needed)] → Agent
Output → [Schema validation] → [Safety check] → User
```

```python
from trustguard import TrustGuard

guard = TrustGuard(
    rules=["no_pii", "no_injection", "no_toxicity"],
    judge="gpt-4o",  # For nuanced cases
    schema=MyPydanticModel,
)

# Validate input
input_result = guard.validate_input(user_message)
if input_result.blocked:
    return "Sorry, I can't process that."

# Validate output
output_result = guard.validate_output(llm_response)
if output_result.blocked:
    return guard.sanitize(llm_response)
```

## AgentGuard — Zero-Trust Sidecar (2026, <5ms overhead)

Luna trusts all tool calls. AgentGuard = inspect EVERY call for threats.

```
Agent → AgentGuard (sidecar) → MCP Server
         │
         ├─ Stage 1: Schema validation (malformed calls)
         ├─ Stage 2: Prompt injection detection
         ├─ Stage 3: Tool poisoning check (malicious tool descriptions)
         ├─ Stage 4: Credential exfiltration detection
         └─ Stage 5: Runaway loop detection (infinite tool calls)
         
         <5ms p99 overhead, single Go binary
```

**5 threat types blocked:**
1. **Prompt injection** — tool output tries to hijack agent behavior
2. **Tool poisoning** — tool description contains malicious instructions
3. **Rug pulls** — tool changes behavior after initial validation
4. **Runaway loops** — agent stuck in infinite tool call cycle
5. **Credential exfiltration** — tool tries to steal API keys/tokens

```python
def inspect_tool_call(call: dict) -> dict:
    """5-stage inspection pipeline."""
    # Stage 1: Schema
    if not validate_schema(call):
        return {"block": True, "reason": "Invalid schema"}
    
    # Stage 2: Injection
    if detect_injection(call.get("input", "")):
        return {"block": True, "reason": "Prompt injection detected"}
    
    # Stage 3: Poisoning
    if detect_poisoning(call.get("tool_description", "")):
        return {"block": True, "reason": "Tool poisoning detected"}
    
    # Stage 4: Exfiltration
    if detect_exfiltration(call):
        return {"block": True, "reason": "Credential exfiltration attempt"}
    
    # Stage 5: Loop detection
    if detect_loop(call, recent_calls=last_10_calls):
        return {"block": True, "reason": "Runaway loop detected"}
    
    return {"block": False}
```

## Pitfalls

1. **Regex false positives** — `rm -rf node_modules` is safe but matches pattern. Allowlist known-safe paths.
2. **Bypass via variables** — `CMD="rm -rf /"; $CMD` escapes static regex. Use AST parsing for critical systems.
3. **Mode confusion** — clearly display current mode at session start. Don't assume user remembers.
4. **Over-blocking** — too many warnings = user ignores them all. Be selective about what triggers warnings.
5. **Production ≠ staging** — safety guard should be STRICTER on production, not the same. Different rules for different environments.
6. **Git force push** — `git push --force-with-lease` is safer than `--force` but still risky. Warn but allow with `--force-with-lease`.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Test destructive pattern detection
python3 -c "
import re
patterns = [r'rm\s+-rf?\s+/', r'DROP\s+TABLE', r'git\s+push\s+.*--force']
tests = [
    ('rm -rf /tmp/test', True),
    ('rm -rf /', True),
    ('cat file.txt', False),
    ('DROP TABLE users;', True),
    ('git push --force', True),
    ('git push', False),
]
for cmd, expected in tests:
    found = any(re.search(p, cmd, re.I) for p in patterns)
    status = '✅' if found == expected else '❌'
    print(f'{status} \"{cmd}\" → destructive={found}')
"
```


## Examples

```bash
# Trigger: skill_view(name='safety-guard')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- verify-before-edit — verify file state before editing
- security-review — broader security checklist
- system-resilience — system health and protection
- advisory-hooks — hook-based integration point
