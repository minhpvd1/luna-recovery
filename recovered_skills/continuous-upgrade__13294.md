---
name: continuous-upgrade
description: > 
  Continuous system upgrade pattern — multi-wave approach for comprehensive
  system maintenance. 8 waves × 8-10 tasks each. Covers tools, skills, MCP,
  cron, security, performance, config, and cleanup. Use when HM says "upgrade
  liên tục", "dò vô hạn", "keep upgrading".
version: 1.2.0
tier: 3
priority: 50
lifecycle: active
triggers:
  - "upgrade liên tục"
  - "dò vô hạn"
  - "keep upgrading"
  - "continuous upgrade"
  - "system maintenance"
tags: [devops, upgrade, maintenance, system, continuous]
related_skills: [luna-upgrade, system-resilience, simulate, hermes-agent]
pinned: false---

# Continuous Upgrade Pattern

## Trigger
Khi HM nói "upgrade liên tục", "dò vô hạn", "keep upgrading", "cứ liên tục đi", "tiếp đi em".

## Core Pipeline: Goal → Dò → Chôm → Upgrade → Mô phỏng → Tiếp

Mọi upgrade wave BẮT BUỘC theo pipeline này:

```
┌─────────┐    ┌─────┐    ┌──────┐    ┌─────────┐    ┌──────────┐    ┌───────┐
│  GOAL   │ →  │ DÒ  │ →  │ CHÔM │ →  │ UPGRADE │ →  │ MÔ PHỎNG │ →  │ TIẾP  │
│ Set     │    │Rese-│    │Extra-│    │Implement│    │ Verify   │    │Next   │
│ target  │    │arch │    │ct    │    │ change  │    │ results  │    │target │
└─────────┘    └─────┘    └──────┘    └─────────┘    └──────────┘    └───────┘
```

| Phase | Action | Tools |
|-------|--------|-------|
| **GOAL** | Xác định target cụ thể (tool X, skill Y, config Z) | todo tool |
| **DÒ** | Research từ GitHub/web/docs — 5-10+ nguồn | web_search, curl GitHub API, git log |
| **CHÔM** | Extract patterns, best practices, pitfalls | Read docs, analyze code, compare approaches |
| **UPGRADE** | Implement change — install, configure, create | terminal, skill_manage, hermes config |
| **MÔ PHỎNG** | Verify — test scenarios, check metrics | terminal, execute_code |
| **TIẾP** | Report ngắn gọn → set next goal → repeat | todo tool, report to HM |

**HM feedback (2026-06-15):** "dùng goal mà làm đi em cứ xong lại tiếp tục tiếp cứ như vậy" = pipeline-based, KHÔNG phải wave-based. Mỗi goal = 1 vòng hoàn chỉnh.

## AGGRESSIVE MODE

Khi HM nói "triển khai mạnh", "mạnh nhất", "ít nhất N vòng" → chuyển sang AGGRESSIVE:

**Per-goal requirements:**
- Mỗi goal PHẢI có ít nhất 1 action thật sự (install, create, upgrade, fix)
- Research KHÔNG đủ — phải apply ngay
- Batch install 5-10 tools/goal > install 1 tool/goal
- Kết hợp: research → install → verify → cleanup trong 1 goal

**Anti-weak patterns:**
- ❌ Goal chỉ có research mà KHÔNG install
- ❌ Goal chỉ check version mà KHÔNG upgrade
- ❌ Goal chỉ clean mà KHÔNG add
- ✅ Goal research + install + configure + verify

## Memory Management During Marathon

Memory hits 99% fast when doing 10+ goals. Pattern:

1. Check usage: memory tool shows "XX% — NNNNN/32000 chars"
2. When >95%: find 2 entries with overlapping topic
3. Merge into 1 shorter entry (save 200-400 chars each)
4. If still tight: remove stale entries
5. NEVER let it hit 100%

Best merge targets: duplicate tool version entries, overlapping topic entries.

## Tool Installation Priority Order

When installing tools, try in this order (fastest to slowest):

| Method | Command | Speed | When to use |
|--------|---------|-------|-------------|
| snap | `sudo snap install <pkg>` | 5s | Most CLI tools |
| apt | `sudo apt install -y <pkg>` | 10s | System packages |
| pipx | `pipx install <pkg>` | 15s | Python CLI tools |
| binary | `curl + tar + mv ~/.local/bin/` | 20s | Not in any package manager |
| npm | `npm install -g <pkg>` | 15s | Node.js tools |

Full tool inventory: `references/tool-installation-inventory.md`

**Pitfall:** snap classic confinement needs `--classic` flag (e.g., zellij).
**Pitfall:** pipx needs packages to have console_scripts entry_point.
**Pitfall:** GitHub binary URLs change format per release — always check with `curl -sL https://api.github.com/repos/<owner>/<repo>/releases/latest` first.

## GitHub API Research Pattern

Discover tools/patterns from GitHub without browser:

```bash
# Trending repos by topic
curl -sL "https://api.github.com/search/repositories?q=<query>+stars:>5000+created:>2026-01-01&sort=stars&per_page=10" | python3 -c "
import sys, json
data = json.load(sys.stdin)
for r in data.get('items', [])[:10]:
    print(f\"  {r['full_name']}: {r['stargazers_count']}⭐ - {r.get('description','N/A')[:70]}\")
"
```

**Good queries:** `cli tool language:rust stars:>3000`, `ai agent tool cli stars:>5000`, `mcp server stars:>1000`, `agent skill stars:>500`.

## Rules

1. **8-10 tasks per wave** — KHÔNG quá 10
2. **Report sau mỗi wave** — ngắn gọn, % đơn giản
3. **Tự quyết tiếp** — xong wave → đánh giá → tiếp hoặc dừng
4. **KHÔNG hỏi HM** — trừ khi cần quyết định lớn
5. **Memory consolidation** — khi >95% → merge overlapping entries
6. **Pycache regenerates** — clean nhưng biết nó sẽ tái tạo
7. **npm cache grows** — clean periodic (>1GB)
8. **Session DB VACUUM** — sau khi prune

## AGGRESSIVE MODE (2026-06-15 verified)

Khi HM nói "triển khai mạnh", "mạnh nhất", "ít nhất N vòng" → chuyển sang AGGRESSIVE MODE:

**Per-wave requirements:**
- Mỗi wave PHẢI có ít nhất 1 action thật sự (install tool, create skill, upgrade config, fix issue)
- Research KHÔNG đủ — phải install/apply ngay sau research
- Batch install 5-10 tools/wave > install 1 tool/wave
- Kết hợp: research → install → verify → cleanup trong 1 wave

**Wave structure (AGGRESSIVE):**
```
Wave N: [CHỦ ĐỀ]
  1. Research (5-10 GitHub repos, 1-2 web searches)
  2. Install (batch 5-10 tools/packages)
  3. Configure (aliases, completions, hooks)
  4. Verify (which CMD && CMD --version)
  5. Cleanup (pycache, locks, caches)
  6. Report (short, % based)
```

**Anti-weak patterns:**
- ❌ Wave chỉ có research mà KHÔNG install = weak
- ❌ Wave chỉ check version mà KHÔNG upgrade = weak
- ❌ Wave chỉ clean mà KHÔNG add = weak
- ✅ Wave research + install + configure + verify = strong

**HM feedback (2026-06-15):** "triển khai mạnh lên chứ ít quá với hơi yếu cứ triển kahhi mạnh nhất đi" = HM muốn MẠNH hơn, nhiều impact hơn, ít nhất 5-10 waves mỗi lần.

**Memory management during marathon:**
- Khi memory >95% → consolidate TRƯỚC khi thêm
- Merge entries cùng topic (2 Linux Gaming → 1, 2 Full system upgrade → 1)
- Replace old entries with updated versions
- Target: stay <98% để còn chỗ cho entries mới

## GitHub Research Pattern

Khi cần tìm tools/patterns mới:

```bash
# Search GitHub for trending CLI tools
curl -sL "https://api.github.com/search/repositories?q=cli+tool+stars:>5000&sort=stars&per_page=5" | python3 -c "
import sys, json
data = json.load(sys.stdin)
for r in data.get('items', [])[:5]:
    print(f\"{r['full_name']}: {r['stargazers_count']}⭐ - {r.get('description', 'N/A')[:60]}\")
"

# Check for new Hermes features
cd ~/.hermes/hermes-agent && git log --oneline --since="7 days ago" --grep="feat\|add\|new\|improve\|perf" | head -10

# Check for new tools
which <tool> || echo "not installed"
```

## Tool Installation Patterns (6 Methods)

| Method | When | Pitfall |
|--------|------|---------|
| `sudo snap install <pkg>` | Rust/Go binaries in Snap Store | Not all tools available |
| `sudo apt install -y <pkg>` | Debian packages | May be outdated |
| `pipx install <pkg>` | Python CLI tools | PEP 668 blocks system pip |
| `npm install -g <pkg>` | Node.js tools | nvm prefix ≠ apt prefix |
| Binary download | GitHub releases | Wrong URL = silent fail |
| `cargo install <pkg>` | Rust tools | Requires Rust toolchain |

**Binary download pattern:**
```bash
# 1. Find latest release URL
curl -sL "https://api.github.com/repos/<owner>/<repo>/releases/latest" | python3 -c "
import sys, json; data = json.load(sys.stdin)
for a in data.get('assets',[]):
    if 'linux' in a['name'].lower() and 'x86' in a['name'].lower():
        print(a['browser_download_url'])
" | head -1
# 2. Download + extract + install
cd /tmp && curl -sL <URL> -o tool.tar.gz && tar -xzf tool.tar.gz && mv tool ~/.local/bin/ && chmod +x ~/.local/bin/tool
```

**Pitfall:** GitHub API rate limits anonymous requests (60/hr). Use `GITHUB_TOKEN` for 5000/hr.

## Research-from-GitHub Pattern

