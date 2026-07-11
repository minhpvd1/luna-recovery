---
name: claude-code-cli-proxy
description: "Setup Claude Code CLI / Codex CLI to work with ANY model via local proxy. **FCC (Alishahryar1/free-claude-code) is DEPRECATED as of 2026-06-23 — HM switched to 9Router.** Use this skill as HISTORICAL REFERENCE for FCC patterns (auto-fallback daemon, .env fix, provider testing). For NEW setups, use skill `9router` (devops) which is simpler, has built-in auto-fallback, RTK token compression, and 40+ providers. Triggers on: free claude code, FCC setup, fcc-fallback-daemon, claude code offline, FCC admin API bug, FCC .env corruption. Use `9router` for new AI proxy setups."
version: 2.1.0
tier: 3
priority: 50
pinned: false
lifecycle: archived-as-of-2026-06-23
triggers:
  - "free claude code (legacy)"
  - "fcc setup"
  - "fcc-fallback-daemon"
  - "claude code proxy (legacy)"
  - "use ollama with claude code (legacy)"
  - "auto-fallback provider (legacy)"
  - "claude code offline (legacy)"
  - "FCC admin API bug"
  - "FCC .env corruption"
  - "FCC install"
related_skills: [9router, codex-cli-setup, simulate, chom]---

# Claude Code CLI Proxy — Run Any Model, Free, With Auto-Fallback

> ⚠️ **DEPRECATION NOTICE (2026-06-23):** HM switched to 9Router (skill `devops/9router`).
> FCC đã được gỡ sạch khỏi máy. Skill này giữ làm **HISTORICAL REFERENCE** cho FCC
> patterns: auto-fallback daemon, .env fix, provider testing, Hermes secret redaction.
> **For new setups, use `devops/9router`** (simpler, built-in auto-fallback, RTK
> compression, 40+ providers including image/TTS/STT/embeddings/web search).
>
> **So sánh FCC vs 9Router:**
> - **FCC:** 16 providers, focused Claude Code/Codex, Python, MIT, no auto-fallback (custom daemon needed), Admin API có bug persistence.
> - **9Router:** 40+ providers, multimodal (image/TTS/STT/embeddings/web), auto-fallback BUILT-IN, RTK 20-40% token savings, npm install 1 lệnh.
> - HM chọn 9Router vì "dễ dùng, hiệu quả hơn" — no manual fallback daemon, no broken Admin API, multimodal support.
>
> **Migration:** 9Router provides same use case (Claude Code/Codex CLI via local
> proxy) without FCC's pain points. See `devops/9router` skill.

> Make `claude` and `codex` CLI tools route through any LLM provider
> (Ollama local, NVIDIA NIM free, Gemini free, OpenRouter, Groq, ...)
> instead of being locked to Anthropic's paid API.

## When To Use

Trigger when user says:
- "free claude code", "dùng claude code miễn phí"
- "switch model mid-session", "đổi model không restart"
- "claude code offline", "code không cần internet"
- "auto-fallback provider", "không bao giờ bị rate-limit"
- "setup FCC", "fcc-server", "fcc-fallback-daemon"
- "make my Claude Code CLI work with Ollama"

## Architecture

```
┌──────────────────────────────────────────────────────────┐
│ Claude Code CLI / Codex CLI (user terminal)              │
│   ANTHROPIC_BASE_URL=http://127.0.0.1:8082               │
├──────────────────────────────────────────────────────────┤
│ fcc-server (FastAPI proxy, port 8082)                    │
│   - Admin UI: http://127.0.0.1:8082/admin                │
│   - /v1/messages (Anthropic format)                      │
│   - /v1/responses (OpenAI format for Codex)              │
│   - /admin/api/config/apply (POST to switch provider)    │
├──────────────────────────────────────────────────────────┤
│ fcc-fallback-daemon (fills FCC gap — no built-in)        │
│   - Tails ~/.fcc/logs/server.log every 5s                │
│   - Detects 429/5xx/timeout patterns                     │
│   - Auto-switches provider via Admin API                 │
└──────────────────────────────────────────────────────────┘
            ↓
┌──────────────────────────────────────────────────────────┐
│ Provider routing (priority order in fallback chain)      │
│   1. NVIDIA NIM  (free tier, requires API key)           │
│   2. Groq        (free tier, very fast)                  │
│   3. Gemini      (free tier, Google AI Studio)            │
│   4. OpenRouter  (free collection)                       │
│   5. Ollama local (always works, no key needed)          │
└──────────────────────────────────────────────────────────┘
```

