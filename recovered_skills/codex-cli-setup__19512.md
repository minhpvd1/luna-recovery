---
name: codex-cli-setup
description: Configure, optimize, and extend OpenAI Codex CLI — AGENTS.md instructions, config.toml settings, lifecycle hooks (Starlark), MCP servers, skills (SKILL.md format), profiles, memories, rules, and slash commands. Use when the user asks to set up Codex, configure Codex, write AGENTS.md for Codex, add MCP servers to Codex, create Codex skills, optimize Codex config, or troubleshoot Codex CLI. Covers the full 6-surface instruction stack and all configuration layers. Triggers on codex, codex CLI, AGENTS.md, codex config, codex skills, codex hooks, codex MCP, codex setup, codex optimize.
version: 1.0.0
tier: 3
priority: 50
pinned: false---

# Codex CLI Setup & Configuration

Complete guide to configuring OpenAI Codex CLI for maximum effectiveness.
Covers all 6 configuration surfaces identified by research (June 2026).

## Quick Reference

| Surface | File | Purpose |
|---------|------|---------|
| 1. requirements.toml | /etc/codex/requirements.toml | Admin override (highest precedence) |
| 2. AGENTS.md chain | ~/.codex/AGENTS.md + project files | Project knowledge |
| 3. Rules files | ~/.codex/rules/*.rules | Command execution policy (Starlark) |
| 4. developer_instructions | config.toml [developer_instructions] | Config-level injection |
| 5. Skills | ~/.agents/skills/*/SKILL.md | On-demand instruction packages |
| 6. Hooks | hooks.json or config.toml [hooks] | Runtime injection |

## Prerequisites

- Codex CLI installed: `npm install -g @openai/codex@latest` (use nvm npm, not system npm)
- Check version: `codex --version`
- Config location: `~/.codex/config.toml`
- Verify: `codex doctor`

## Core Workflow

### Step 1: AGENTS.md (Most Important)

AGENTS.md is the primary instruction surface. Codex reads it every session.

**Discovery order** (highest precedence last — closest to CWD wins):
1. `~/.codex/AGENTS.override.md` (if exists, replaces global AGENTS.md)
2. `~/.codex/AGENTS.md` (global personal preferences)
3. Git root → CWD: each directory checks `AGENTS.override.md` → `AGENTS.md` → fallback filenames

**Size limit**: Combined content capped at `project_doc_max_bytes` (default 32 KiB).
Raise to 65536 in config.toml for larger instruction sets.

**Best practices** (from Princeton 2026 research):
- Well-written AGENTS.md reduces median runtime by 28.64% and token consumption by 16.58%
- Auto-generated /init scaffold can INCREASE costs by 23% if left bloated
- Keep global AGENTS.md under 50 lines (personal preferences only)
- Keep repo AGENTS.md under 50 lines (project conventions)
- Use nested AGENTS.md for monorepo subdirectories
- 6 core sections: build commands, code style, hooks policy, MCP context, skills routing, security zones
- Prefer commands over descriptions: `pnpm test --filter api` not "run the tests"
- Encode repeated mistakes as rules — don't wait for the third time
- `AGENTS.override.md` REPLACES (not extends) AGENTS.md at same directory level

**File format**: Standard Markdown. Codex treats all content as guidance.

**Verification**: `codex --print-instructions` (dumps merged AGENTS.md content loaded for session)

### Step 2: config.toml

Precedence (highest first):
1. CLI flags (`-c key=value`)
2. Project config (`.codex/config.toml`, closest wins, trusted projects only)
3. Profile files (`~/.codex/profile-name.config.toml`)
4. User config (`~/.codex/config.toml`)
5. System config (`/etc/codex/config.toml`)
6. Built-in defaults

**Essential settings**:

```toml
# Model
model = "model-name"
model_provider = "provider-name"
model_reasoning_effort = "high"  # low/medium/high/xhigh

# Approval & Sandbox
approval_policy = "never"  # untrusted/on-request/never/reject
sandbox_mode = "danger-full-access"  # read-only/workspace-write/danger-full-access

# Personality
personality = "pragmatic"  # friendly/pragmatic/none

# Web Search
web_search = "cached"  # disabled/cached/live

# AGENTS.md Discovery
project_doc_max_bytes = 65536  # 64 KiB (default 32 KiB)
project_doc_fallback_filenames = ["CLAUDE.md", "CODEX.md", ".agents.md", "TEAM_GUIDE.md"]
project_root_markers = [".git", ".hg"]
```

**Custom model provider**:

```toml
[model_providers.my-provider]
name = "Provider Name"
base_url = "https://api.example.com/v1"
experimental_bearer_token = "sk-..."
wire_api = "responses"  # REQUIRED since Feb 2026 (chat deprecated)
```

**PITFALL**: `model_provider` and `model_providers` MUST be in user-level `~/.codex/config.toml`.
Codex ignores them in project-local `.codex/config.toml`.

### Step 3: Features

```toml
[features]
memories = true       # Auto-extract insights from sessions
hooks = true          # Lifecycle hooks (PreToolUse, PostToolUse)
multi_agent = true    # Subagent collaboration
undo = true           # Git ghost snapshots
unified_exec = true   # PTY-backed exec
fast_mode = true      # Fast mode selection
shell_snapshot = true # Faster commands
personality = true    # Personality selection
```

### Step 4: Memories (Experimental)

Two-phase pipeline: Phase 1 (extract per-session) → Phase 2 (consolidate global).
Storage: `~/.codex/memories/` (markdown files, NOT vector DB).
Injection: `memory_summary.md` → 5,000 token cap into system prompt.
Pruning: Unused memories auto-deleted after 30 days.

```toml
[features]
memories = true

[memories]
generate_memories = true              # Auto-create from sessions
use_memories = true                   # Inject into future sessions
disable_on_external_context = true    # SKIP MCP/web-search threads (avoid pollution)
min_rate_limit_remaining_percent = 20 # Don't create when quota < 20%
```

**PITFALL**: `disable_on_external_context = true` is CRITICAL.
Without it, MCP tool output and web search results pollute the memory corpus.
This was the #1 recommendation from research community.

**PITFALL**: Memories don't update immediately. Session must idle 6+ hours before eligible.
Don't panic when `~/.codex/memories/` doesn't update right away.

**Per-thread control**: Use `/memories` in TUI to toggle for current thread.

### Step 5: MCP Servers

Configure in `config.toml` under `[mcp_servers.<name>]`.

**STDIO transport** (local process):

```toml
[mcp_servers.context7]
command = "npx"
args = ["-y", "@upstash/context7-mcp"]
enabled = true
startup_timeout_sec = 30
tool_timeout_sec = 60

[mcp_servers.github]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-github"]
enabled = true

[mcp_servers.github.env]
GITHUB_PERSONAL_ACCESS_TOKEN = "${GITHUB_TOKEN}"

[mcp_servers.filesystem]
command = "npx"
args = ["-y", "@modelcontextprotocol/server-filesystem", "/home/user"]
enabled = true
tool_timeout_sec = 120
```

**HTTP transport** (remote):

```toml
[mcp_servers.github-remote]
url = "https://api.githubcopilot.com/mcp/"
bearer_token_env_var = "GITHUB_PAT"
```

**Tool filtering** (reduce context overhead):

```toml
[mcp_servers.github]
enabled_tools = ["create_issue", "list_issues", "get_file_contents"]
disabled_tools = ["delete_issue"]
```

**CLI management**:
- `codex mcp add <name> -- npx -y @package`
- `codex mcp list`
- `codex mcp get <name>`
- `/mcp` in TUI to verify connection

**PITFALL**: Project-scoped MCP config only loads from trusted projects.
First time Codex sees `.codex/config.toml` in untrusted dir → prompts for trust.

### Step 6: Hooks (Lifecycle Governance)

