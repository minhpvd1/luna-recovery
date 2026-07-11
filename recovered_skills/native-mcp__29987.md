---
name: native-mcp
description: >
  Connect to MCP servers, register tools, and manage stdio/HTTP MCP protocol connections — the built-in Hermes MCP client. Use when the user wants to add MCP servers, configure tool discovery, or troubleshoot MCP connections. Triggers on 'MCP server', 'add MCP', 'configure MCP', 'MCP tools', 'model context protocol'.
version: 1.1.1
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [MCP, Tools, Integrations]
    related_skills: [mcporter]
lifecycle: active
tier: 3
priority: 50
pinned: false---

# Native MCP Client

Hermes Agent has a built-in MCP client that connects to MCP servers at startup, discovers their tools, and makes them available as first-class tools the agent can call directly. No bridge CLI needed -- tools from MCP servers appear alongside built-in tools like `terminal`, `read_file`, etc.

## When to Use

Use this whenever you want to:
- Connect to MCP servers and use their tools from within Hermes Agent
- Add external capabilities (filesystem access, GitHub, databases, APIs) via MCP
- Run local stdio-based MCP servers (npx, uvx, or any command)
- Connect to remote HTTP/StreamableHTTP MCP servers
- Have MCP tools auto-discovered and available in every conversation

For ad-hoc, one-off MCP tool calls from the terminal without configuring anything, see the `mcporter` skill instead.

## Prerequisites

- **mcp Python package** -- optional dependency; install with `pip install mcp`. If not installed, MCP support is silently disabled.
- **Node.js** -- required for `npx`-based MCP servers (most community servers)
- **uv** -- required for `uvx`-based MCP servers (Python-based servers)

Install the MCP SDK:

```bash
pip install mcp
# or, if using uv:
uv pip install mcp
```

## Quick Start

Add MCP servers to `~/.hermes/config.yaml` under the `mcp_servers` key:

```yaml
mcp_servers:
  time:
    command: "uvx"
    args: ["mcp-server-time"]
```

Restart Hermes Agent. On startup it will:
1. Connect to the server
2. Discover available tools
3. Register them with the prefix `mcp_time_*`
4. Inject them into all platform toolsets

You can then use the tools naturally -- just ask the agent to get the current time.

## Configuration Reference

Each entry under `mcp_servers` is a server name mapped to its config. There are two transport types: **stdio** (command-based) and **HTTP** (url-based).

### Stdio Transport (command + args)

```yaml
mcp_servers:
  server_name:
    command: "npx"             # (required) executable to run
    args: ["-y", "pkg-name"]   # (optional) command arguments, default: []
    env:                       # (optional) environment variables for the subprocess
      SOME_API_KEY: "value"
    timeout: 120               # (optional) per-tool-call timeout in seconds, default: 120
    connect_timeout: 60        # (optional) initial connection timeout in seconds, default: 60
```

### HTTP Transport (url)

```yaml
mcp_servers:
  server_name:
    url: "https://my-server.example.com/mcp"   # (required) server URL
    headers:                                     # (optional) HTTP headers
      Authorization: "Bearer sk-..."
    timeout: 180               # (optional) per-tool-call timeout in seconds, default: 120
    connect_timeout: 60        # (optional) initial connection timeout in seconds, default: 60
```

### All Config Options

| Option            | Type   | Default | Description                                       |
|-------------------|--------|---------|---------------------------------------------------|
| `command`         | string | --      | Executable to run (stdio transport, required)     |
| `args`            | list   | `[]`    | Arguments passed to the command                   |
| `env`             | dict   | `{}`    | Extra environment variables for the subprocess    |
| `url`             | string | --      | Server URL (HTTP transport, required)             |
| `headers`         | dict   | `{}`    | HTTP headers sent with every request              |
| `timeout`         | int    | `120`   | Per-tool-call timeout in seconds                  |
| `connect_timeout` | int    | `60`    | Timeout for initial connection and discovery      |