## Quick Start (5 minutes)

```bash
# 1. Install FCC (1 command)
curl -fsSL "https://raw.githubusercontent.com/Alishahryar1/free-claude-code/main/scripts/install.sh" | sh

# 2. Install Ollama + pull model (chỉ cần nếu muốn fallback local)
curl -fsSL https://ollama.com/install.sh | sh
ollama pull qwen2.5-coder:7b     # 4.7GB, fits 14GB RAM

# 3. Start proxy + set provider
fcc-server > /tmp/fcc-server.log 2>&1 &
# Open http://127.0.0.1:8082/admin to set MODEL=ollama/qwen2.5-coder:7b
# (or sed -i 's|^MODEL=.*|MODEL=ollama/qwen2.5-coder:7b|' ~/.fcc/.env)

# 4. Use Claude Code CLI as normal
fcc-claude --print -p "Reply PONG"
# → PONG
```

## API Key Workflow (Cloud Providers)

Khi setup cloud provider (NVIDIA NIM, Gemini, Groq...), làm theo 3 bước
để tránh key sai/invalid/regen vô ích:

```bash
# Bước 1: Verify key TRƯỚC khi apply vào FCC
curl -sS https://integrate.api.nvidia.com/v1/models \
  -H "Authorization: Bearer *** | python3 -c "import json,sys; print(len(json.load(sys.stdin)['data']))"
# Nếu in ra số > 0 (e.g. 121) → key OK
# Nếu HTTP 401 → key sai, regenerate

# Bước 2: Apply qua FCC Admin API
curl -sS -X POST -H "Content-Type: application/json" \
  -d '{"updates":{"NVIDIA_NIM_API_KEY":"***"}}' \
  http://127.0.0.1:8082/admin/api/config/apply

# Bước 3: Verify .env updated (nếu KHÔNG → sed trực tiếp + restart)
grep -E "^NVIDIA_NIM_API_KEY=*** ~/.fcc/.env
```

**Template `templates/fcc-setup-key.sh`** — script tự động 3 bước trên
cho bất kỳ provider nào (NVIDIA NIM, Gemini, Groq, OpenRouter).

## NVIDIA NIM Verified (2026-06-22)

API key test thực tế: `integrate.api.nvidia.com/v1/models` trả về **121 models**.
Models đáng thử cho coding:

| Slug                                              | Use case                       |
|---------------------------------------------------|--------------------------------|
| `nvidia_nim/nvidia/nemotron-3-super-120b-a12b`    | Default FCC, balanced          |
| `nvidia_nim/z-ai/glm5.1`                          | Coding + reasoning             |
| `nvidia_nim/moonshotai/kimi-k2.5`                 | Vietnamese + coding            |
| `nvidia_nim/qwen/qwen3-coder-480b`                | Code mạnh nhất                 |
| `nvidia_nim/meta/llama-3.3-70b-instruct`          | General high-quality           |

Đổi qua Admin UI tab "Model Routing" → MODEL field.
KHÔNG cần restart khi đổi MODEL (trừ khi thêm API key mới).

## FCC Admin API (key endpoints)

| Endpoint                            | Method | Purpose                         |
|-------------------------------------|--------|---------------------------------|
| `/health`                           | GET    | Server health check             |
| `/v1/messages`                      | POST   | Anthropic Messages API          |
| `/v1/responses`                     | POST   | OpenAI Responses API (Codex)    |
| `/admin/api/config`                 | GET    | Read all config fields          |
| `/admin/api/config/validate`        | POST   | Validate config without applying |
| `/admin/api/config/apply`           | POST   | Apply config changes (writes .env) |
| `/admin/api/providers/local-status` | GET    | Check Ollama/LMStudio/llama.cpp |
| `/admin/api/providers/{id}/test`     | POST   | Verify a provider's key works   |

Example: switch provider via API
```python
import urllib.request, json
req = urllib.request.Request(
    "http://127.0.0.1:8082/admin/api/config/apply",
    method="POST",
    data=json.dumps({"updates": {"MODEL": "groq/llama-3.3-70b-versatile"}}).encode(),
    headers={"Content-Type": "application/json"}
)
urllib.request.urlopen(req).read()
```

