---
name: error-recovery-contract
description: >
  Tool output must include error recovery hints — root cause, retry strategy,
  fallback options. Every error response is a recovery guide. Triggers on
  'error recovery', 'tool error', 'retry strategy', 'fallback'.
version: 1.1.0
lifecycle: active
tags: [error, recovery, retry, fallback, resilience]
related_skills: [error-recovery-patterns, systematic-debugging, loop-detection]
tier: 3
priority: 50
pinned: false---

# Error Recovery Contract

> Every error response is a recovery guide, not just a failure notice.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: error recovery contract


## Contract

When a tool returns an error, the output MUST include:

```
ERROR: [what happened]
ROOT CAUSE: [why it happened]
RETRY: [what to try again, differently]
FALLBACK: [alternative approach]
ESCALATE: [when to give up and ask user]
```

## Error Classification

| Type | Retryable | Strategy |
|------|-----------|----------|
| Network timeout | Yes | Retry with backoff |
| Rate limit | Yes | Wait + retry |
| Auth failure | No | Check credentials |
| Not found | No | Check path/ID |
| Permission denied | No | Check permissions |
| Validation error | No | Fix input |
| Unknown | Maybe | Log + retry once |

## Retry Strategies

### Exponential Backoff

```python
import time

def retry_with_backoff(func, max_attempts=3, base_delay=1):
    for attempt in range(max_attempts):
        try:
            return func()
        except Exception as e:
            if attempt == max_attempts - 1:
                raise
            delay = base_delay * (2 ** attempt)
            print(f"Attempt {attempt+1} failed: {e}. Retrying in {delay}s...")
            time.sleep(delay)
```

### Circuit Breaker

```python
class CircuitBreaker:
    def __init__(self, failure_threshold=3, reset_timeout=60):
        self.failures = 0
        self.threshold = failure_threshold
        self.timeout = reset_timeout
        self.last_failure = 0
        self.state = "closed"  # closed, open, half-open
    
    def call(self, func):
        if self.state == "open":
            if time.time() - self.last_failure > self.timeout:
                self.state = "half-open"
            else:
                raise Exception("Circuit open — too many failures")
        
        try:
            result = func()
            if self.state == "half-open":
                self.state = "closed"
                self.failures = 0
            return result
        except Exception as e:
            self.failures += 1
            self.last_failure = time.time()
            if self.failures >= self.threshold:
                self.state = "open"
            raise
```

## Recovery Patterns

### Pattern 1: Graceful Degradation

```python
def get_data(primary_source, fallback_source):
    try:
        return primary_source()
    except Exception:
        return fallback_source()
```

### Pattern 2: Partial Success

```python
def process_batch(items, batch_size=10):
    results = {"success": [], "failed": []}
    for i in range(0, len(items), batch_size):
        batch = items[i:i+batch_size]
        try:
            result = process(batch)
            results["success"].extend(result)
        except Exception as e:
            results["failed"].extend([(item, str(e)) for item in batch])
    return results
```

### Pattern 3: Fallback Chain

```python
def fetch_with_fallback(url, *fallback_urls):
    for candidate in [url] + list(fallback_urls):
        try:
            return requests.get(candidate, timeout=5)
        except Exception:
            continue
    raise Exception("All sources failed")
```

## Integration with Luna

```
Tool call fails
  → Error recovery contract triggers
  → Classify error type
  → Apply retry strategy
  → If retry fails, apply fallback
  → If fallback fails, escalate to user
  → Log pattern for future reference
```

## Pitfalls

1. **Don't retry non-retryable errors** — auth failures, validation errors won't fix themselves. Retry only transient errors.
2. **Don't retry forever** — max 3 attempts. After that, escalate.
3. **Log retries** — silent retries hide problems. Log each retry attempt.
4. **Don't swallow errors** — `try/except: pass` is NOT error recovery. Always handle, never ignore.
5. **Circuit breaker state** — reset circuit breaker after successful call. Don't leave it "open" forever.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Test retry logic
python3 -c "
import time

def retry(func, max_attempts=3):
    for i in range(max_attempts):
        try:
            return func()
        except Exception as e:
            if i == max_attempts - 1: raise
            print(f'Retry {i+1}: {e}')
            time.sleep(0.1)

# Test with failing then succeeding function
counter = [0]
def flaky():
    counter[0] += 1
    if counter[0] < 3: raise Exception('fail')
    return 'success'

result = retry(flaky)
print(f'✅ Result: {result}')
"
```


## Examples

```bash
# Trigger: skill_view(name='error-recovery-contract')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- error-recovery-patterns — detailed error recovery patterns
- systematic-debugging — structured debugging workflow
- loop-detection — detect when retries become loops