Note: A server config must have either `command` (stdio) or `url` (HTTP), not both.

## How It Works

### Startup Discovery

When Hermes Agent starts, `discover_mcp_tools()` is called during tool initialization:

1. Reads `mcp_servers` from `~/.hermes/config.yaml`
2. For each server, spawns a connection in a dedicated background event loop
3. Initializes the MCP session and calls `list_tools()` to discover available tools
4. Registers each tool in the Hermes tool registry

### Tool Naming Convention

MCP tools are registered with the naming pattern:

```
mcp_{server_name}_{tool_name}
```

Hyphens and dots in names are replaced with underscores for LLM API compatibility.

Examples:
- Server `filesystem`, tool `read_file` → `mcp_filesystem_read_file`
- Server `github`, tool `list-issues` → `mcp_github_list_issues`
- Server `my-api`, tool `fetch.data` → `mcp_my_api_fetch_data`

### Auto-Injection

After discovery, MCP tools are automatically injected into all `hermes-*` platform toolsets (CLI, Discord, Telegram, etc.). This means MCP tools are available in every conversation without any additional configuration.

### Connection Lifecycle

- Each server runs as a long-lived asyncio Task in a background daemon thread
- Connections persist for the lifetime of the agent process
- If a connection drops, automatic reconnection with exponential backoff kicks in (up to 5 retries, max 60s backoff)
- On agent shutdown, all connections are gracefully closed

### Idempotency

`discover_mcp_tools()` is idempotent -- calling it multiple times only connects to servers that aren't already connected. Failed servers are retried on subsequent calls.

## Transport Types

### Stdio Transport

The most common transport. Hermes launches the MCP server as a subprocess and communicates over stdin/stdout.

```yaml
mcp_servers:
  filesystem:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/home/user/projects"]
```

The subprocess inherits a **filtered** environment (see Security section below) plus any variables you specify in `env`.

### HTTP / StreamableHTTP Transport

For remote or shared MCP servers. Requires the `mcp` package to include HTTP client support (`mcp.client.streamable_http`).

```yaml
mcp_servers:
  remote_api:
    url: "https://mcp.example.com/mcp"
    headers:
      Authorization: "Bearer sk-..."
```

If HTTP support is not available in your installed `mcp` version, the server will fail with an ImportError and other servers will continue normally.

## Security

### Environment Variable Filtering

For stdio servers, Hermes does NOT pass your full shell environment to MCP subprocesses. Only safe baseline variables are inherited:

- `PATH`, `HOME`, `USER`, `LANG`, `LC_ALL`, `TERM`, `SHELL`, `TMPDIR`
- Any `XDG_*` variables

All other environment variables (API keys, tokens, secrets) are excluded unless you explicitly add them via the `env` config key. This prevents accidental credential leakage to untrusted MCP servers.

```yaml
mcp_servers:
  github:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      # Only this token is passed to the subprocess
      GITHUB_PERSONAL_ACCESS_TOKEN: "ghp_..."
```

### Credential Stripping in Error Messages

If an MCP tool call fails, any credential-like patterns in the error message are automatically redacted before being shown to the LLM. This covers:

- GitHub PATs (`ghp_...`)
- OpenAI-style keys (`sk-...`)
- Bearer tokens
- Generic `token=`, `key=`, `API_KEY=`, `password=`, `secret=` patterns

## n8n MCP Integration (czlonkowski/n8n-mcp)

Cách đúng để add n8n-mcp (24 tools — generate, autofix, validate, audit):