**Pitfall — API call says `applied: true` but .env NOT updated (TWO failure modes):**

The Admin API can fail silently in two distinct ways. Both return
`{"applied": true, "valid": true}` and look successful.

**Failure mode A — value not written:** Most common. The .env still shows
empty value for the field. Restart fcc-server and the value is gone.

**Failure mode B — values merged across keys (corruption):** More severe.
The value of one key gets concatenated into another. Symptom:
```bash
$ grep '^NVIDIA_NIM_API_KEY=' ~/.fcc/.env
NVIDIA_NIM_API_KEY=OPENRO...KEY=   ← OPENROUTER value merged in!
```
Caused by repeated apply calls racing with the buffered writer.

**Fix path (in order):**
1. Verify the failure via `GET /admin/api/config` after restart — field
   `configured` will be `false`.
2. If simple (mode A): edit `~/.fcc/.env` directly using `scripts/fcc-fix-env.sh`
   (passes key via env var, never as CLI arg visible in `ps`).
3. If corrupted (mode B): rebuild from template:
   ```bash
   cp ~/.fcc/.env ~/.fcc/.env.broken-$(date +%Y-%m-%d)
   rm ~/.fcc/.env && fcc-init   # recreates with all empty values
   scripts/fcc-fix-env.sh NVIDIA_NIM_API_KEY "$NVIDIA_NIM_API_KEY"
   pkill fcc-server; fcc-server > /tmp/fcc-server.log 2>&1 &
   ```
4. Always verify with `POST /admin/api/providers/nvidia_nim/test` —
   returns `{"ok": true}` only when key actually works end-to-end.

## Auto-Fallback Daemon (CRITICAL — FCC has no built-in fallback)

Verified by grepping FCC source: FCC only retries 5x on the SAME provider.
When rate-limited, it does NOT switch providers automatically. The daemon
template in `templates/fcc-fallback-daemon.py` fills this gap.

How it works:
- Tails `~/.fcc/logs/server.log` every 5s
- Counts matches of patterns: `\b429\b`, `\b5\d\d\b`, `RateLimitError`, `timeout`
- When errors >= 3 within window, POST to `/admin/api/config/apply`
  with next provider in chain
- State persisted to `~/.fcc/.fallback-state.json`
- 30s cooldown between switches (avoid oscillation)

Run:
```bash
python3.14 ~/bin/fcc-fallback-daemon --chain \
  "nim:nvidia_nim/nvidia/nemotron-3-super-120b-a12b" \
  "groq:groq/llama-3.3-70b-versatile" \
  "ollama:ollama/qwen2.5-coder:7b"
```

## Codex CLI Quirk

When invoking Codex CLI inside non-git directory:
```
Not inside a trusted directory and --skip-git-repo-check was not specified.
```
Fix: pass flag AFTER the subcommand, not before:
```bash
# WRONG (flag not recognized)
fcc-codex --skip-git-repo-check exec "..."

# CORRECT (flag belongs to subcommand)
fcc-codex exec --skip-git-repo-check "..."
```

## Model Sizing for Limited RAM

| RAM available | Recommended Ollama model    | Notes                       |
|---------------|------------------------------|-----------------------------|
| 8GB+          | qwen2.5-coder:3b            | Fast, basic code quality    |
| 14GB+         | qwen2.5-coder:7b            | SWEET SPOT for coding       |
| 32GB+         | qwen2.5-coder:14b           | Quality near Claude Sonnet  |
| 64GB+         | deepseek-coder-v2:16b       | Best local coding           |
| 70B+          | llama3.3:70b                | Cloud-class quality         |

HM Acer Nitro 14GB RAM: qwen2.5-coder:7b works.

## Hermes Tool Constraint — Background Processes

DO NOT use shell-level background wrappers (`nohup`, `&`, `disown`) in
foreground terminal commands. Hermes blocks them.

Use `background=true` parameter:
```python
# CORRECT - Hermes tracks lifecycle
terminal(command="fcc-server > /tmp/fcc-server.log 2>&1", background=True)

# WRONG - Hermes rejects with error
terminal(command="nohup fcc-server &")
```

Then use `process(action="poll")` or `process(action="wait")` to monitor.

## Reference Files

- `references/fcc-architecture.md` — deep dive on FCC internals (16 providers,
  transports, Admin API design)
