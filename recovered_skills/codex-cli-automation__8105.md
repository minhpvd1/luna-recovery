---
description: Configure, automate, and control OpenAI Codex CLI. Use when setting up
  Codex config.toml, AGENTS.md, hooks, rules, skills, MCP servers, profiles, plugins,
  memories, or when running Codex non-interactively via codex exec. Triggers on codex,
  codex config, codex exec, codex setup, AGENTS.md, codex hooks, codex MCP, codex
  skills, codex plugins, codex memories, codex profiles, codex rules, codex automation.
name: codex-cli-automation
priority: 50
tier: 3
version: 1.1.0
---



# Codex CLI Automation

## Config Hierarchy (precedence high→low)

1. CLI flags (`-c key=value`)
2. Project config (`.codex/config.toml`, closest to CWD wins)
3. Profile (`~/.codex/profile-name.config.toml`)
4. User config (`~/.codex/config.toml`)
5. System config (`/etc/codex/config.toml`)
6. Built-in defaults

## Key Config Files

| File | Purpose | Format |
|------|---------|--------|
| `~/.codex/config.toml` | Main config (model, MCP, features, profiles) | TOML |
| `~/.codex/AGENTS.md` | Global instructions (injected every session) | Markdown |
| `~/.codex/hooks.json` | Lifecycle hooks (PreToolUse, PostToolUse, etc.) | JSON |
| `~/.codex/rules/default.rules` | Safety rules (forbidden/prompt/allow) | Starlark |
| `~/.codex/prompts/*.md` | Slash commands (`/review`, `/debug`, etc.) | Markdown |
| `~/.agents/skills/*/SKILL.md` | Skills (loaded on match) | Markdown+YAML |
| `~/.codex/plugins/` | Plugins (bundled skills+MCP+hooks) | JSON manifest |
| `~/.codex/memories/` | Auto-generated memories (DON'T edit) | Markdown |

## AGENTS.md Hierarchy

```
~/.codex/AGENTS.md                    → Global (personal)
repo-root/AGENTS.md                   → Project (shared)
repo-root/src/AGENTS.md               → Directory (scoped)
```


## Codex V2.0.0 Status (2026-06-19)

## Pitfalls

1. **TOML Vietnamese diacritics** — NEVER use Vietnamese characters (ă, â, ê, ô, ơ, ư, dấu thanh) in config.toml string values. They cause `invalid type: string, expected a boolean` parse errors. Use ASCII only for `developer_instructions`, profile descriptions, etc. AGENTS.md (Markdown) is fine with Vietnamese.

2. **hooks.json trust hashes** — When you modify hooks.json, the trust hashes in config.toml (`[hooks.state."path:event:index:index"]`) become stale. Codex will prompt to re-trust on next launch. This is expected behavior.

3. **Empty [hooks] section** — Don't add an empty `[hooks]` table in config.toml. Put `[hooks.state]` directly. An empty `[hooks]` before MCP server blocks causes TOML structure issues.

4. **AGENTS.md size** — Combined content capped at `project_doc_max_bytes`. If truncated, raise limit or split into nested files.

5. **Skill progressive disclosure** — Skills load metadata (name+description) first (~2% context). Full SKILL.md only loaded when task matches. Keep description as trigger condition, not marketing copy.

6. **Config line numbers** — Don't embed line numbers in config files. Use plain TOML without numbered prefixes.

## codex exec (Non-Interactive Automation)

The primary way to control Codex from scripts/terminal:

```bash
# Basic task
codex exec "review this code"

# Full auto (edit files without asking)
codex exec --sandbox workspace-write "fix failing tests"

# Structured output
codex exec --json "analyze code quality" > results.jsonl

# Schema-validated output
codex exec --output-schema schema.json "generate report"

# Resume previous session
codex exec resume --last "continue fixing"

# Pipe input
cat error.log | codex exec - "analyze these errors"

# Skip git requirement
codex exec --skip-git-repo-check "task in non-git dir"
```

### Key flags

| Flag | Purpose |
|------|---------|
| `--sandbox workspace-write` | Allow file edits in workspace |
| `--sandbox danger-full-access` | Full access (isolated env only) |
| `--json` | JSONL event stream output |
| `--output-schema FILE` | Validate output against JSON Schema |
| `-o FILE` | Write final message to file |
| `--ephemeral` | Don't persist session to disk |
| `--profile NAME` | Load named profile |
| `--skip-git-repo-check` | Allow non-git directories |
| `--model MODEL` | Override model |
| `--cd DIR` | Set working directory |

### Exit codes


## MCP Server Configuration

```toml
[mcp_servers.server-name]
command = "npx"
args = ["-y", "@package/name"]
enabled = true
startup_timeout_sec = 30
tool_timeout_sec = 60

# Environment variables
[mcp_servers.server-name.env]
API_KEY = "${ENV_VAR}"

# HTTP server
[mcp_servers.remote-server]
url = "https://mcp.example.com/mcp"
bearer_token_env_var = "MCP_TOKEN"
```

### Key MCP servers

| Server | Package | Purpose |
|--------|---------|---------|
| context7 | `@upstash/context7-mcp` | Library docs (exact version) |
| github | `@modelcontextprotocol/server-github` | PR, issues, code search |
| filesystem | `@modelcontextprotocol/server-filesystem` | File access |
| playwright | `@anthropic/mcp-playwright` | Browser automation |
| computer-use | `@agent-sh/computer-use-linux` | Linux desktop control |
| fetch | `@anthropic/mcp-fetch` | URL fetching |

## Rules (Starlark)

```starlark
# Forbid dangerous commands
prefix_rule(pattern=["rm", ["-rf"]], decision="forbidden", justification="reason")

# Prompt for confirmation
prefix_rule(pattern=["sudo"], decision="prompt", justification="reason")

# Allow safe operations
prefix_rule(pattern=["git", "status"], decision="allow", justification="reason")
```

Decision precedence: `forbidden` > `prompt` > `allow`

## Profiles

```toml
[profiles.review]
model = "minimax"
model_reasoning_effort = "xhigh"
approval_policy = "on-request"
sandbox_mode = "read-only"
developer_instructions = "Focus on security and code quality."
```

Usage: `codex --profile review` or `codex -p review`

## Skills Format

```markdown
name: skill-name
description: When to trigger this skill (critical for auto-matching)
---

# Skill Title

Instructions here...
```

- Location: `~/.agents/skills/<name>/SKILL.md`
- Invoke: `$skill-name` in prompt, or auto-matched by description
- Progressive disclosure: metadata first, full content on match

## Plugin Structure

```
my-plugin/
├── .codex-plugin/
│   └── plugin.json      # Manifest (name, version, skills, description)
├── skills/
│   └── my-skill/
│       └── SKILL.md
├── hooks/               # Optional lifecycle hooks
├── .mcp.json            # Optional MCP config
└── .app.json            # Optional app integration
```

## Memories

- Auto-generated from sessions (Phase 1: extract, Phase 2: consolidate)
- Storage: `~/.codex/memories/` (markdown files)
- Injection: `memory_summary.md` → 5K token cap into system prompt
- Key settings: `generate_memories`, `use_memories`, `disable_on_external_context`
- DON'T edit memory files — Codex manages them

## Hooks Events

| Event | When |
|-------|------|
| SessionStart | Session begins |
| PreToolUse | Before tool execution |
| PostToolUse | After tool succeeds |
| PostToolUseFailure | After tool fails |
| PermissionRequest | When approval needed |
| PreCompact | Before context compaction |
| UserPromptSubmit | User sends prompt |
| Stop | Session ends |

## When to Use

- Automating Codex CLI workflows (exec, batch, pipelines)
- Non-interactive Codex execution (codex exec)
- Integrating Codex into CI/CD or cron jobs
- Scripting Codex for repeated tasks

## When NOT to Use

- Interactive coding → use Codex directly
- Hermes automation → use hermes-agent
- Simple scripts → use terminal/execute_code


## Examples

```bash
# Trigger: skill_view(name='codex-cli-automation')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Verification

- codex exec works? (test non-interactive)
- Auth valid? (codex --version)
- Profile correct? (check active profile)
- Output captured? (verify stdout)

## Integration

- codex-cli-automation → codex-config (config)
- codex-cli-automation → codex-config-mastery (advanced)
- codex-cli-automation → agent-orchestration (multi-agent)
- codex-cli-automation → cronjob (scheduled runs)