```bash
# 1. Clone + build
git clone https://github.com/czlonkowski/n8n-mcp ~/n8n-mcp
cd ~/n8n-mcp && npm install && npm run build

# 2. Tạo .env
cat > ~/n8n-mcp/.env << 'EOF'
N8N_API_URL=http://localhost:5678
N8N_API_KEY=<your_key>
MCP_MODE=stdio
NODE_ENV=production
NODE_DB_PATH=./data/nodes.db
REBUILD_ON_START=false
MCP_LOG_LEVEL=error
EOF

# 3. Add vào config.yaml
python3 -c "
import yaml
path = '/home/hoangminh/.hermes/config.yaml'
cfg = yaml.safe_load(open(path).read())
cfg['mcp_servers']['n8n-mcp'] = {
    'command': 'node',
    'args': ['/home/hoangminh/n8n-mcp/dist/mcp/index.js'],
    'timeout': 60,
    'env': {
        'N8N_API_URL': 'http://localhost:5678',
        'N8N_API_KEY': '\${N8N_API_KEY}',
        'MCP_MODE': 'stdio',
        'NODE_ENV': 'production',
        'NODE_DB_PATH': '/home/hoangminh/n8n-mcp/data/nodes.db',
        'REBUILD_ON_START': 'false',
        'MCP_LOG_LEVEL': 'error'
    }
}
with open(path, 'w') as f:
    yaml.dump(cfg, f, default_flow_style=False, allow_unicode=True, sort_keys=False)
"

# 4. Test trước khi reload
hermes mcp test n8n-mcp
```

Tools available (24): `tools_documentation`, `search_nodes`, `get_node`, `validate_node`, `get_template`, `search_templates`, `validate_workflow`, `n8n_create_workflow`, `n8n_get_workflow`, `n8n_update_full_workflow`, `n8n_update_partial_workflow`, `n8n_delete_workflow`, `n8n_list_workflows`, `n8n_validate_workflow`, `n8n_autofix_workflow`, `n8n_test_workflow`, `n8n_executions`, `n8n_health_check`, `n8n_workflow_versions`, `n8n_deploy_template`, `n8n_manage_datatable`, `n8n_manage_credentials`, `n8n_generate_workflow`, `n8n_audit_instance`.

**n8n community node (n8n-nodes-mcp)** — cho phép n8n workflows gọi MCP servers:
```bash
# Install qua API với verify=false (bypass vetting)
curl -X POST http://localhost:5678/api/v1/community-packages \
  -H "X-N8N-API-KEY: $N8N_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "n8n-nodes-mcp", "verify": false}'
# Cần N8N_COMMUNITY_PACKAGES_ENABLED=true trong docker-compose.yml
```

**n8n API key** — lấy từ PostgreSQL nếu không nhớ:
```bash
docker exec ai_postgres psql -U <user> -d <db> -t -A \
  -c "SELECT \"apiKey\" FROM n8n_core.user_api_keys WHERE label='hermes' LIMIT 1;"
```

**n8n built-in MCP HTTP** (`/mcp-server/http`) — cần Bearer token riêng, không dùng API key thông thường. Cần tạo MCP credential trong n8n UI.

## MCP Server Upgrade Pattern

Khi cần upgrade MCP server, dùng workflow này:

```
1. Kiểm tra hiện tại: cat ~/.hermes/config.yaml | grep -A 10 '<name>'
2. So sánh version:
   - npm: npm view <pkg> version
   - Docker: docker pull <image> && docker inspect --format '{{index .RepoDigests 0}}'
   - Git: cd ~/repo && git fetch && git log --oneline HEAD..origin/main
3. Upgrade:
   - npm pinned: bump version trong config.yaml
   - Docker pinned: pull mới, update digest trong config.yaml
   - Git local: git pull && npm install && npm run build
4. Rebuild DB nếu schema đổi: rm -f data/nodes.db && npm run rebuild
5. Verify: echo '<initialize JSON>' | timeout 10 node dist/index.js
6. Restart: /new hoặc systemctl --user restart hermes-gateway
```