- `references/fcc-admin-api.md` — full endpoint reference + tested payloads
- `references/alternatives.md` — FCC vs 9Router vs CLIProxyAPI vs OmniRoute
  comparison, decision tree, community bug profiles
- `references/nvidia-nim-catalog.md` — FULL 121 NVIDIA NIM models
  categorized (chat/coding/vision/embedding/safety/parse/translate),
  size estimates, vendor breakdown, top 14 free models ranked
- `references/free-providers-analysis.md` — 12 free cloud providers
  scored (free/speed/unique/ease/vn), LMSys Arena top free models
  cross-referenced with FCC, recommended add order
- `references/provider-quickref.md` — quick reference for top 5 providers
- `templates/fcc-fallback-daemon.py` — copy-paste daemon (6KB, no deps)
- `templates/fcc-setup-key.sh` — 3-step cloud API key setup (verify → apply → check)
- `templates/systemd-fcc.service` — systemd unit for fcc-server
- `templates/systemd-fcc-fallback.service` — systemd unit for daemon
- `scripts/fcc-fix-env.sh` — direct .env edit when Admin API persistence fails
  (uses env var to avoid leaking key in `ps` output)
- `scripts/fcc-verify.sh` — end-to-end verification: server health, providers,
  Claude CLI, Codex CLI, fallback daemon

## Security: API Keys Pasted in Chat

If the user pastes an API key directly in chat (e.g., to skip manual UI steps),
treat it as compromised. Recommend IMMEDIATE rotation after setup:

1. Go to provider console (e.g., https://build.nvidia.com/settings/api-keys)
2. Revoke old key, generate new one
3. Apply new key via direct .env edit (NOT in chat again)

Mitigations to apply during setup:
- Pass keys via env var, not as CLI args visible in `ps`
- Don't echo key in agent output (verify with `POST /admin/api/providers/{id}/test`
  which returns ok: true/false without echoing the key)
- After apply, `unset KEY` in shell session

## Removing Local Providers (Ollama)

When switching to cloud-only, remove Ollama cleanly:
```bash
systemctl stop ollama          # stop service
systemctl disable ollama       # remove boot autostart (symlink removed)
ollama rm qwen2.5-coder:7b     # free disk space (4.7GB per 7B model)
# verify gone
ollama list                    # should be empty
systemctl status ollama        # should be "inactive (dead)"
```

Note: keeping Ollama as a fallback provider is recommended for offline use.
Only remove when user explicitly confirms cloud-only setup.

## Verified Working Model Slugs (FCC v2.3.14, 7 NEW 2026-06-22)

Tested end-to-end via fcc-claude + fcc-codex. All pass PONG, fibonacci
coding, and model-name echo. For full 121-model NVIDIA NIM catalog
see `references/nvidia-nim-catalog.md`. For provider scoring see
`references/free-providers-analysis.md`.

| Provider slug                                       | Source      | Quality   |
|-----------------------------------------------------|-------------|-----------|
| `nvidia_nim/nvidia/nemotron-3-ultra-550b-a55b`     | NVIDIA NIM  | 550B top tier (NEW) |
| `nvidia_nim/mistralai/mistral-large-3-675b-instruct-2512` | NVIDIA NIM | 675B biggest (NEW) |
| `nvidia_nim/qwen/qwen3.5-397b-a17b`                | NVIDIA NIM  | 397B top Chinese (NEW) |
| `nvidia_nim/nvidia/llama-3.1-nemotron-ultra-253b-v1` | NVIDIA NIM | 253B NVIDIA-tuned (NEW) |
| `nvidia_nim/nvidia/nemotron-4-340b-instruct`       | NVIDIA NIM  | 340B NVIDIA flagship (NEW) |
| `nvidia_nim/qwen/qwen3.5-122b-a10b`                | NVIDIA NIM  | 122B top coder (NEW) |
| `nvidia_nim/nvidia/nemotron-3-super-120b-a12b`     | NVIDIA NIM  | Good default (current) |
| `nvidia_nim/deepseek-ai/deepseek-v4-pro`            | NVIDIA NIM  | Strong coding (NEW) |
| `nvidia_nim/z-ai/glm-5.1`                           | NVIDIA NIM  | GLM coding (NEW) |
| `nvidia_nim/minimaxai/minimax-m3`                  | NVIDIA NIM  | MultiModal Chinese (NEW) |
| `nvidia_nim/meta/llama-3.3-70b-instruct`            | NVIDIA NIM  | Meta flagship (top free) |
| `nvidia_nim/nvidia/nvidia-nemotron-nano-9b-v2`      | NVIDIA NIM  | Speed champion (9B) |
| `gemini/models/gemini-2.5-flash-lite`               | Gemini      | Fast, Vietnamese good |
| `ollama/qwen2.5-coder:7b`                            | Local       | Good (limited by RAM) |
| `groq/llama-3.3-70b-versatile`                       | Groq        | Fast, needs key |

