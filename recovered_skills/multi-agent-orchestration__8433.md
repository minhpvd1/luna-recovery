---
name: multi-agent-orchestration
description: >
version: 1.0.0
  Orchestrate multiple AI agents from Hermes. Use when task benefits from parallel execution,
  different model strengths, or isolated contexts. Triggers on multi-agent, orchestrate, parallel,
  delegate, agent-to-agent, codex exec, claude -p, combine agents. This is the master skill for
  Hermes acting as orchestrator over Codex CLI and Claude Code.
tier: 3
priority: 50
pinned: false
---

# Multi-Agent Orchestration — Hermes as Orchestrator

Hermes controls multiple AI agents via terminal. Each agent has different strengths, costs, and capabilities.

## Available Agents

| Agent | CLI | Models | Cost | Strength |
|-------|-----|--------|------|----------|
| Hermes | (self) | Mimo-v2.5 | Free | Orchestration, research, memory |
| Codex CLI | `codex exec` | Codex_Gpt_Qwen (GPT-5.5 + Qwen-3.7-Max combo) | Free (proxy) | Coding, Computer Use (Linux), terminal automation |
| Claude Code | `claude -p` | qwen via proxy (all slots) | Free (proxy) | Framework, background agents, extended thinking |

## Key Insight: IDE Harness vs Model

Models are interchangeable (swap freely via config). The HARNESS is what matters:
- **Codex harness**: Rules (Starlark), profiles, plugins, Computer Use, browser, undo
- **Claude Code harness**: Background agents, remote control, extended thinking, adaptive thinking
- Each harness has unique capabilities that the other doesn't have

**Simplified routing:** Route by TASK TYPE only. Do NOT specify models in routing — let each CLI use whatever model it's currently configured with. User may change models frequently on the proxy side. Decision = "which agent", not "which model".

## Decision Matrix (Updated)

| Task Type | Agent | Command | Why |
|-----------|-------|---------|-----|
| Simple task | Hermes | terminal() | Direct, fast |
| Code implementation | Codex | `codex exec --full-auto "task"` | Free, good at code |
| Code review | Codex | `codex exec "review src/"` | Free |
| Complex reasoning | Claude | `claude -p --model opus "task"` | Strong reasoning |
| Fast/cheap task | Claude | `claude -p --model haiku --bare "task"` | Fast |
| Background task | Claude | `claude --bg "long task"` | Non-blocking |
| Parallel tasks | delegate_task | Multiple commands simultaneously | Speed |
| Pipeline | Sequential | Step 1 → Step 2 → Step 3 | Context preservation |

## Execution Patterns

### Pattern 1: Direct (default, 90% of tasks)
```python
terminal("codex exec --full-auto 'fix lint errors'")
```

### Pattern 2: Model Selection
```python
# Complex → Claude (if reasoning matters)
terminal("claude -p --model opus 'design architecture'")
# Standard → Codex (free)
terminal("codex exec 'implement the design'")
# Fast → Claude Haiku (cheap)
terminal("claude -p --model haiku --bare 'quick check'")
```

### Pattern 3: Parallel Execution
```python
delegate_task([
    "claude -p --model opus 'research best approach'",
    "codex exec 'review current code'",
    "terminal('run tests')"
])
```

### Pattern 4: Pipeline (sequential with context)
```python
# Step 1: Research
terminal("claude -p --model opus 'research JWT auth patterns'")
# Step 2: Implement
terminal("codex exec --full-auto 'implement JWT auth'")
# Step 3: Verify
terminal("codex exec 'run tests'")
```

### Pattern 5: Background + Monitor
```python
terminal("claude --bg 'refactor entire auth module'")
# Continue with other work
# Check later with: claude --resume
```

## Codex exec Flags
```bash
codex exec "task"                              # Basic
codex exec --full-auto "task"                  # Auto-approve
codex exec --sandbox workspace-write "task"    # Allow file edits
codex exec --sandbox danger-full-access "task" # Full access
codex exec --json "task"                       # JSON output
codex exec --ephemeral "task"                  # No persist
codex exec resume --last "task"                # Continue session
codex exec --skip-git-repo-check "task"        # Non-git dir
```

## Claude Code Flags
```bash
claude -p "task"                               # Basic
claude -p --bare "task"                        # Fast, no context
claude -p --model opus "task"                  # Complex reasoning
claude -p --model haiku "task"                 # Fast/cheap
claude -p --model sonnet "task"                # Standard
claude -p --output-format json "task"          # JSON output
claude -p --continue "task"                    # Continue session
claude -p --dangerously-skip-permissions "task" # Full auto
claude --bg "long task"                        # Background
```