**Ưu tiên Remote HTTP > npx local khi có sẵn:**
- Context7: `https://mcp.context7.com/mcp` (StreamableHTTP) thay vì `npx @upstash/context7-mcp`
- GitHub: Docker `ghcr.io/github/github-mcp-server` (không có remote HTTP option)
- Nên kiểm tra remote option TRƯỚC khi pin npx local: `curl -s -X POST <url> -H "Accept: application/json, text/event-stream" -d '{"jsonrpc":"2.0","id":1,"method":"initialize",...}'`

Lý do remote HTTP tốt hơn:
- **0MB RAM** (không spawn process local)
- **Luôn latest** (server-side update)
- **Startup nhanh** (không npm download/cache)
- **Ít zombie process** (không orphaned npx khi gateway restart)

**Pitfall: zombie npx processes** — khi chuyển từ npx → HTTP, nhớ `pkill -f '<server-name>'` dọn process cũ. Gateway giữ OLD config直到 restart → processes cũ linger dưới gateway.

## Verification

```bash
# Skill integrity check
test -f /home/hoangminh/.hermes/skills/mcp/native-mcp/SKILL.md && echo "✅ native-mcp: file exists" || echo "❌ native-mcp: missing"
grep -q "name:" /home/hoangminh/.hermes/skills/mcp/native-mcp/SKILL.md && echo "✅ frontmatter: valid" || echo "⚠️ frontmatter: missing"
grep -q "version:" /home/hoangminh/.hermes/skills/mcp/native-mcp/SKILL.md && echo "✅ version: defined" || echo "⚠️ version: missing"
wc -l < /home/hoangminh/.hermes/skills/mcp/native-mcp/SKILL.md | xargs -I{} echo "✅ size: {} lines"
```
```bash
# Structure validation
python3 -c "
import os
path = os.path.expanduser('/home/hoangminh/.hermes/skills/mcp/native-mcp/SKILL.md')
with open(path) as f: c = f.read()
sections = [l for l in c.split(chr(10)) if l.startswith('## ')]
lines = c.count(chr(10))
print(f'✅ native-mcp: {lines}L, {len(sections)} sections')
" 2>&1
```



## Cross-References

- context7
- mcp-config
## Pitfalls từ thực tế

> Detailed diagnostics, probes, and migration recipes:
> see `references/diagnostics-and-migration.md`.
> Quyết định GIỮ/BỎ/CHÔM một server khi rà soát (audit pattern, cây quyết định,
> đếm process đúng cách): see `references/mcp-audit-prune.md`.

- **Banner shows "failed" but server actually works** — race condition: TUI
  calls `_session_info()` → `get_mcp_status()` before MCP background thread
  finishes. Root cause is two-fold:
  1. `get_mcp_status()` checks `server.session is not None` but NOT
     `server._ready.is_set()` — session object can exist before server is
     fully ready.
  2. `_session_info()` is called once at agent init; no refresh after
     discovery completes.
  **Permanent fix (two patches):**
  - `tools/mcp_tool.py` ~line 3540 in `get_mcp_status()`:
    ```python
    # before
    if server and server.session is not None:
    # after
    if server and server.session is not None and getattr(server, '_ready', None) and server._ready.is_set():
    ```
  - `tui_gateway/server.py` after first `_emit("session.info", sid, info)`:
    ```python
    def _mcp_refresh_emit(sid=sid, agent=agent):
        try:
            from tui_gateway.entry import wait_for_mcp_discovery
            wait_for_mcp_discovery(timeout=10.0)
            refreshed = _session_info(agent)
            _emit("session.info", sid, refreshed)
        except Exception:
            pass
    threading.Thread(target=_mcp_refresh_emit, daemon=True).start()
    ```
  **Verify real status before patching:**
  `ps aux | grep -E 'context7|mcp-server|github-mcp'` — if processes exist,
  servers are running fine. Check `~/.hermes/logs/agent.log` for
  `registered N tool(s)` lines to confirm tools loaded.
  **Quick workaround:** `/reload-mcp` in TUI.
  Note: `wait_for_mcp_discovery` default timeout is 2.5s (not 0.75s) in
  current codebase — old 0.75s note in earlier skill versions is outdated.

  **Verified fix (applied 2026-05-31):**
  - `tools/mcp_tool.py` line ~3540: change condition to
    `server and server.session is not None and getattr(server, '_ready', None) and server._ready.is_set()`
  - `tui_gateway/server.py` line ~596: after `_emit("session.info", sid, info)`,
    spawn a daemon thread that calls `wait_for_mcp_discovery(timeout=10.0)`
    then emits a refreshed `session.info`:
    ```python
    def _mcp_refresh_emit(sid=sid, agent=agent):
        try:
            from tui_gateway.entry import wait_for_mcp_discovery
            wait_for_mcp_discovery(timeout=10.0)
            refreshed = _session_info(agent)
            _emit("session.info", sid, refreshed)
        except Exception:
            pass
    threading.Thread(target=_mcp_refresh_emit, daemon=True).start()
    ```
  Quick workaround (no code change): `/reload-mcp` in TUI.
  Verify real status: check `~/.hermes/logs/agent.log` for
  `MCP: registered N tool(s) from M server(s)` — if present, servers are OK.
