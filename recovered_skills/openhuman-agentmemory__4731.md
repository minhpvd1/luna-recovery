---
name: openhuman-agentmemory
description: OpenHuman desktop AI agent + agentmemory bridge for sharing memory across agents (Hermes, Codex, Claude Code). Covers installation, config, integrations, auto-fetch, and memory sharing patterns.
version: 1.0.0
triggers:
  - openhuman
  - agentmemory
  - memory bridge
  - auto-fetch integrations
  - memory sharing
  - 118 integrations
  - memory tree
tier: 3
priority: 50
pinned: false---

# OpenHuman + AgentMemory Bridge

OpenHuman = personal AI data layer (auto-fetch 118+ services, Memory Tree).
AgentMemory = shared memory server for multiple agents.

## When to Use

- Setting up OpenHuman on a new machine
- Configuring agentmemory bridge for multi-agent memory sharing
- Debugging OpenHuman config or integration issues
- Adding new integrations to OpenHuman

## Architecture

```
OpenHuman (desktop app, Tauri)
  ├── Auto-fetch: Gmail, GitHub, Slack, Notion (mỗi 20 phút)
  ├── Memory Tree → SQLite + Obsidian vault
  ├── TokenJuice: compress 80% token
  └── agentmemory backend → localhost:3111
                │
                ▼
        AgentMemory Server (REST API)
        ├── POST /agentmemory/remember
        ├── POST /agentmemory/smart-search
        ├── GET /agentmemory/memories
        └── GET /agentmemory/health
                │
        ┌───────┼───────┐
        ▼       ▼       ▼
    Hermes   Codex   Claude Code
    (đọc/ghi memory chung)
```

## Installation

### Ubuntu/Debian (.deb)
```bash
curl -L -o /tmp/openhuman.deb \
  "https://github.com/tinyhumansai/openhuman/releases/download/v0.57.44/OpenHuman_0.57.44_amd64.deb"
sudo dpkg -i /tmp/openhuman.deb
sudo apt-get install -f -y  # Fix dependencies (libxdo3)
```

### Binary path
```bash
/usr/bin/OpenHuman  # symlink to /usr/share/OpenHuman/OpenHuman
```

### AgentMemory
```bash
pnpm install -g @agentmemory/agentmemory
agentmemory  # Starts on localhost:3111
```

## Configuration

### OpenHuman config
```
~/.openhuman/users/<user_id>/config.toml
```

Key settings:
```toml
[memory]
backend = "agentmemory"          # Use shared memory server
agentmemory_url = "http://localhost:3111"
agentmemory_timeout_ms = 5000
auto_save = true

[autonomy]
level = "supervised"             # or "autonomous"
workspace_only = true
```

### AgentMemory systemd service
```
~/.config/systemd/user/agentmemory.service
```

## Integration Points

### 1. Auto-fetch (OpenHuman → Memory)
- Gmail, Notion, Slack = native auto-ingest (mỗi 20 phút)
- 118+ others = proxied tools (callable, no auto-ingest)
- Data → Memory Tree → agentmemory

### 2. Memory Share (agentmemory → Hermes/Codex/Claude Code)
- agentmemory REST API on localhost:3111
- Any agent can read/write via API
- Hybrid BM25 + vector + graph retrieval

### 3. Hermes Control Pattern
```
Hermes terminal() → agentmemory API → read/write shared memory
Hermes terminal() → OpenHuman CLI → trigger actions
Hermes config → agentmemory URL → auto-connect
```

## Pitfalls

### P1: AppImage crashes on Wayland
- OpenHuman AppImage + Wayland = crash on startup
- **Fix:** Use .deb package instead (recommended for Ubuntu)
- Or set env: `WEBKIT_DISABLE_COMPOSITING_MODE=1`

### P2: config.toml duplicate keys
- Multiple `[section]` blocks with same key = last wins
- Always check for duplicates after editing

### P3: agentmemory not auto-starting
- agentmemory doesn't auto-start with OpenHuman
- **Fix:** Create systemd user service (see Installation)

### P4: Memory backend change requires restart
- Changing `backend = "sqlite"` → `"agentmemory"` requires OpenHuman restart
- No hot-reload for memory backend

### P5: Only 3 native auto-fetch integrations
- Gmail, Notion, Slack = auto-ingest into Memory Tree
- Other 118+ = proxied tools (callable but no auto-ingest)
- Don't expect all 118+ to auto-fetch

### P6: OpenHuman desktop must be running
- OpenHuman = desktop app, laptop must be open
- For server-only: use `openhuman-core` headless (separate download)
- agentmemory server runs independently (no OpenHuman required)

## Version Info
- OpenHuman: v0.57.44 (2026-06-17)
- AgentMemory: v0.9.27
- License: GNU GPL-3.0
- Platform: Linux x64 (.deb, AppImage), macOS (.dmg), Windows (.msi)

## References

- `references/agentmemory-api.md` — REST API endpoints
- `references/openhuman-config.md` — config.toml reference


## Examples

```bash
# Trigger: skill_view(name='openhuman-agentmemory')
# Category: devops
# Use when task matches this skill's domain
# Follow numbered steps, verify after each major step
```

## Verification

- Output matches expected format?
- No errors in execution?
- Results reproducible?