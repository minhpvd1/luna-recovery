---
name: openhands-agent
description: >
  Setup, configure, and operate OpenHands — open-source autonomous coding agent (77K+ stars, MIT).
  CLI + GUI + Docker sandbox + model selection + LLM provider integration (Vilao.ai, OpenRouter).
  Use when user asks to install OpenHands, configure models, run headless tasks, set up GUI,
  integrate with LLM providers, or delegate coding tasks to OpenHands from Hermes.
  Triggers on 'openhands', 'open hands', 'coding agent', 'autonomous coding', 'swebench',
  'github issue resolver', 'openhands GUI', 'openhands serve'.
version: 1.1.0
lifecycle: active
tags: [openhands, coding-agent, autonomous, docker, swebench, gui, vilao]
related_skills: [agent-setup-optimization, docker-management, codex-cli-setup, agent-orchestration]
tier: 3
priority: 50
pinned: false---

# OpenHands Agent — Setup & Operation

Setup, configure, and operate OpenHands autonomous coding agent. 77K+ stars, MIT license.

## Tóm tắt (Vietnamese)

OpenHands = coding agent tự trị, chạy trong Docker sandbox. CLI + GUI + headless mode.
Hermes gọi OpenHands qua terminal() để delegate coding nặng. Model tốt nhất: Claude Opus 4.6,
GPT-5.5, Claude Sonnet 4.6. Vilao.ai endpoint: `api.vilao.ai/v1`.

## Quick Reference

| Task | Command |
|------|---------|
| Install CLI | `uv tool install openhands --python 3.12` |
| Start GUI | `docker run --rm -p 3000:3000 -v /var/run/docker.sock:/var/run/docker.sock -v ~/.openhands:/.openhands docker.openhands.dev/openhands/openhands:latest` |
| Headless task | `openhands --headless --json --override-with-envs --exit-without-confirmation -t "task"` |
| Check version | `openhands --version` |
| Settings file | `~/.openhands/settings.json` |
| MCP config | `~/.openhands/mcp.json` |
| Conversations | `~/.openhands/conversations/` |

## Installation

### Prerequisites
- Python 3.12+ (uv manages this automatically)
- Docker 29+ (for sandbox runtime)
- 4GB+ RAM available for Docker
- LLM API key (OpenRouter, Vilao, OpenAI, Anthropic, etc.)

### CLI Installation (Recommended)
```bash
uv tool install openhands --python 3.12
```
This installs Python 3.12 automatically if not present, plus 196 packages (~454MB).

Verify: `openhands --version` → CLI 1.16.0+ / SDK v1.21.0+

### Docker Sandbox Image
```bash
docker pull ghcr.io/openhands/agent-server:1.29.0-python
```
Size: ~3.72GB. Required for sandbox execution.

## GUI Setup

**CRITICAL:** `openhands serve` uses `docker run -it` which FAILS in background/non-TTY contexts.

### Correct GUI Launch (Terminal)
```bash
openhands serve
```

### Correct GUI Launch (Background/Script) — WITH SANDBOX FIX
```bash
docker run -d \
  --name openhands-app \
  --restart unless-stopped \
  -e AGENT_SERVER_IMAGE_REPOSITORY=ghcr.io/openhands/agent-server \
  -e AGENT_SERVER_IMAGE_TAG=1.29.0-python \
  -e LOG_ALL_EVENTS=true \
  -e SANDBOX_RUNTIME_CONTAINER_IMAGE=ghcr.io/openhands/agent-server:1.29.0-python \
  -e OH_WEB_URL=http://localhost:3000 \
  -e SANDBOX_CONTAINER_URL_PATTERN=http://localhost:{port} \
  -e SANDBOX_USE_HOST_NETWORK=true \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v ~/.openhands:/.openhands \
  -p 3000:3000 \
  --add-host host.docker.internal:host-gateway \
  docker.openhands.dev/openhands/openhands:latest
```