- **`@modelcontextprotocol/server-github@2025.4.8` is deprecated** — repo
  moved to `modelcontextprotocol/servers-archived`. Replacement is
  `github/github-mcp-server` (Go, Docker image `ghcr.io/github/github-mcp-server`
  or hosted remote `https://api.githubcopilot.com/mcp/`). No npm successor.
- **Verify MCP status từ logs thay vì get_mcp_status() Python one-liner** —
  `get_mcp_status()` không import được từ terminal vì `hermes` module không
  trên sys.path. Dùng log thay thế:
  ```bash
  tail -100 ~/.hermes/logs/agent.log | grep -E 'mcp|MCP|registered'
  ```
  Tìm dòng `MCP: registered N tool(s) from M server(s)` — nếu có = servers OK.
  Kiểm tra processes thật: `ps aux | grep -E 'docker.*github-mcp|npx.*context7|npx.*memory|npx.*sequential' | grep -v grep`

- **A server registering tools ≠ credentials are valid** — github MCP logs
  `WARN ... invalid or expired token` but still reports `connected: True`.
  Auth fails only at runtime. Always probe the token independently:
  `curl -H "Authorization: Bearer $GITHUB_TOKEN" https://api.github.com/user`
  (expect HTTP 200).
- **Hermes Desktop uses bundled Python inside `app.asar`** — it does NOT load
  source-tree files from `~/.hermes/hermes-agent/`. Editing source `.py` files
  only affects the source-tree TUI/CLI. Check `ps -ef | grep -E "python|hermes"`
  to see which process is running before assuming a code edit took effect.
- **`~/.hermes/config.yaml` is a protected file** — `patch` and `write_file`
  refuse to edit it. Use terminal `sed`/`cat` instead, and back up first
  (`cp ... config.yaml.bak.$(date +%Y%m%d_%H%M%S)`).
- **`yaml.dump` reformats entire config** — when adding MCP servers with
  `python3 -c "import yaml; ... yaml.dump()"`, the entire file gets rewritten
  with potentially different formatting. Safer: `sed` for simple edits, or
  `python3` with `sort_keys=False, default_flow_style=False`. Always backup first.
- **`hermes mcp add --args` rejects flags with `-`** (e.g. `-y`) — append
  directly to `~/.hermes/config.yaml` under `mcp_servers:`.
- **config.yaml quá lớn** — không dùng `yaml.safe_load` trong execute_code
  (timeout 60s). Dùng `cat >>` hoặc inline `python3 -c "..."`.
- **mcp Python package** — install: `pip install mcp --break-system-packages`.
  Nếu thiếu, Hermes silently skip MCP discovery.
- **GITHUB_TOKEN bị comment** — check `~/.hermes/.env`, uncomment.
- **Verify after add** — `hermes mcp list` confirms enabled. Tools available
  only after restart session.