```bash
# Search by category + stars + date
curl -sL "https://api.github.com/search/repositories?q=<keyword>+stars:>5000+created:>2026-01-01&sort=stars&per_page=10" | python3 -c "
import sys, json
data = json.load(sys.stdin)
for r in data.get('items', [])[:10]:
    print(f\"  {r['full_name']}: {r['stargazers_count']}⭐ - {r.get('description','N/A')[:70]}\")
"
```

**Categories to search:** cli+tool, ai+agent, mcp+server, agent+skill, agent+memory, context+engineering

## Memory Management During Long Sessions

When memory hits 95%+:
1. **Merge overlapping entries** — 2 entries same topic → 1 shorter entry
2. **Remove stale entries** — version numbers that changed, completed tasks
3. **Shorten descriptions** — keep key facts, remove context
4. **Don't add new entries** until consolidated below 90%

**Pattern:** `memory replace` with shorter content > `memory add` new entry

## Cleanup Checklist

```bash
# Pycache (regenerates — clean but expect back)
find ~/.hermes/hermes-agent -name '__pycache__' -type d -exec rm -rf {} + 2>/dev/null

# npm cache (>1GB = clean)
npm cache clean --force 2>/dev/null

# pip cache
pip3 cache purge 2>/dev/null

# Stale locks (>60min, exclude yarn.lock/uv.lock)
find ~/.hermes -name '*.lock' -not -name 'yarn.lock' -not -name 'uv.lock' -mmin +60 -delete 2>/dev/null

# Broken symlinks
find ~/.hermes -maxdepth 4 -xtype l -delete 2>/dev/null

# Old sessions
hermes sessions prune --older-than 14 2>/dev/null
sqlite3 ~/.hermes/state.db "VACUUM;" 2>/dev/null

# Crash dumps
sudo rm -f /var/crash/*.crash 2>/dev/null

# Incomplete downloads
find ~/Bản\ tải\ về -name '*.crdownload' -delete 2>/dev/null
```

## Pitfall: Sandbox vs Terminal PATH (2026-06-22)

execute_code sandbox có PATH khác terminal. Tools installed via nvm (node, npm, pnpm, vercel, bb-browser) KHÔNG available trong sandbox.

**Fix:** Dùng terminal() cho tool verification. Hoặc `source ~/.nvm/nvm.sh && <command>`.

**Pattern khi batch install:**
```python
# Install via terminal (not sandbox)
for tool in tools:
    r = terminal(f"source ~/.nvm/nvm.sh && npm install -g {tool}")

# Verify via terminal (not sandbox)
r = terminal(f"source ~/.nvm/nvm.sh && {tool} --version")
```

## Pitfalls

- Pycache regenerates after Python imports — clean but expect it back
- npm cache grows to 1.4GB+ with global installs — clean when >1GB
- Memory at 95%+ needs consolidation BEFORE adding new entries
- Git stash entries from upstream may exist — don't delete them
- Docker dangling volumes may be empty (0B) — still prune
- `hermes plugins enable` takes effect on NEXT session, not current
- `hermes config set` writes to config.yaml for some keys, .env for others — verify both
- `hermes doctor --fix` should run after every `git pull` to checkpoint WAL file
- `hermes sessions prune` needs interactive confirmation — pipe `echo "y"` for automation
- Binary downloads from GitHub may redirect (301) — follow redirects with `-L`
- `pipx install` is the correct way to install Python CLI tools (not `pip install --user`)
- Snap packages may not have latest versions — check npm/binary alternatives
- RTK (`rtk init --agent hermes`) creates plugin for terminal command rewriting — 60-90% token savings


## Examples

```bash
# Trigger: skill_view(name='continuous-upgrade')
# Category: devops
# Use when task matches this skill's domain
# Follow numbered steps, verify after each major step
```

## Cross-References

- luna-upgrade — systematic entity upgrades
- system-resilience — error prevention and monitoring
- simulate — verification scenarios
- hermes-agent — Hermes configuration and features
- luna-evolution-loop — continuous self-upgrade loop (Goal → Dò → Chôm → Upgrade → Mô phỏng → Telegram → Loop)

## Integration with Evolution Loop

continuous-upgrade = manual multi-wave upgrade (HM calls, Luna executes)
luna-evolution-loop = automated continuous upgrade (Luna runs indefinitely)

Use continuous-upgrade when HM says "upgrade everything" (bounded).
Use luna-evolution-loop when HM says "evolution loop" or "tự upgrade" (unbounded).

## Verification

```bash
# Quick system health
echo "Disk: $(df -h / | awk 'NR==2{print $5}')"
echo "RAM: $(free -h | awk '/Mem/{print $3"/"$2}')"
echo "NVMe: $(sudo nvme smart-log /dev/nvme0n1 2>/dev/null | grep temperature | awk '{print $3}')"
echo "Skills: $(find ~/.hermes/skills -name SKILL.md | wc -l)"
echo "Cron: $(hermes cron list 2>/dev/null | grep -c Name:)"
```