**The 3 sandbox fix env vars (OH_WEB_URL, SANDBOX_CONTAINER_URL_PATTERN, SANDBOX_USE_HOST_NETWORK) are MANDATORY on Linux. Without them, every conversation fails with "Sandbox entered error state".**

Access at: `http://localhost:3000`

### Stop GUI
```bash
docker stop openhands-app
```

## Headless Mode (Hermes Integration)

Run OpenHands from Hermes via terminal() for autonomous coding tasks:

```bash
OPENHANDS_SUPPRESS_BANNER=1 \
LLM_MODEL=openrouter/anthropic/claude-sonnet-4.5 \
LLM_API_KEY=$OPENROUTER_API_KEY \
LLM_BASE_URL=https://openrouter.ai/api/v1 \
SANDBOX_VOLUMES=$(pwd):/workspace:rw \
openhands --headless --json --override-with-envs --exit-without-confirmation \
  -t "Fix all TypeScript errors in src/"
```

### Key Flags
| Flag | Effect |
|------|--------|
| `--headless` | No UI, auto-approve all actions |
| `--json` | JSONL event stream |
| `--override-with-envs` | Read LLM_API_KEY/LLM_MODEL/LLM_BASE_URL from env |
| `--exit-without-confirmation` | Don't show exit dialog |
| `-t TEXT` | Task prompt |
| `-f PATH` | Read task from file |
| `--resume [ID]` | Resume conversation |

### Background Execution
```bash
# Start in background
terminal(command="...", background=true, notify_on_complete=true)

# Monitor
process(action="poll", session_id="<id>")
process(action="log", session_id="<id>")
```

## Model Selection (OpenHands Index 2026)

Official benchmarks from OpenHands Index (5 benchmarks: issue resolution, greenfield apps, frontend, testing, info gathering):

| Rank | Model | SWE-bench | Strengths | Vilao Price (VND/M) |
|------|-------|-----------|-----------|---------------------|
| 1 | Claude Opus 4.6/4.7 | 72% | Best overall, fastest | in:4000 out:20000 |
| 2 | GPT-5.5 / GPT-5.2 Codex | ~70% | Best greenfield, follows instructions | in:1250 out:3500 |
| 3 | Claude Sonnet 4.6 | 67% | Best cost/quality balance | in:1500 out:7500 |
| 4 | DeepSeek V4 Pro | ~65% | Best open-source, cheapest quality | in:1000 out:2000 |
| 5 | Qwen3.7-Max / MiniMax M3 | ~55% | Budget option | in:750 out:3250 |

**Recommendation:**
- Quality-first → Claude Opus 4.6
- Cost/quality → GPT-5.5 via Vilao (75% cheaper than OpenRouter)
- Budget → DeepSeek V4 Pro

## LLM Provider Configuration

### Settings File (~/.openhands/settings.json)
```json
{
  "llm_provider": "openai-compatible",
  "llm_model": "gpt-5.5",
  "llm_api_key": "sk-xxx",
  "llm_base_url": "https://api.vilao.ai/v1",
  "agent": "CodeActAgent",
  "max_iterations": 15,
  "confirmation_mode": "always-approve"
}
```

### Vilao.ai Integration
- Endpoint: `https://api.vilao.ai/v1` (OpenAI-compatible)
- Auth: LLM key (sk-xxx) as Bearer token
- Models: 100+ via marketplace
- Pricing: VND, 50-75% cheaper than OpenRouter for Claude/GPT
- PITFALL: `vilao.ai/v1` returns HTML (frontend). Correct API: `api.vilao.ai/v1`

### OpenRouter Integration
- Endpoint: `https://openrouter.ai/api/v1`
- Model format: `openrouter/anthropic/claude-sonnet-4.5` (dot, not hyphen)
- PITFALL: `anthropic/claude-sonnet-4-5-20250514` is INVALID. Use `anthropic/claude-sonnet-4.5`
- Free models: `openai/gpt-oss-120b:free` (rate-limited, supports tools)