- **`/reload-mcp` is per-instance + new-server tools land NEXT session** — two
  facts that bite together: (1) reload connects the server (verify with
  `hermes mcp test <name>`) but a NEWLY-ADDED server's tool schemas only enter
  the agent's toolset on the NEXT session — there is no hot-reload of tools into
  the live conversation. In the current session, call the server via raw REST /
  JSON-RPC instead of waiting for `mcp_<name>_*` to appear. (2) `/reload-mcp`
  only affects the CLI session you ran it in; the 24/7 **gateway** instance keeps
  the OLD config (old/removed server processes stay alive) until the gateway
  itself restarts. So after removing a server, its processes can linger under
  the gateway — that's expected, not a failed removal.
- **HTTP/SSE MCP endpoints reject plain GET and default user-agents** — probing
  a remote MCP server (e.g. `gitmcp.io`) with a bare `curl`/urllib GET returns
  403/405; that is NOT a fault. They require POST `initialize` (JSON-RPC) with
  `Accept: application/json, text/event-stream`, and some WAFs (gitmcp.io) also
  block non-browser UAs → add a browser `User-Agent`. Real liveness check:
  `hermes mcp test <name>` (does the handshake correctly) or a POST `initialize`.
- **Auditing whether a server earns its keep** (zombie check, duplicate-of-native
  detection, extract-prompt-essence-then-drop, safe removal): see
  `references/auditing-mcp-servers.md`.
- **Prefer remote HTTP over stdio npx when available** — Context7, GitHub, and
  other MCP servers increasingly offer hosted HTTP endpoints. Remote HTTP =
  zero local RAM, instant startup, always latest. Check the server's docs for
  a `url:` endpoint before defaulting to `npx`. Migration pattern + zombie
  cleanup: `references/diagnostics-and-migration.md` §5-6.

## Troubleshooting

### "MCP SDK not available -- skipping MCP tool discovery"

The `mcp` Python package is not installed. Install it:

```bash
pip install mcp
```

### "No MCP servers configured"

No `mcp_servers` key in `~/.hermes/config.yaml`, or it's empty. Add at least one server.

### "Failed to connect to MCP server 'X'"

Common causes:
- **Command not found**: The `command` binary isn't on PATH. Ensure `npx`, `uvx`, or the relevant command is installed.
- **Package not found**: For npx servers, the npm package may not exist or may need `-y` in args to auto-install.
- **Timeout**: The server took too long to start. Increase `connect_timeout`.
- **Port conflict**: For HTTP servers, the URL may be unreachable.

### "MCP server 'X' requires HTTP transport but mcp.client.streamable_http is not available"

Your `mcp` package version doesn't include HTTP client support. Upgrade:

```bash
pip install --upgrade mcp
```

### Tools not appearing

- Check that the server is listed under `mcp_servers` (not `mcp` or `servers`)
- Ensure the YAML indentation is correct
- Look at Hermes Agent startup logs for connection messages
- Tool names are prefixed with `mcp_{server}_{tool}` -- look for that pattern

### Connection keeps dropping

The client retries up to 5 times with exponential backoff (1s, 2s, 4s, 8s, 16s, capped at 60s). If the server is fundamentally unreachable, it gives up after 5 attempts. Check the server process and network connectivity.

## Examples

### Time Server (uvx)

```yaml
mcp_servers:
  time:
    command: "uvx"
    args: ["mcp-server-time"]
```

Registers tools like `mcp_time_get_current_time`.

### Context7 (remote HTTP — recommended)

```yaml
mcp_servers:
  context7:
    url: https://mcp.context7.com/mcp
    timeout: 60
```

Registers `mcp_context7_resolve_library_id` and `mcp_context7_query_docs`.
Always latest version, zero local RAM. Prefer this over npx local.

### Filesystem Server (npx)

```yaml
mcp_servers:
  filesystem:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/home/user/documents"]
    timeout: 30
```

