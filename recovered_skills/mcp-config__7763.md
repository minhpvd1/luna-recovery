---
name: mcp-config
description: >
  Configure and troubleshoot MCP server connections — GitHub, n8n, Context7,
  and custom servers. Triggers on 'mcp config', 'mcp setup', 'mcp troubleshoot'.
version: 1.1.0
lifecycle: active
tags: [mcp, configuration, servers, github, n8n, context7]
related_skills: [native-mcp, mcporter, fastmcp]
tier: 3
priority: 50
pinned: false---

# MCP Server Configuration

Hướng dẫn configure, troubleshoot, và security cho MCP servers trong Hermes.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: mcp config


## Active MCP Servers

| Server | Type | Transport | Status |
|--------|------|-----------|--------|
| github | GitHub API | stdio | ✅ Active |
| n8n | n8n Workflow | stdio | ✅ Active |
| n8n-mcp | n8n Extended | stdio | ✅ Active |
| context7 | Library Docs | HTTP | ✅ Active |

## GitHub MCP Server

### Token Scopes

Classic PAT cần đúng scopes cho từng toolset:

| Toolset | Required Scope |
|---------|---------------|
| repos | `repo` |
| issues | `repo` |
| pull_requests | `repo` |
| actions | `repo`, `workflow` |
| gists | `gist` |
| discussions | `repo` |
| secret_protection | `repo`, `security_events` |

### Configuration

```yaml
# ~/.hermes/config.yaml
mcp:
  servers:
    github:
      type: stdio
      command: docker
      args:
        - run
        - --rm
        - -i
        - -e
        - GITHUB_PERSONAL_ACCESS_TOKEN
        - ghcr.io/github/github-mcp-server
      env:
        GITHUB_PERSONAL_ACCESS_TOKEN: ${GITHUB_TOKEN}
```

### Toolset Selection

```yaml
# Limit toolsets to reduce token overhead
env:
  GITHUB_TOOLSETS: "actions,code_security,copilot,dependabot,discussions,gists,git,issues,labels,orgs,projects,pull_requests,repos,secret_protection,security_advisories,stargazers,users,context"
```

## n8n MCP Server

```yaml
mcp:
  servers:
    n8n:
      type: stdio
      command: npx
      args:
        - n8n-mcp
      env:
        N8N_API_URL: http://localhost:5678
        N8N_API_KEY: ${N8N_API_KEY}
```

## Context7 (Remote HTTP)

```yaml
mcp:
  servers:
    context7:
      type: http
      url: https://mcp.context7.com/mcp
```

## Troubleshooting

### Common Issues

| Issue | Cause | Fix |
|-------|-------|-----|
| "MCP server not found" | Server not in config | Add to `~/.hermes/config.yaml` |
| "Connection refused" | Server not running | Start server or check Docker |
| "Authentication failed" | Wrong/missing token | Check token in .env |
| "403 Forbidden" | Missing scopes | Add required scopes to token |
| "Tool not available" | Toolset not enabled | Check GITHUB_TOOLSETS |
| "Timeout" | Network issue | Check connectivity, increase timeout |

### Debug Commands

```bash
# Check MCP server status
hermes mcp status

# List available tools
hermes mcp tools

# Test specific server
hermes mcp test github

# Check Docker containers
docker ps | grep mcp

# Check .env variables
grep -E "GITHUB_TOKEN|N8N_API_KEY" ~/.hermes/.env | sed 's/=.*/=***/'
```

### 9Router (Local AI Gateway)

```bash
# Check 9Router status
systemctl --user status 9router

# Restart 9Router
systemctl --user restart 9router

# Check 9Router config
cat ~/.config/9router/config.yaml

# Test 9Router endpoint
curl -s http://127.0.0.1:9377/health
```

## Docker Orphan Container Cleanup

GitHub MCP runs in Docker with `--rm`, but when Hermes sessions die abruptly
(Ctrl+C, terminal close, crash), the container is NOT removed — it keeps running
as an orphan. Multiple sessions = multiple orphan containers, each eating ~200-400MB
RAM and spawning new ones on next session start.

**Symptoms:** System slowdown, RAM exhaustion, high load average, `docker ps` showing
many `github-mcp-server` containers.