### MCP Configuration (~/.openhands/mcp.json)
```json
{
  "mcpServers": {
    "fetch": {
      "command": "uvx",
      "args": ["mcp-server-fetch"]
    }
  }
}
```
OpenHands supports MCP natively via SDK (stdio, SSE, SHTTP transports).

## Hermes Delegation Script

Located at: `~/.local/bin/openhands-delegate`

```bash
#!/bin/bash
# Usage: openhands-delegate "task" [workdir] [timeout]
TASK="$1"
WORKDIR="${2:-.}"
TIMEOUT="${3:-300}"
# ... reads VILAO_TOKEN from .env, sets LLM_MODEL, runs openhands headless
```

## Pitfalls

1. **`--port` flag doesn't exist** — `openhands serve` has no `--port` option. Port 3000 is hardcoded. Use Docker `-p` to remap.

2. **`-it` flag fails in background** — `openhands serve` wraps `docker run -it` which requires TTY. For background/script use, run Docker directly without `-it`.

3. **Model name format** — OpenRouter uses dots (`claude-sonnet-4.5`), not hyphens (`claude-sonnet-4-5-20250514`). Wrong format → 400 error.

4. **Free models may not support tools** — `hermes-3-llama-3.1-405b:free` returns "No endpoints found that support tool use". Use `openai/gpt-oss-120b:free` instead.

5. **Free models rate-limited** — `qwen/qwen3-coder:free` returns 429 after 1 request. Retry after 10-15 seconds.

6. **Vilao endpoint confusion** — `vilao.ai/v1` returns HTML frontend. LLM API is at `api.vilao.ai/v1`.

7. **OpenRouter credits depleted** — When credits run out, error says "can only afford 14 tokens". Check balance at openrouter.ai/settings/credits.

8. **SANDBOX_VOLUMES required** — Without `-e SANDBOX_VOLUMES=$(pwd):/workspace:rw`, files created inside sandbox don't persist to host.

9. **Cloudflare blocks urllib** — Vilao.ai API calls via Python urllib get 403 (error 1010). Use `curl` with `-H "User-Agent: Mozilla/5.0"` or `requests` library.

10. **Conversation cleanup** — `~/.openhands/conversations/<uuid>/` accumulates past run trajectories. Clean periodically.

11. **Terminal masks API keys** — When API keys contain `sk-` or `pat-` prefixes, the terminal tool redacts them to `***`. Inline Python with string concatenation (`"Bearer " + key`) fails with SyntaxError. **Fix:** Write keys to temp file first, then read from file in Python script. Or use `curl` with env vars.

12. **Heredoc with special chars** — Shell heredoc (`cat << 'EOF'`) fails when content contains unmatched quotes, em dashes, or `$()` patterns. **Fix:** Write content via Python `open().write()` or `write_file` tool instead.

12. **Docker owns settings.json** — When OpenHands GUI runs in Docker, `~/.openhands/settings.json` is created by root. Editing requires `sudo`. Fix: `sudo python3 -c "import json; ..."` or `sudo sed`.

13. **Vilao combo routing** — Vilao supports multi-model fallback on a single API key. Configure in Vilao dashboard: "Combo định tuyến" → add models with priority order. OpenHands sends `model: gpt-5.5`, Vilao auto-falls back to DeepSeek/Qwen if primary fails.

14. **Docker container settings vs host settings** — OpenHands GUI reads settings from INSIDE the container (`/.openhands/settings.json`), NOT from `~/.openhands/settings.json` on host. The host file is mounted but the container may have its own copy. Use `docker exec openhands-app cat /.openhands/settings.json` to check.

15. **No Electron desktop app** — OpenHands has no native desktop app (unlike Hermes Desktop). Use Chrome app-mode for desktop feel: `google-chrome --app=http://localhost:3000 --class=openhands --user-data-dir=/tmp/openhands-chrome`. Create `.desktop` file with `StartupWMClass=openhands` for proper taskbar grouping. Aliases: `oh` (app-mode), `oh-browser` (normal browser).