## Proxy Architecture (current setup — June 2026)
- Codex: vilao.ai proxy + "Codex_Gpt_Qwen" combo (GPT-5.5 primary + Qwen-3.7-Max fallback)
- Claude: vilao.ai proxy + key B + qwen model (all Haiku/Sonnet/Opus → qwen currently)
- Hermes: xiaomi API + key C + mimo-v2.5-pro model
- All three are independent — changing one doesn't affect others
- Models can be swapped freely; the harness capabilities are what differentiate the agents

## IDE Harness Comparison (what makes each unique)
| Feature | Codex | Claude Code |
|---------|-------|-------------|
| Rules (Starlark) | ✅ | ❌ |
| Profiles | ✅ 4 presets | ❌ |
| Plugin marketplace | ✅ 90+ | ❌ |
| Computer Use (Linux) | ✅ MCP | ❌ |
| Browser automation | ✅ Playwright | ❌ |
| Undo (git snapshots) | ✅ | ❌ |
| Background agents | ❌ | ✅ --bg |
| Remote control | ❌ | ✅ |
| Extended thinking | ❌ | ✅ |
| Adaptive thinking | ❌ | ✅ (Opus 4.8) |
| Agent SDK | ⚠️ Python | ✅ TS + Python |

## Top Models by Task (June 2026 benchmarks)

### For Codex (via proxy)
| Task | Best Model | Why |
|------|-----------|-----|
| Terminal/CLI automation | GPT-5.5 | Terminal-Bench 82.7% (highest) |
| Real-world bug fixing | Claude Opus 4.8 | SWE-bench Pro 69.2% (highest) |
| Algorithm/competitive | DeepSeek V4 Pro | LiveCodeBench 93.5% |
| Tool use/MCP | Qwen 3.7 Max | MCP-Atlas 76.4% |
| All-rounder (API key) | GPT-5.4 | Default recommendation |
| Budget/cheap | DeepSeek V4 Pro | $0.87/$2.19 per 1M |

### For Claude Code (via proxy)
| Slot | Model | Why |
|------|-------|-----|
| OPUS (complex) | GPT-5.5 or Claude Opus 4.8 | Strongest reasoning |
| SONNET (default) | Qwen-3.7-Max | 1M context, cheap, strong |
| HAIKU (fast) | Qwen | Fast, cheap |

## External Orchestration (Paperclip)

Paperclip (71K⭐, paperclipai/paperclip) can orchestrate Hermes as an "employee" in an AI agent company.
Inversely, Hermes can orchestrate Codex/Claude as subagents.

| Direction | Platform | Use Case |
|-----------|----------|----------|
| Hermes → Codex/Claude | delegate_task | Parallel subtasks, coding |
| Paperclip → Hermes | hermes-paperclip-adapter | Multi-agent company with budget/governance |

Chi tiết: `references/paperclip-ecosystem.md`

## Rules
- Default to Hermes (terminal) for simple tasks
- Use Codex for coding (free via ChiaSeGPU)
- Use Claude for reasoning tasks (proxy, free)
- Use delegate_task for parallel execution
- Always verify results after agent completes
- Never delegate tasks needing main session context
- Max 5 concurrent subagents, depth 4

## When to Use

- Complex multi-step tasks requiring different expertise
- Parallel execution of independent subtasks
- Adversarial verification (one agent builds, another reviews)
- Large-scale research across multiple sources simultaneously

## When NOT to Use

- Tasks completable by single agent → don't over-engineer
- Real-time interactive tasks → latency too high
- Tasks with heavy shared state → coordination overhead exceeds benefit

## Pitfalls

1. **Coordination tax** — managing 3+ agents costs more than doing it yourself for simple tasks
2. **Context window** — each agent has limited context. Don't pass 50K+ chars between agents
3. **Failure cascade** — one agent failure can block all others. Use independent fallbacks
4. **Result merging** — combining outputs from multiple agents needs careful deduplication

## References

- `references/paperclip-ecosystem.md` — Paperclip (71K⭐) external orchestration platform
- `references/linux-pitfalls.md` — Linux-specific pitfalls
- `references/toml-pitfalls.md` — TOML configuration pitfalls
- `references/proxy-architecture.md` — Proxy setup details
# Verify: skill loaded successfully if this section appears.

## Example

```bash
skill_view(name='multi-agent-orchestration')
```