**LMSys Arena comparison (text score, top 30):**
- Best free on FCC: deepseek-v4-pro @ 1478 (top free)
- Best closed: claude-fable-5 @ 1508 (paid $10/$50)
- Gap: ~30 points (~5-10% practical quality for coding)
- Source: https://lmarena.ai/leaderboard/text

## Gemini Specifics (verified 2026-06-22)

**Endpoint for testing key directly:**
```bash
curl -sS "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=$GEMINI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"contents":[{"parts":[{"text":"Say PONG"}]}]}'
```

**Token format caveat:** Google AI Studio standard keys look like `AIzaSy...`
(39 chars). HM Gemini key was `AQ.Ab8RN6...` (OAuth-style, 53 chars).
Both formats work with the v1beta endpoint. DO NOT dismiss a key as invalid
based on prefix alone — always test the actual endpoint first.

**FCC model slug:** `gemini/models/gemini-2.5-flash-lite` (note: not the
default `gemini-3.1-flash-lite` shown in Admin UI template — that's the
newest, but `2.5-flash-lite` is the most reliable free-tier option).

## Two-Provider Chain Verified (NVIDIA + Gemini)

Real end-to-end test recipe — copy-paste to verify YOUR setup:

```bash
# Pre-conditions: both NVIDIA_NIM_API_KEY and GEMINI_API_KEY in ~/.fcc/.env
# MODEL = nvidia_nim/nvidia/nemotron-3-super-120b-a12b
# fcc-fallback-daemon running with --chain "nim:..." "gemini:..."

# Step 1: Verify both providers configured
curl -sS http://127.0.0.1:8082/admin/api/config | python3 -c "
import json, sys
d = json.load(sys.stdin)
for f in d['fields']:
    if f['key'] in ('NVIDIA_NIM_API_KEY','GEMINI_API_KEY','MODEL'):
        print(f'  {f[\"key\"]:25s} configured={f[\"configured\"]}')"

# Step 2: E2E with NVIDIA (primary)
fcc-claude --print --dangerously-skip-permissions -p "Reply: NIM_LIVE"
# Expected: NIM_LIVE

# Step 3: Force fallback switch via injected errors (NO real API call needed)
for i in {1..15}; do
  echo "ERROR: upstream 429 Too Many Requests from nvidia_nim" >> \
    ~/.fcc/logs/server.log
done
sleep 8

# Step 4: Verify daemon switched
tail -3 /tmp/fcc-fallback.log
# Expected: [fcc-fallback] switched → gemini (gemini/models/...)

# Step 5: E2E with Gemini (fallback)
fcc-claude --print --dangerously-skip-permissions -p "Reply: GEMINI_LIVE"
# Expected: GEMINI_LIVE

# Step 6: Reset to NVIDIA primary
sed -i 's|^MODEL=.*|MODEL=nvidia_nim/nvidia/nemotron-3-super-120b-a12b|' \
  ~/.fcc/.env
pkill -TERM -f "fcc-server" && sleep 2
fcc-server > /tmp/fcc-server.log 2>&1 &
```

**Why this matters:** This recipe proves the ENTIRE pipeline works
without needing real rate-limits. Future agents can verify setup in
30 seconds without waiting for actual provider failures.
- `templates/fcc-setup-key.sh` — script 3-step setup cloud API key
  (verify upstream → apply FCC → verify .env). Safe, no key in logs.
- `templates/systemd-fcc.service` — systemd unit for fcc-server
- `templates/systemd-fcc-fallback.service` — systemd unit for daemon

## Common Pitfalls

1. **API call success != .env updated** — see Admin API note above
   Two failure modes: empty value, OR values merged across keys
2. **`fcc-server --help` hangs** — there is no --help flag; it just starts server.
   Use Ctrl+C to stop.