**Detection:**
```bash
# Count orphan GitHub MCP containers (should be 0 or 1)
docker ps -q --filter "ancestor=ghcr.io/github/github-mcp-server" | wc -l
```

**Cleanup:**
```bash
# Stop ALL GitHub MCP containers (MCP will spawn a fresh one on next session)
docker ps -q --filter "ancestor=ghcr.io/github/github-mcp-server" | xargs -r docker stop

# Then prune stopped containers
docker container prune -f
```

**Prevention:** Add to cron or self-healing script:
```bash
# Stop orphan GitHub MCP containers (keep 0 — MCP spawns fresh on demand)
docker ps -q --filter "ancestor=ghcr.io/github/github-mcp-server" | xargs -r docker stop 2>/dev/null
```

## Token Recovery: gh CLI Fallback

When GITHUB_TOKEN is missing from .env but `gh` CLI is authenticated, extract the
token directly:

```python
# Use execute_code (bash $(...) may fail with syntax errors in terminal tool)
import subprocess
token = subprocess.run(['gh', 'auth', 'token'], capture_output=True, text=True).stdout.strip()

# Append to .env
with open('/home/hoangminh/.hermes/.env', 'a') as f:
    f.write(f'\nGITHUB_TOKEN={token}\n')
```

Verify: `curl -s -H "Authorization: token $TOKEN" https://api.github.com/user | grep login`

**Note:** `gh auth token` returns an OAuth token (gho_...) tied to the gh CLI session.
For long-term use, create a Classic PAT or Fine-grained token via GitHub Settings.
The gh CLI token may expire if gh re-authenticates.

## Pitfalls

1. **Docker not running** — GitHub MCP requires Docker. Check `docker info` before troubleshooting MCP.
2. **Token in .env, not config.yaml** — NEVER put tokens directly in config.yaml. Use `${VARIABLE}` syntax pointing to .env.
3. **Toolset bloat** — enabling all GitHub toolsets adds 50+ tools to context. Disable unused toolsets to save tokens.
4. **HTTP vs stdio** — Context7 uses HTTP transport (remote). GitHub/n8n use stdio (local). Don't mix up transport types.
5. **9Router security** — 9Router MUST bind to `127.0.0.1` only (not `0.0.0.0`). Check with `ss -tlnp | grep 9377`.
6. **n8n API key** — n8n API key must have proper permissions. Create in n8n Settings → API → Create API Key.
7. **MCP server restart** — after config changes, restart Hermes or run `hermes mcp restart`. Config is NOT hot-reloaded.
8. **Orphan Docker containers** — sessions killed abruptly leave MCP containers running. Check `docker ps` for duplicates. Each orphan eats 200-400MB RAM. See "Docker Orphan Container Cleanup" above.
9. **Missing GITHUB_TOKEN in .env** — config.yaml references `${GITHUB_TOKEN}` but .env may not have it. MCP retries silently with "invalid or expired token" warnings, adding latency. Fix: add token to .env (see "Token Recovery" above).
10. **Connection timeout** — MCP servers may hang. Set explicit timeout in config.
11. **Tool name collision** — multiple MCP servers may register same tool name. Namespace carefully.
12. **Provider latency variance** — same MCP tools feel slower/faster depending on LLM provider endpoint latency. Ping endpoints with `curl -w "%{time_starttransfer}"` to diagnose. Not an MCP issue.

## Verification

```bash
# Check all MCP servers configured
grep -A5 "mcp:" ~/.hermes/config.yaml 2>/dev/null | head -20

# Check .env has required tokens
for var in GITHUB_TOKEN N8N_API_KEY; do
    grep -q "^$var=" ~/.hermes/.env 2>/dev/null && echo "✅ $var: set" || echo "⚠️ $var: missing"
done

# Test MCP connectivity
hermes mcp status 2>/dev/null || echo "⚠️ hermes mcp command not available"

# Check Docker
docker info > /dev/null 2>&1 && echo "✅ Docker: running" || echo "❌ Docker: not running"
```


## Examples

```bash
# Trigger: skill_view(name='mcp-config')
# Category: mcp
# Follow numbered steps, verify after each major step
```

## Cross-References

- native-mcp — MCP client implementation details
- mcporter — MCP tool authentication and caching
- fastmcp — build custom MCP servers

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