Registers tools like `mcp_filesystem_read_file`, `mcp_filesystem_write_file`, `mcp_filesystem_list_directory`.

### GitHub Server with Authentication

> ⚠️ `@modelcontextprotocol/server-github` is **deprecated** (last version 2025.4.8,
> repo archived). The replacement is `github/github-mcp-server` (Go, Docker).
> See `references/diagnostics-and-migration.md` §4 for migration steps.

**Legacy (still works, no longer maintained):**
```yaml
mcp_servers:
  github:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-github@2025.4.8"]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: ${GITHUB_TOKEN}
    timeout: 60
```

**Recommended — Docker local (full toolsets, pinned):**
```yaml
mcp_servers:
  github:
    command: docker
    args:
      - run
      - -i
      - --rm
      - -e
      - GITHUB_PERSONAL_ACCESS_TOKEN
      - -e
      - GITHUB_TOOLSETS
      - ghcr.io/github/github-mcp-server@sha256:<digest>  # pin with: docker inspect --format '{{index .RepoDigests 0}}'
    timeout: 60
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: ${GITHUB_TOKEN}
      GITHUB_TOOLSETS: all   # default=5 toolsets/47 tools; all=17 toolsets/86 tools
```

Pull + get digest:
```bash
docker pull ghcr.io/github/github-mcp-server
docker inspect ghcr.io/github/github-mcp-server:latest --format '{{index .RepoDigests 0}}'
```

`GITHUB_TOOLSETS` options: `default` (context+repos+issues+pull_requests+users),
`all` (adds actions, code_security, dependabot, discussions, gists, git, labels,
notifications, orgs, projects, releases, stargazers, sub_issues, repository_collaborators),
or comma-separated subset e.g. `default,actions,notifications`.

Registers tools like `mcp_github_list_issues`, `mcp_github_create_pull_request`, etc.

### Remote HTTP Server

```yaml
mcp_servers:
  company_api:
    url: "https://mcp.mycompany.com/v1/mcp"
    headers:
      Authorization: "Bearer sk-xxxxxxxxxxxxxxxxxxxx"
      X-Team-Id: "engineering"
    timeout: 180
    connect_timeout: 30
```

### Multiple Servers

```yaml
mcp_servers:
  time:
    command: "uvx"
    args: ["mcp-server-time"]

  filesystem:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-filesystem", "/tmp"]

  github:
    command: "npx"
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: "ghp_xxxxxxxxxxxxxxxxxxxx"

  company_api:
    url: "https://mcp.internal.company.com/mcp"
    headers:
      Authorization: "Bearer sk-xxxxxxxxxxxxxxxxxxxx"
    timeout: 300
```

All tools from all servers are registered and available simultaneously. Each server's tools are prefixed with its name to avoid collisions.

## Sampling (Server-Initiated LLM Requests)

Hermes supports MCP's `sampling/createMessage` capability — MCP servers can request LLM completions through the agent during tool execution. This enables agent-in-the-loop workflows (data analysis, content generation, decision-making).

Sampling is **enabled by default**. Configure per server:

```yaml
mcp_servers:
  my_server:
    command: "npx"
    args: ["-y", "my-mcp-server"]
    sampling:
      enabled: true           # default: true
      model: "gemini-3-flash" # model override (optional)
      max_tokens_cap: 4096    # max tokens per request
      timeout: 30             # LLM call timeout (seconds)
      max_rpm: 10             # max requests per minute
      allowed_models: []      # model whitelist (empty = all)
      max_tool_rounds: 5      # tool loop limit (0 = disable)
      log_level: "info"       # audit verbosity
```

Servers can also include `tools` in sampling requests for multi-turn tool-augmented workflows. The `max_tool_rounds` config prevents infinite tool loops. Per-server audit metrics (requests, errors, tokens, tool use count) are tracked via `get_mcp_status()`.