3. **Codex CLI trusted directory error** — see Codex CLI Quirk above
4. **Ollama 70B model OOM on 14GB RAM** — use 7B/3B tier
5. **Daemon does not switch** — check `~/.fcc/.fallback-state.json` for cooldown
6. **Port 8082 conflict** — change with `PORT=8083 fcc-server`
7. **Free tier providers share rate limit across same IP** — Ollama local
   is the only fully-unlimited option
8. **🔴 API key lộ trong chat history** — NẾU user paste key trực tiếp vào chat,
   PHẢI nhắc rotate ngay (revoke key cũ → generate key mới qua Admin UI).
   Chat logs có thể bị index/search; key cũ không rotate = rủi ro dài hạn.
   KHÔNG echo key ra output dù chỉ 1 lần.
9. **`systemctl disable` ≠ `systemctl stop`** — disable chỉ xóa symlink autostart.
   Service vẫn chạy. Phải `stop` + `daemon-reload` + `disable` để gỡ hoàn toàn.
   Với Ollama: `pkill -TERM` không work nếu systemd respawn → cần `systemctl stop` trước.
   `pkill -9 -f "ollama serve"` chỉ dùng last resort.

10. **🔴 Hermes secret redaction breaks bash scripts with API keys** — When a
    shell command in `terminal()` or `execute_code()` contains a literal
    `***` placeholder OR an inline key string, Hermes' safety layer may redact
    the value, leaving broken bash syntax. Symptom:
    ```
    bash: dòng 3: gặp kết thúc tập tin bất thường khi tìm """ tương ứng
    ```
    **Fix patterns (in order of preference):**
    - Pass key via env var: `KEY_NAME=*** /tmp/fcc-apply-key.sh` (script reads env)
    - Write key to a file outside chat, source it: `set -a; . /tmp/.key; set +a`
    - Use `read -s` for interactive input: `read -s -p "Key: " KEY && ...`
    - Use Admin UI browser (most secure — no key passes through any agent)
    - NEVER echo the key back in output even with redaction — verify via
      `POST /admin/api/providers/{id}/test` which returns ok:true/false
      without echoing.

11. **Direct NVIDIA NIM API has weird auth handling via Python urllib** —
    Direct `urllib.request` calls to `integrate.api.nvidia.com/v1/chat/completions`
    may return HTTP 500 "Missing request extension: Authorization" even
    when the `Authorization: Bearer XXX` header is set. The `httpx` library
    (used internally by FCC) sends the header correctly. Workaround: always
    test through FCC's `/v1/messages` endpoint, NOT directly. If you must
    test upstream, use `curl` or `httpx` instead of `urllib.request`.

## Verification Commands

```bash
# Server healthy?
curl -sS http://127.0.0.1:8082/health
# -> {"status":"healthy"}

# Ollama running with model?
curl -sS http://127.0.0.1:11434/api/tags
# -> {"models":[{"name":"qwen2.5-coder:7b",...}]}

# End-to-end test
fcc-claude --print --dangerously-skip-permissions -p "Reply PONG"
# -> PONG

# Daemon alive?
pgrep -af fcc-fallback-daemon
```

## When NOT To Use FCC

- User has Anthropic API credits and wants pure Claude models -> use direct API
- User wants multi-account load balancing -> use CLIProxyAPI instead (Go, 38K stars)
- User wants token compression -> use OmniRoute (231 providers, 95% compression)
- User is just doing one-off prompts -> overkill, use web Claude.ai


## When to Use (LEGACY - use 9router instead)

- ⚠️ **DEPRECATED as of 2026-06-23** — Use `9router` (devops) for new setups
- This skill kept for HISTORICAL REFERENCE only (FCC patterns)
- For legacy FCC debugging, see `references/fcc-history.md`

## When NOT to Use

- New AI proxy setup → use `9router` (devops)
- 9router has built-in auto-fallback + RTK compression + 40+ providers


## Examples (Historical)

```bash
# FCC setup (legacy, no longer maintained)
# 1. Clone alishahryar1/free-claude-code
# 2. Setup .env with API key
# 3. Run fcc-fallback-daemon
# 4. Configure Claude Code to use local proxy

# New setup (use 9router)
# See skill: 9router
skill_view 9router
```


## Cross-References

- `9router` (devops) — **Current recommended AI proxy**
- `claude-code` (software-development) — Claude Code CLI itself
- `mcp-config` (mcp) — MCP setup
- `hermes-agent` — Runtime config
