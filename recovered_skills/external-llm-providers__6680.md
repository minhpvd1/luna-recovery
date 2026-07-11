---
name: external-llm-providers
description: Setup and manage external LLM API providers (Vilao.ai, OpenRouter, custom OpenAI-compatible endpoints). Covers endpoint discovery, key management, combo routing, model name format, and integration with Hermes/OpenHands/Codex.
version: 1.0.0
triggers:
  - vilao
  - LLM provider setup
  - API endpoint discovery
  - model routing
  - combo models
  - OpenAI-compatible provider
  - LLM API key management
tier: 3
priority: 50
pinned: false---

# External LLM Providers

Setup and manage external LLM API providers that use OpenAI-compatible endpoints.

## When to Use

- Adding a new LLM API provider to Hermes/OpenHands/Codex
- Discovering API endpoints for a new provider
- Configuring model combo/routing on a provider
- Debugging LLM API connection issues

## Supported Provider Patterns

### Vilao.ai (Vietnamese AI Marketplace)
- **Base URL:** `https://api.vilao.ai/v1`
- **Auth:** LLM consumer key (`sk-xxx`), NOT the PAT management token
- **Management API:** `https://vilao.ai/api/v2/llm/*` (uses PAT `pat-xxx`)
- **Models:** 100+ models, combo routing (priority fallback)
- **Pricing:** VND, token-based or request-based

### OpenRouter
- **Base URL:** `https://openrouter.ai/api/v1`
- **Auth:** API key
- **Model format:** `provider/model-name` (e.g. `anthropic/claude-sonnet-4.5`)

### Custom OpenAI-compatible
- Any provider with `/v1/chat/completions` endpoint
- Configure `base_url` + `api_key` + `model`

## Setup Pattern (Vilao.ai Example)

### Step 1: Get PAT token
```
vilao.ai → Account → API Token → Create → pat-xxx
```
Save to `~/.hermes/.env` as `VILAO_TOKEN`.

### Step 2: Create LLM consumer key
```python
# Via management API
POST https://vilao.ai/api/v2/llm/keys
{"name": "MyKey"}
→ Returns sk-xxx (save this!)
```

### Step 3: Subscribe models to key
```python
POST https://vilao.ai/api/v2/llm/keys/{key_id}/subscriptions
{"provider_id": "xxx", "model_id": "gpt-5.5"}
```

### Step 4: Discover endpoint
```bash
# Test endpoints until one responds
curl -s -o /dev/null -w "%{http_code}" -X POST \
  -H "Authorization: Bearer sk-xxx" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-5.5","messages":[{"role":"user","content":"hi"}],"max_tokens":10}' \
  https://api.vilao.ai/v1/chat/completions
```

### Step 5: Configure consumer
```json
// ~/.openhands/settings.json or Hermes config
{
  "llm_base_url": "https://api.vilao.ai/v1",
  "llm_model": "gpt-5.5",
  "llm_api_key": "sk-xxx"
}
```

## Pitfalls

### P1: Model name format varies by provider
- **OpenRouter:** `anthropic/claude-sonnet-4.5` (dot, not hyphen)
- **Vilao:** `gpt-5.5` (bare name, combo routing handles provider)
- **Native Anthropic:** `claude-sonnet-4-5` (hyphen)
- Wrong format → 400 error "not a valid model ID"

### P2: PAT token vs LLM key (Vilao-specific)
- Management API (`/api/v2/`) uses PAT (`pat-xxx`)
- LLM inference (`/v1/`) uses consumer key (`sk-xxx`)
- Mixing them → 401 "Invalid token"

### P3: Cloudflare blocks Python urllib
- Vilao.ai behind Cloudflare → `urllib.request` gets 403 error 1010
- **Fix:** Use `curl` with `-H "User-Agent: Mozilla/5.0"` or `requests` library
- This affects `execute_code` sandbox — use `terminal()` with curl instead

### P4: Terminal masks API keys
- Keys containing `$` or looking like tokens get redacted to `***`
- **Fix:** Read key from file, use Docker exec, or inject via env var
- Pattern: `python3 -c "import os; ..."` to read from .env

### P5: Combo routing (Vilao-specific)
- Vilao supports "combo" = priority-based model fallback
- If primary model fails → auto-try next in combo
- Combo configured per-key, not per-request
- Model name in request = initial request, actual model may differ

### P6: Pricing mode varies
- **token:** Charged per input/output token
- **request:** Charged per request (fixed price)
- Check `pricing_mode` field in marketplace API

## Discovery Script (find endpoint)

```python
import subprocess, json

def find_endpoint(base_urls, key, model):
    """Test multiple endpoint patterns to find working one."""
    for base in base_urls:
        for path in ["/v1/chat/completions", "/api/v1/chat/completions"]:
            url = base + path
            r = subprocess.run(
                ["curl", "-s", "-o", "/dev/null", "-w", "%{http_code}",
                 "-X", "POST",
                 "-H", f"Authorization: Bearer {key}",
                 "-H", "User-Agent: Mozilla/5.0",
                 "-H", "Content-Type: application/json",
                 "-d", json.dumps({"model": model, "messages": [{"role": "user", "content": "hi"}], "max_tokens": 10}),
                 url],
                capture_output=True, text=True, timeout=15
            )
            code = r.stdout.strip()
            if code in ["200", "401", "400"]:
                print(f"  {url} -> {code}")
```

## References

- `references/vilao-api.md` — Vilao.ai API endpoints, models, pricing


## Examples

```bash
# Trigger: skill_view(name='external-llm-providers')
# Category: devops
# Follow numbered steps, verify after each major step
```

## Verification

- API accessible? (curl health check)
- Auth working? (test query)
- Rate limits respected? (check headers)
- Fallback configured? (test with primary down)

## Integration

- external-llm-providers → hermes-agent (provider config)
- external-llm-providers → codex-config (Codex providers)
- external-llm-providers → 9router (local gateway)
- external-llm-providers → luna-cosmic (provider routing)
- external-llm-providers → **claude-code-cli-proxy** (FCC wraps Claude Code CLI around any provider)

## Related Turnkey: FCC (Free Claude Code)

If you want to make `claude` or `codex` CLI work with any provider
(including Ollama local for free offline use), see **`claude-code-cli-proxy`**.
FCC (Alishahryar1/free-claude-code, 36K stars, MIT) is a local proxy that:
- Wraps Claude Code CLI + Codex CLI behind a single FastAPI server
- Supports 16 providers (NVIDIA NIM, Gemini, Groq, OpenRouter, Ollama, ...)
- Has Admin UI at http://127.0.0.1:8082/admin
- DOES NOT have auto-fallback between providers (filled by fcc-fallback-daemon)

Install:
```bash
curl -fsSL "https://raw.githubusercontent.com/Alishahryar1/free-claude-code/main/scripts/install.sh" | sh
```

Use FCC when:
- User wants Claude Code CLI to work with free/local models
- User wants to switch models mid-session without restart
- User wants offline code assistance (Ollama)

Do NOT use FCC when:
- User has direct Anthropic API access and wants native Claude (overhead)
- User needs multi-account load balancing (use CLIProxyAPI instead)
- User just wants one-off prompts (use web Claude.ai)