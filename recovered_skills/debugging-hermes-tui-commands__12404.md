---
name: debugging-hermes-tui-commands
description: >
  Debug Hermes TUI slash commands — Python debugging for gateway, Ink UI components, and terminal rendering issues. Use when Hermes TUI commands are broken, slash commands don't work, or terminal rendering has issues. Triggers on 'TUI debug', 'slash command broken', 'hermes UI issue', 'terminal rendering'.
version: 1.0.1
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [debugging, hermes-agent, tui, slash-commands, typescript, python]
    related_skills: [python-debugpy, node-inspect-debugger, systematic-debugging]
lifecycle: active
tier: 3
priority: 50
pinned: false---

# Debugging Hermes TUI Slash Commands

## Overview

Hermes slash commands span three layers — Python command registry, tui_gateway JSON-RPC bridge, and the Ink/TypeScript frontend. When a command misbehaves (missing from autocomplete, works in CLI but not TUI, config persists but UI doesn't update), the bug is almost always one layer being out of sync with another.

Use this skill when you encounter issues with slash commands in the Hermes TUI, particularly when commands aren't showing in autocomplete, aren't working properly in the TUI, or need to be added/updated.

## When to Use

- A slash command exists in one part of the codebase but doesn't work fully
- A command needs to be added to both backend and frontend
- Command autocomplete isn't working for specific commands
- Command behavior is inconsistent between CLI and TUI
- A command persists config but doesn't apply live in the TUI

## Architecture Overview

```
Python backend (hermes_cli/commands.py)     <- canonical COMMAND_REGISTRY
       │
       ▼
TUI gateway (tui_gateway/server.py)         <- slash.exec / command.dispatch
       │
       ▼
TUI frontend (ui-tui/src/app/slash/)        <- local handlers + fallthrough
```

Command definitions must be registered consistently across Python and TypeScript to work properly. The Python `COMMAND_REGISTRY` is the source of truth for: CLI dispatch, gateway help, Telegram BotCommand menu, Slack subcommand map, and autocomplete data shipped to Ink.

## Investigation Steps

1. **Check if the command exists in the TUI frontend:**
   ```bash
   search_files --pattern "/commandname" --file_glob "*.ts" --path ui-tui/
   search_files --pattern "/commandname" --file_glob "*.tsx" --path ui-tui/
   ```

2. **Examine the TUI command definition:**
   ```bash
   read_file ui-tui/src/app/slash/commands/core.ts
   # If not there:
   search_files --pattern "commandname" --path ui-tui/src/app/slash/commands --target files
   ```

3. **Check if the command exists in the Python backend:**
   ```bash
   search_files --pattern "CommandDef" --file_glob "*.py" --path hermes_cli/
   search_files --pattern "commandname" --path hermes_cli/commands.py --context 3
   ```

4. **Examine the gateway implementation:**
   ```bash
   search_files --pattern "complete.slash|slash.exec" --path tui_gateway/
   ```

## Fix: Missing Command Autocomplete

If a command exists in the TUI but doesn't show in autocomplete:

1. Add a `CommandDef` entry to `COMMAND_REGISTRY` in `hermes_cli/commands.py`:
   ```python
   CommandDef("commandname", "Description of the command", "Session",
              cli_only=True, aliases=("alias",),
              args_hint="[arg1|arg2|arg3]",
              subcommands=("arg1", "arg2", "arg3")),
   ```

2. Pick `cli_only` vs gateway availability carefully:
   - `cli_only=True` — only in the interactive CLI/TUI
   - `gateway_only=True` — only in messaging platforms
   - neither — available everywhere
   - `gateway_config_gate="display.foo"` — config-gated availability in the gateway

3. Ensure `subcommands` matches the expected tab-completion options shown by the TUI.

4. If the command runs server-side, add a handler in `HermesCLI.process_command()` in `cli.py`:
   ```python
   elif canonical == "commandname":
       self._handle_commandname(cmd_original)
   ```

5. For gateway-available commands, add a handler in `gateway/run.py`:
   ```python
   if canonical == "commandname":
       return await self._handle_commandname(event)
   ```

## Common Issues

1. **Command shows in TUI but not in autocomplete.** The command is defined in the TUI codebase but missing from `COMMAND_REGISTRY` in `hermes_cli/commands.py`. Autocomplete data ships from Python.

2. **Command shows in autocomplete but doesn't work.** Check the command handler in `tui_gateway/server.py` and the frontend handler in `ui-tui/src/app/createSlashHandler.ts`. If the command is local-only in Ink, it must be handled in `app.tsx` built-in branch; otherwise it falls through to `slash.exec` and must have a Python handler.

3. **Command behavior differs between CLI and TUI.** The command might have different implementations. Check both `cli.py::process_command` and the TUI's local handler. Local TUI handlers take precedence over gateway dispatch.

4. **Command persists config but doesn't apply live.** For TUI-local commands, updating `config.set` is not enough. Also patch the relevant nanostore state immediately (usually `patchUiState(...)`) and pass any new state through rendering components. Example: `/details collapsed` must update live detail visibility, not just save `details_mode`; in-session global `/details <mode>` may need a separate command-override flag so live commands can override built-in section defaults while startup/config sync preserves default-expanded thinking/tools behavior.

5. **Gateway dispatch silently ignores the command.** The gateway only dispatches commands it knows about. Check `GATEWAY_KNOWN_COMMANDS` (derived from `COMMAND_REGISTRY` automatically) includes the canonical name. If the command is `cli_only` with a `gateway_config_gate`, verify the gated config value is truthy.

## Debugging Tactics

When surface-level inspection doesn't reveal the bug:

- **Python side hangs or misbehaves:** use the `python-debugpy` skill to break inside `_SlashWorker.exec` or the command handler. `remote-pdb` set at the handler entry is the fastest path.
- **Ink side not reacting:** use the `node-inspect-debugger` skill to break in `app.tsx`'s slash dispatch or the local command branch. `sb('dist/app.js', <line>)` after `npm run build`.
- **Registry mismatch / unclear which side is wrong:** compare the canonical `COMMAND_REGISTRY` entry against the TUI's local command list side-by-side.

## MCP Server Status "failed" in TUI Banner

### Symptom
TUI startup banner shows `context7 [stdio]: failed` (red text) even though the
server is actually running fine. Other MCP servers (github, memory) show tool
counts correctly.

### Root Cause: race condition + 0.75s timeout
```
entry.py main()
  └─ spawn daemon thread: _discover_mcp_background() → discover_mcp_tools()
  └─ emit gateway.ready immediately (no wait)

_make_agent() (called on first prompt)
  └─ wait_for_mcp_discovery(timeout=0.75s)   ← line 195 entry.py
  └─ build AIAgent (snapshots tool list once, never re-reads)
  └─ _session_info(agent) → get_mcp_status() → banner data

get_mcp_status() (mcp_tool.py:3521)
  └─ connected = True  only if  server in _servers AND server.session is not None
  └─ otherwise connected = False  → TUI renders "failed"
```

Context7 is consistently the **slowest** of the three default servers because
`npx` must resolve/download package metadata on first run. If it hasn't
finished connecting within the 0.75s window, `session is None` → `failed`.

### Verification
```bash
# Confirm server actually works fine:
echo '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"t","version":"1"}}}' \
  | timeout 10 npx -y @upstash/context7-mcp@2.1.4 --transport stdio 2>&1 | head -5

# Measure cold-start time:
time (echo '...' | npx -y @upstash/context7-mcp@2.1.4 --transport stdio >/dev/null 2>&1)
# Expected: ~1.4s on warm cache, up to 5s on cold npm cache
```

### Fixes (in order of preference)

**Option 1 — Pre-warm npx cache (no code change, recommended):**
```bash
npx -y @upstash/context7-mcp@2.1.4 --help >/dev/null 2>&1
```
Run once; subsequent starts use local cache → cold start <500ms → fits 0.75s window.

**Option 2 — Increase wait timeout in `tui_gateway/entry.py:195`:**
```python
def wait_for_mcp_discovery(timeout: float = 2.5) -> None:
```
Trade-off: startup feels 1.75s slower when a server is dead/unreachable.

**Option 3 — Auto re-emit `session.info` after MCP connects:**
After `discover_mcp_tools()` completes, push a `session.info` event so the
banner refreshes without user action. Requires changes in entry.py +
server.py + branding.tsx. Correct long-term fix but invasive.

**Workaround (immediate, no restart):**
Type `/reload-mcp` in the TUI — backend re-snapshots MCP state and emits
a fresh `session.info`, banner updates to show correct tool counts.

### Key files
| File | Role |
|------|------|
| `tui_gateway/entry.py:195` | `wait_for_mcp_discovery(timeout=0.75)` |
| `tui_gateway/entry.py:245` | background thread spawn |
| `tools/mcp_tool.py:3521` | `get_mcp_status()` — builds connected/failed list |
| `tui_gateway/server.py:1475` | calls `get_mcp_status()` into `session.info` |
| `ui-tui/src/components/branding.tsx:258` | renders `failed` when `s.connected === false` |

See also: `references/mcp-banner-race-condition.md`

## Pitfalls

- Don't forget to set the appropriate category for the command in `CommandDef` (e.g., "Session", "Configuration", "Tools & Skills", "Info", "Exit")
- Make sure any aliases are properly registered in the `aliases` tuple — no other file changes are needed, everything downstream (Telegram menu, Slack mapping, autocomplete, help) derives from it
- For commands with subcommands, ensure the `subcommands` tuple in `CommandDef` matches what's in the TUI code
- `cli_only=True` commands won't work in gateway/messaging platforms — unless you add a `gateway_config_gate` and the gate is truthy
- After adding live UI state, search every consumer of the old prop/helper and thread the new state through all render paths, not just the active streaming path. TUI detail rendering has at least two important paths: live `StreamingAssistant`/`ToolTrail` and transcript/pending `MessageLine` rows. A `/clean` pass should explicitly check both.
- Rebuild the TUI (`npm --prefix ui-tui run build`) before testing — tsx watch mode may lag on first launch
- **Multi-install trap**: patching `~/.hermes/hermes-agent/tui_gateway/entry.py` has NO effect on Hermes Desktop (Electron). Desktop bundles Python in `resources/app.asar` — a ~200MB blob. Confirm which codebase is live with `ps -ef | grep hermes` before patching. See `references/mcp-banner-race-condition.md` for the full multi-install map.
- A source patch only takes effect from the next restart of the process that reads that source. For a running session, `/reload-mcp` is the only live remedy regardless of which codebase is running.

## Verification

After fixing:

1. Rebuild the TUI:
   ```bash
   cd /home/bb/hermes-agent && npm --prefix ui-tui run build
   ```

2. Run the TUI and test the command:
   ```bash
   hermes --tui
   ```

3. Type `/` and verify the command appears in autocomplete suggestions with the expected description and args hint.

4. Execute the command and confirm:
   - Expected behavior fires
   - Any persisted config updates correctly (`read_file ~/.hermes/config.yaml`)
   - Live UI state reflects the change immediately (not just after restart)

5. If the command is also gateway-available, test it from at least one messaging platform (or run the gateway tests: `scripts/run_tests.sh tests/gateway/`).




## Examples

```bash
# Trigger: skill_view(name='debugging-hermes-tui-commands')
# Category: software-development
# Follow numbered steps, verify after each major step
```


## Industry Standards (2026)

- TUI debugging: follow latest best practices from official docs
- Community patterns: check GitHub trending for new approaches
- Quality gate: test before deploy, verify after change
- Luna integration: load this skill when task matches domain

## Cross-References

- systematic-debugging
- orchestration
- agent-harness-construction

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