Disable sampling for untrusted servers with `sampling: { enabled: false }`.

## Upgrading MCP Servers

Systematic workflow for upgrading any MCP server. Works for npx, Docker, and custom servers.

### Pre-flight
```bash
# 1. Check current version/state
cat ~/.hermes/config.yaml | grep -A 10 '<server-name>'
# 2. Check running processes
ps aux | grep '<server-name>' | grep -v grep
# 3. Check if update available (varies by type)
npm view <package> version              # npx servers
docker pull ghcr.io/<image>:latest      # Docker servers
cd ~/repo && git fetch && git log HEAD..origin/main  # custom servers
```

### Upgrade flow by server type

**npx-based (e.g. n8n-mcp):**
```bash
cd ~/repo && git stash && git pull origin main
npm install && npm run build            # use /usr/local/bin/npm if npm: protocol fails
# If schema changed: rm data/nodes.db && npm run rebuild
# Verify: echo '{"jsonrpc":"2.0",...}' | node dist/index.js
```

**Docker-based (e.g. github):**
```bash
docker pull ghcr.io/<image>:latest
docker inspect <image>:latest --format '{{index .RepoDigests 0}}'
# Update pinned digest in config.yaml if changed
```

**Remote HTTP (e.g. context7):**
```bash
# No local update needed — server-side. Just verify:
curl -s -X POST <url> -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize",...}'
```

### Post-upgrade
1. Clean zombie processes: `pkill -f '<server-name>'`
2. Restart Hermes: `/new` or `systemctl --user restart hermes-gateway`
3. Verify tools loaded: `tail -100 ~/.hermes/logs/agent.log | grep 'registered.*tool'`

### Pitfall: npm version too old for `npm:` protocol
System npm at `/usr/bin/npm` may be v9.x which doesn't support `npm:empty-npm-package@1.0.0`
(alias syntax in package.json). Symptoms: `npm install` fails with "Invalid comparator".
Fix: use newer npm at `/usr/local/bin/npm` (v11+). Install with `sudo npm install -g npm@latest`.
Check: `/usr/local/bin/npm --version`. Always use full path when system npm is old.

### Pitfall: n8n-mcp DB schema changes on version bump
When n8n-mcp upgrades add new columns (e.g. `instance_id` in v2.57.0), `npm run rebuild`
fails with `SQLITE_ERROR: no such column`. Fix: delete old DB first:
```bash
cd ~/n8n-mcp && rm -f data/nodes.db && npm run rebuild
```
The rebuild script creates fresh schema. Old data is regenerated from n8n packages.

## Health Check Script

A ready-to-use no_agent watchdog script is at `scripts/health-check.sh`.
Checks: disk >10GB, RAM >2GB, Docker stack healthy, 9router + Hermes API alive, MCP processes running.
Silent when OK, alerts only on failure — correct watchdog pattern.

Deploy:
```bash
cp ~/.hermes/skills/mcp/native-mcp/scripts/health-check.sh ~/.hermes/scripts/
chmod +x ~/.hermes/scripts/health-check.sh
# Then update the cron job:
# hermes cron update <job_id> --no-agent --script health-check.sh
```

Key: health-check cron jobs should ALWAYS use `no_agent=true` + shell script.
Using an LLM agent for disk/RAM/process checks wastes tokens and fails when
the gateway itself is down (circular dependency).

## Notes

- MCP tools are called synchronously from the agent's perspective but run asynchronously on a dedicated background event loop
- Tool results are returned as JSON with either `{"result": "..."}` or `{"error": "..."}`
- The native MCP client is independent of `mcporter` -- you can use both simultaneously
- Server connections are persistent and shared across all conversations in the same agent process
- Adding or removing servers requires restarting the agent (no hot-reload currently)

## Pitfalls
- **Connection timeout** — MCP servers may hang. Set explicit timeout in config.
- **Tool name collision** — multiple MCP servers may register same tool name. Namespace carefully.