16. **Vilao combo routing response model** — When Vilao combo routes, the response `model` field shows the ACTUAL model used (e.g., `claude-opus-4.7`), not the requested model (`gpt-5.5`). This is normal — Vilao picks the best available from the combo.

17. **Sandbox container port mapping** — Each sandbox gets random host ports mapped to 8000/8001/8011/8012. Don't hardcode sandbox ports. Use `docker ps` to find them dynamically.

18. **VILAO_LLM_KEY in .env** — Convention: store Vilao LLM key as `VILAO_LLM_KEY` in `~/.hermes/.env`. Separate from `VILAO_TOKEN` (PAT for management API). Delegate script reads from .env.

## When to Use OpenHands vs Hermes/Codex

```
OpenHands:  GitHub issue → auto fix → PR (CI/CD)
            Very large refactors (50+ files)
            Sandbox isolation needed
            Headless batch processing

Hermes:     Everything else (research, docs, design, management)
            Daily coding (1-10 files)
            Multi-platform tasks
            Memory + skills + cron needed

Codex:      OpenAI model-specific tasks
            Parallel subagent workflows
            Terminal-native coding
```

## Production Deployment

### Systemd Auto-Start Service
```bash
# ~/.config/systemd/user/openhands.service
[Unit]
Description=OpenHands AI Coding Agent GUI
After=docker.service
Requires=docker.service

[Service]
Type=simple
ExecStartPre=-/usr/bin/docker stop openhands-app
ExecStartPre=-/usr/bin/docker rm openhands-app
ExecStart=/usr/bin/docker run --name openhands-app --restart unless-stopped \
  -e AGENT_SERVER_IMAGE_REPOSITORY=ghcr.io/openhands/agent-server \
  -e AGENT_SERVER_IMAGE_TAG=1.29.0-python \
  -e LOG_ALL_EVENTS=true \
  -e SANDBOX_RUNTIME_CONTAINER_IMAGE=ghcr.io/openhands/agent-server:1.29.0-python \
  -e OH_WEB_URL=http://localhost:3000 \
  -e SANDBOX_CONTAINER_URL_PATTERN=http://localhost:{port} \
  -e SANDBOX_USE_HOST_NETWORK=true \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v /home/hoangminh/.openhands:/.openhands \
  -p 3000:3000 \
  --add-host host.docker.internal:host-gateway \
  docker.openhands.dev/openhands/openhands:latest
ExecStop=/usr/bin/docker stop openhands-app
Restart=on-failure
RestartSec=10

[Install]
WantedBy=default.target
```

**NOTE:** The ExecStart command MUST include the 3 sandbox fix env vars (OH_WEB_URL, SANDBOX_CONTAINER_URL_PATTERN, SANDBOX_USE_HOST_NETWORK) or every conversation will fail.

```bash
systemctl --user daemon-reload
systemctl --user enable openhands.service
```

### Desktop Shortcut
```bash
# ~/.local/share/applications/openhands.desktop
[Desktop Entry]
Name=OpenHands
Comment=AI Coding Agent - OpenHands GUI
Exec=bash -c 'xdg-open http://localhost:3000'
Icon=utilities-terminal
Terminal=false
Type=Application
Categories=Development;IDE;
```

### Shell Aliases
```bash
# Add to ~/.bashrc or ~/.zshrc
alias oh='xdg-open http://localhost:3000'
alias oh-start='docker start openhands-app'
alias oh-stop='docker stop openhands-app'
alias oh-restart='docker restart openhands-app'
alias oh-logs='docker logs -f openhands-app'
alias oh-status='docker ps | grep openhands'
```

### Agent Settings Optimization
Inside container (`/.openhands/settings.json`):
- `max_iterations`: 100 (default 500 is too high)
- `reasoning_effort`: "high"
- `enable_sub_agents`: true
- `num_retries`: 8
- `timeout`: 600
- `max_message_chars`: 50000
- `condenser.max_size`: 300
- `confirmation_mode`: false (auto-approve)

