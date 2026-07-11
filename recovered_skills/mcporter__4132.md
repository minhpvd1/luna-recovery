---
name: mcporter
description: >
  Use mcporter CLI to list, configure, authenticate, and cache MCP tools.
  Triggers on 'mcporter', 'mcp tools', 'mcp auth', 'mcp cache'.
version: 1.1.0
lifecycle: active
tags: [mcp, tools, authentication, cache, cli]
related_skills: [native-mcp, mcp-config, fastmcp]
tier: 3
priority: 50
pinned: false---

# MCPorter — MCP Tool Management

Use mcporter CLI to list, configure, authenticate, and cache MCP tools.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: mcporter


## Commands

```bash
# List available MCP tools
mcporter list

# Show tool details
mcporter info <tool-name>

# Authenticate MCP server
mcporter auth <server-name>

# Cache tool schemas
mcporter cache refresh

# Clear cache
mcporter cache clear
```

## Tool Discovery

```bash
# List all tools from all servers
mcporter list --all

# List tools from specific server
mcporter list --server github

# Search tools by name
mcporter search "pull request"
```

## Authentication

```bash
# Authenticate GitHub MCP
mcporter auth github --token $GITHUB_TOKEN

# Authenticate n8n MCP
mcporter auth n8n --url http://localhost:5678 --key $N8N_API_KEY

# Check auth status
mcporter auth status
```

## Cache Management

```bash
# Cache all tool schemas (reduces API calls)
mcporter cache refresh

# Cache specific server
mcporter cache refresh --server github

# Show cache stats
mcporter cache stats

# Clear cache
mcporter cache clear
```

## MCPorter Workflow

```
1. Discovery: mcporter list → see all available tools
2. Authentication: mcporter auth <server> → configure access
3. Caching: mcporter cache refresh → pre-load schemas
4. Usage: tools auto-discovered via MCP protocol
5. Maintenance: mcporter cache clear → reset if stale
```

## Tool Schema Caching

```bash
# Refresh all cached schemas
mcporter cache refresh

# Refresh specific server
mcporter cache refresh --server github

# Show cache stats
mcporter cache stats

# Clear cache
mcporter cache clear
```

## Server Configuration

```yaml
# ~/.hermes/config.yaml
mcp:
  servers:
    github:
      type: stdio
      command: docker
      args: [run, --rm, -i, -e, GITHUB_PERSONAL_ACCESS_TOKEN, ghcr.io/github/github-mcp-server]
      env:
        GITHUB_PERSONAL_ACCESS_TOKEN: ${GITHUB_TOKEN}
    n8n:
      type: stdio
      command: npx
      args: [n8n-mcp]
      env:
        N8N_API_URL: http://localhost:5678
        N8N_API_KEY: ${N8N_API_KEY}
    context7:
      type: http
      url: https://mcp.context7.com/mcp
```

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| Server not found | Not in config | Add to config.yaml |
| Connection refused | Server not running | Start server or Docker |
| Auth failed | Wrong token | Check .env |
| 403 Forbidden | Missing scopes | Add scopes to token |
| Timeout | Network issue | Check connectivity |

## Pitfalls

1. **Token storage** — mcporter stores tokens in `~/.mcporter/`. Ensure proper file permissions (600).
2. **Cache staleness** — tool schemas may change. Refresh cache after MCP server updates.
3. **Multiple servers** — same tool name may exist on multiple servers. Use `--server` to disambiguate.
4. **Auth expiry** — OAuth tokens expire. Check `mcporter auth status` periodically.
- **Connection timeout** — MCP servers may hang. Set explicit timeout in config.
- **Tool name collision** — multiple MCP servers may register same tool name. Namespace carefully.

## Verification

```bash
# Check mcporter installed
which mcporter 2>/dev/null && echo "✅ mcporter: $(mcporter --version 2>&1)" || echo "⚠️ mcporter: not installed"

# List tools
mcporter list 2>/dev/null | head -10
```


## Examples

```bash
# Load this skill when relevant triggers match
skill_view(name='mcporter')
# Follow the numbered steps in the skill
# Verify results after each major step
```

## Cross-References

- native-mcp — MCP client implementation
- mcp-config — MCP server configuration
- fastmcp — build custom MCP servers

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