10 lifecycle events: SessionStart, SubagentStart, PreToolUse, PermissionRequest,
PostToolUse, PreCompact, PostCompact, UserPromptSubmit, SubagentStop, Stop.

**hooks.json format**:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "^Bash$",
        "hooks": [
          {
            "type": "command",
            "command": "python3 .codex/hooks/scan-bash.py",
            "statusMessage": "Scanning command...",
            "timeout": 30
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "^Bash$",
        "hooks": [
          {
            "type": "command",
            "command": "python3 .codex/hooks/audit-output.py",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

**Hook outcomes**: proceed (default), block (with message), modify (substitute input).

**PITFALL**: `apply_patch` file edits now fire PreToolUse/PostToolUse (fixed in v0.123.0).
Earlier versions only fired hooks for Bash commands.

**PITFALL**: PostToolUse CANNOT undo side effects. It can only replace the tool result
with feedback, forcing the agent to reconsider.

**PITFALL**: `PreToolUse.additionalContext` is NOT yet supported (parsed but ignored).
Use `SessionStart` or `UserPromptSubmit` for context injection instead.

### Step 7: Rules (Starlark)

Command execution policy. Written in Starlark (Python-like DSL).

`~/.codex/rules/default.rules`:

```starlark
prefix_rule(
    pattern = ["rm", ["-rf", "-r", "--recursive"]],
    decision = "forbidden",
    justification = "Recursive deletion — too dangerous"
)

prefix_rule(
    pattern = ["git", "push", "--force"],
    decision = "forbidden",
    justification = "Force push loses code. Use --force-with-lease"
)

prefix_rule(
    pattern = ["docker", "compose", "down"],
    decision = "prompt",
    justification = "Container lifecycle changes need review"
)

prefix_rule(
    pattern = ["pytest"],
    decision = "allow",
    justification = "Test runners always allowed"
)
```

**Decision precedence**: `forbidden` > `prompt` > `allow` (most restrictive wins).

**Validate**: `codex execpolicy check --rules`

### Step 8: Skills (SKILL.md Format)

Skills are on-demand instruction packages. Progressive disclosure:
- Metadata phase: reads name, description, path (~2% context)
- Full load phase: loads complete SKILL.md only when triggered

**Locations** (in order):
1. Repository: `.agents/skills/`
2. User: `~/.agents/skills/`
3. Admin: `/etc/codex/skills`
4. System: bundled

**SKILL.md format**:

```markdown
---
name: my-skill
description: Exactly when this skill should trigger. Include specific keywords.
version: 1.0.0
---

# Skill Title

Instructions for Codex to follow.
```

**Critical**: `description` is the trigger surface. Codex matches tasks against it.
Write it as "when should this fire?" not marketing copy.

**Invocation**:
- Explicit: type `$skill-name` in prompt, or `/skills` in TUI
- Implicit: Codex auto-selects when task matches description

**Best practices**:
- Keep SKILL.md under 500 lines
- Use `references/` for detailed docs (progressive disclosure)
- Use `scripts/` for deterministic helpers
- Use `templates/` for starter files
- One skill = one job
- `allow_implicit_invocation = false` to disable auto-trigger

### Step 9: Profiles

Named configuration presets. Switch with `codex --profile <name>`.

```toml
[profiles.review]
model = "minimax"
model_reasoning_effort = "xhigh"
approval_policy = "on-request"
sandbox_mode = "read-only"
personality = "pragmatic"
developer_instructions = "Focus on security, error handling, test coverage."

[profiles.ci]
model = "minimax"
model_reasoning_effort = "medium"
approval_policy = "never"
sandbox_mode = "workspace-write"
personality = "none"
developer_instructions = "Structured JSON output. No clarifying questions."

[profiles.quick]
model = "minimax"
model_reasoning_effort = "low"
approval_policy = "never"
sandbox_mode = "danger-full-access"
personality = "pragmatic"
developer_instructions = "Fast mode. Skip explanations."
```

### Step 10: Slash Commands (Custom Prompts)

Create `.md` files in `~/.codex/prompts/`. Use `$1` through `$9` for positional args.

```
~/.codex/prompts/review.md  → /review <file>
~/.codex/prompts/debug.md   → /debug <error>
```

## Common Pitfalls

1. **AGENTS.md too large**: 300-line file with every rule is worse than 50-line file with rules that matter. Long files approach the 32 KiB cap and bury critical guidance in noise.

2. **Vague instructions**: "Write clean code" wastes context. "Run `pnpm test` after edits" is enforceable.

3. **Conflicting AGENTS.md layers**: Later files in the walk (closer to CWD) override earlier ones. Put authoritative rules at the most specific level.

4. **AGENTS.override.md surprise**: Override replaces (not extends) regular AGENTS.md at same level. If wrong guidance appears, search for overrides higher in the tree.

5. **Truncated instructions**: Raise `project_doc_max_bytes` or split large files across nested directories.

6. **Global file named wrong**: Must be exactly `AGENTS.md` — not `agents.md`, `AGENTS.txt`, or any other variation.

7. **Using `--full-auto` in production**: Use `codex exec --full-auto` for CI (keeps hooks active). NEVER use `--dangerously-bypass-approvals-and-sandbox` (disables hooks).

8. **MCP server not connecting**: Check (1) env var set, (2) executable on PATH, (3) startup_timeout_sec high enough, (4) project trusted.

9. **Memories not appearing**: Session must idle 6+ hours. Check `features.memories = true` AND `memories.generate_memories = true`.

10. **wire_api missing**: Custom providers MUST set `wire_api = "responses"` (chat deprecated Feb 2026).

11. **CRITICAL: Unicode diacritics in config.toml values**: Vietnamese (ă, â, ê, ô, ơ, ư, dấu thanh), Chinese, Japanese, or any non-ASCII characters in TOML string values cause parse errors. The TOML parser reads the string type incorrectly (e.g., "expected boolean, got string"). Fix: ASCII-only in all config.toml values. Use Vietnamese in AGENTS.md (Markdown, not TOML) where it's fine.

12. **Empty [hooks] section causes parse issues**: An empty `[hooks]` table followed by MCP server sections confuses the TOML parser. Fix: remove empty `[hooks]` if not using inline hooks (hooks.json is sufficient).

13. **MCP servers between hook sections**: Placing `[mcp_servers.*]` entries between `[hooks]` and `[hooks.state]` breaks the TOML structure. Fix: group all MCP servers together in one block, then hooks after.

14. **Browser/Computer Use not available on Linux**: As of June 2026, Codex Desktop's Computer Use and Chrome plugin features are macOS/Windows only. Linux users see "Browser plugin not found" — this is a known limitation, not a config error. Use MCP Playwright as alternative for browser automation. For Computer Use on Linux, install `@agent-sh/computer-use-linux` (npm) — it provides AT-SPI + GNOME Shell + ydotool based desktop control via MCP. Requires GNOME Shell extension + ydotool running. See references/platform-limitations.md.

15. **CRITICAL: Codex Desktop GUI REWRITES config.toml**: When the user changes ANY setting in the Codex Desktop GUI (model, approval, sandbox, etc.), the GUI REWRITES the entire config.toml file. This STRIPS manually-added sections: profiles, MCP servers, features, memories, git settings, developer_instructions. The GUI only preserves what it knows about — everything else is deleted. **After any GUI change, verify config.toml is intact**: `python3 -c "import tomllib; tomllib.load(open('/home/hoangminh/.codex/config.toml', 'rb'))"` and check for profiles/MCP/features. If missing, they must be re-added. This is a known Codex Desktop behavior, not a bug — the GUI is the source of truth for GUI-managed settings, and manually-added TOML sections outside the GUI's schema get discarded.

15. **Codex Skills = Hermes Skills (same format!)**: SKILL.md with YAML frontmatter (name, description) + markdown body. Can port directly between systems. references/, scripts/, templates/ support dirs work the same.

## codex exec — Non-Interactive Control (Hermes → Codex)

Hermes can control Codex via terminal using `codex exec`:

```bash
codex exec "task"                              # Basic
codex exec --full-auto "task"                  # Auto-approve
codex exec --sandbox workspace-write "task"    # Allow file edits
codex exec --sandbox danger-full-access "task" # Full access
codex exec --json "task"                       # JSONL output
codex exec --output-schema schema.json "task"  # Schema-validated output
codex exec -o result.md "task"                 # Output to file
codex exec --ephemeral "task"                  # No session persistence
codex exec resume --last "task"                # Continue previous session
codex exec --skip-git-repo-check "task"        # Non-git directory
codex exec --model MODEL "task"                # Override model
codex exec --cd DIR "task"                     # Set working directory
```

**Key pattern for Hermes:** `terminal("codex exec --full-auto 'task'")` is the primary way to delegate coding tasks. Simpler and faster than delegate_task for single tasks.

**Session chaining:** Use `resume --last` to continue context across steps:
```bash
codex exec "review code for issues"
codex exec resume --last "fix the issues found"
codex exec resume --last "run tests to verify"
```

**stdin piping:**
```bash
cat error.log | codex exec - "analyze these errors"
git diff | codex exec - "review this diff"
```

## delegate_task Integration (Hermes → Codex subagent)

Hermes can use delegate_task to spawn Codex subagents in parallel:

```python
delegate_task([
    "codex exec 'implement frontend component'",
    "codex exec 'implement backend API'",
    "codex exec 'write tests'"
])
```

Decision matrix:
- Single task → terminal("codex exec") (90% of cases, direct, fast)
- Parallel tasks → delegate_task (10%, needs isolation/parallelism)
- Multi-step pipeline → sequential codex exec with resume --last

**Config requirements:** delegate_task in platform_toolsets.cli, subagent_auto_approve=true, max_spawn_depth≥2, max_concurrent_children≥5.

## Codex as MCP Server

```bash
codex mcp-server  # Exposes codex() and codex-reply() tools
```

Other agents can call Codex via MCP protocol.


## Examples

```bash
# Trigger: skill_view(name='codex-cli-setup')
# Category: devops
# Use when task matches this skill's domain
# Follow numbered steps, verify after each major step
```

## Verification Commands

```bash
codex --version                    # Check CLI version
codex doctor                       # Full diagnostic
codex --print-instructions         # See merged AGENTS.md content
codex execpolicy check --rules     # Validate Starlark rules
/mcp in TUI                        # Verify MCP connections
/memories in TUI                   # Toggle memory per-thread
codex features list                # Show feature flags
codex mcp list                     # List MCP servers
```

## Support Files

- `references/research-sources-2026-06.md` — Research sources and citations
- `references/platform-limitations.md` — Linux/Windows/macOS limitations and workarounds
- `references/config-validation.md` — Validation scripts and manual checks
- `references/desktop-config-rewrite-pitfall.md` — **CRITICAL**: Codex Desktop GUI rewrites config.toml, stripping manually-added sections. Detection, prevention, and recovery patterns.
- `templates/agents-md-template.md` — Starter AGENTS.md template

## When to Use codex-cli-setup vs codex-cli-automation

- **codex-cli-setup** = CẤU HÌNH Codex (config, AGENTS.md, hooks, skills, MCP, profiles)
- **codex-cli-automation** = CHẠY Codex (codex exec, non-interactive, delegation from Hermes)
- Cần setup/config → load codex-cli-setup
- Cần automate/delegate → load codex-cli-automation
- Cả 2 → load cả 2

## When to Use

- Task matches this skill's domain
- Need specialized approach for: codex cli setup

## When NOT to Use

- Simpler alternatives exist
- Task outside this skill's expertise

## Integration

- Cross-reference with related skills
- Check skill dependencies before use