### MCP Inside Container
```json
// /.openhands/mcp.json (inside Docker container)
{
  "mcpServers": {
    "fetch": {"command": "uvx", "args": ["mcp-server-fetch"]},
    "github": {"command": "docker", "args": ["exec", "-i", "fervent_cannon", "node", "dist/index.js"]}
  }
}
```

## CRITICAL: Sandbox Error on Linux Docker

**Symptom:** `500: Sandbox entered error state: oh-agent-server-xxxxx`

**Root cause:** OpenHands Docker on Linux has a known networking bug — sandbox containers can't connect back to the main container via `host.docker.internal`. GitHub issues: #12229, #12500, #12502, #12528, #12867.

**Fix (MANDATORY on Linux):** Add these 3 env vars to the Docker run command:

```bash
docker run -d \
  --name openhands-app \
  -e OH_WEB_URL=http://localhost:3000 \
  -e SANDBOX_CONTAINER_URL_PATTERN=http://localhost:{port} \
  -e SANDBOX_USE_HOST_NETWORK=true \
  -e AGENT_SERVER_IMAGE_REPOSITORY=ghcr.io/openhands/agent-server \
  -e AGENT_SERVER_IMAGE_TAG=1.29.0-python \
  -e SANDBOX_RUNTIME_CONTAINER_IMAGE=ghcr.io/openhands/agent-server:1.29.0-python \
  -v /var/run/docker.sock:/var/run/docker.sock \
  -v ~/.openhands:/.openhands \
  -p 3000:3000 \
  --add-host host.docker.internal:host-gateway \
  docker.openhands.dev/openhands/openhands:latest
```

**Without these 3 env vars, every conversation will fail with sandbox error.**

The `{port}` in `SANDBOX_CONTAINER_URL_PATTERN` is a literal placeholder — OpenHands substitutes the dynamic sandbox port.

**Additional notes:**
- Requires OpenHands v1.2+ (includes fix #12236 for host.docker.internal)
- `SANDBOX_USE_HOST_NETWORK=true` makes sandbox share host network namespace
- If accessing from remote browser (not localhost), replace `localhost` with `$(hostname -f)` or LAN IP

## Docker Sandbox Management

OpenHands spawns `oh-agent-server-*` containers per conversation. They accumulate!

```bash
# Clean up all sandbox containers
docker ps -a --filter "name=oh-agent" --format "{{.Names}}" | xargs docker rm -f 2>/dev/null
```

See `references/docker-sandbox-management.md` for full lifecycle, error states, app-mode shortcuts, monitoring.

## References

- OpenHands Index: https://openhands.dev/blog/openhands-index
- SWE-bench: https://www.swebench.com/
- SDK docs: https://docs.openhands.dev/sdk
- CLI docs: https://docs.openhands.dev/openhands/usage/cli
- GitHub: https://github.com/OpenHands/OpenHands (77K+ stars)
- `references/vilao-api.md` — Vilao.ai API reference (management + LLM endpoints, marketplace, combo routing)
- `references/vilao-combo-routing.md` — Vilao combo routing setup, providers, pricing, pitfalls (session 2026-06-19)
- `references/model-benchmarks.md` — OpenHands Index model benchmarks
- `references/docker-sandbox-management.md` — Sandbox lifecycle, cleanup, app-mode shortcuts, monitoring


## Examples

```bash
# Trigger: skill_view(name='openhands-agent')
# Category: devops
# Use when task matches this skill's domain
# Follow numbered steps, verify after each major step
```

## Verification

- OpenHands running? (check process)
- Agent accessible? (health check)
- Sandbox working? (test file ops)
- Output correct? (verify results)

## Integration

- openhands-agent → openhands-setup (initial setup)
- openhands-agent → agent-orchestration (multi-agent)
- openhands-agent → codex-cli-automation (alternative)
- openhands-agent → claude-code (alternative)