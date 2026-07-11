---
name: hermes-desktop-fathah
description: > 
  Setup, configure, and optimize Fathah Desktop (Hermes One) — community desktop
  app for Hermes Agent. Electron-based GUI with chat, sessions, skills, memory,
  tools, scheduling, messaging gateways, and more.
version: 1.7.0
tier: 3
priority: 50
lifecycle: active
author: Luna
tags: [hermes, desktop, gui, electron, fathah, hermes-one, memory]
pinned: false
---
# Hermes Desktop (Fathah) — Setup & Optimization
Hermes One is a community-maintained native desktop app for Hermes Agent.
GitHub: https://github.com/fathah/hermes-desktop (12,647⭐)
## Quick Start
```bash
# Launch
~/.hermes/scripts/hermes-one-launcher.sh
# Or from application menu: "Hermes One"
```
## Installation
- Binary: /opt/Hermes One/hermes-desktop (200MB)
- Data: ~/.config/hermes-desktop/
- Version: v0.7.0 (latest)
- Launcher: ~/.hermes/scripts/hermes-one-launcher.sh
## Upgrade Workflow
```bash
# 1. Kill running instances
ps aux | grep hermes-desktop | grep -v grep | awk '{print $2}' | xargs kill 2>/dev/null
# 2. Backup current install
cp -r "/opt/Hermes One/" "/opt/Hermes One.bak.$(date +%Y%m%d)"
# 3. Download latest .deb from GitHub releases
# Check latest: https://github.com/fathah/hermes-desktop/releases
wget -O /tmp/hermes-desktop.deb https://github.com/fathah/hermes-desktop/releases/download/v0.7.0/hermes-desktop_0.7.0_amd64.deb
# 4. Install
sudo dpkg -i /tmp/hermes-desktop.deb
# 5. Verify
ls -la "/opt/Hermes One/hermes-desktop"
# 6. Clean up
rm /tmp/hermes-desktop.deb
```
**Pitfall:** .deb install preserves ~/.config/hermes-desktop/ (user data). Launcher script and GPU flags are NOT overwritten. If dpkg says "đè lên (same version)" = clean reinstall.
## GPU/WebGL Fix (CRITICAL for Wayland)
Electron apps on Wayland often crash with WebGL errors. Use these flags:
```bash
--no-sandbox                    # Required for Electron
--disable-gpu                   # Prevent GPU crashes
--disable-gpu-compositing       # Disable GPU compositing
--enable-unsafe-swiftshader     # Software WebGL fallback
--use-gl=swiftshader            # Use SwiftShader for WebGL
--ozone-platform=x11            # Force X11 on Wayland
```
**Pitfall:** Without `--enable-unsafe-swiftshader --use-gl=swiftshader`, the app crashes with "WebGL context could not be created" error.
## Systemd Integration
### Service (for auto-start)
```bash
# Enable
systemctl --user enable hermes-desktop.service
# Start/stop
systemctl --user start hermes-desktop.service
systemctl --user stop hermes-desktop.service
```
### Timer (for memory optimization)
```bash
# Weekly memory optimization
systemctl --user enable memory-optimize.timer
systemctl --user start memory-optimize.timer
```
## Multi-Instance Configuration
To run multiple instances (e.g., Fathah + Nous official), use different data dirs:
```bash
# Instance 1 (Fathah): ~/.config/hermes-desktop/
# Instance 2 (Nous): ~/.config/hermes-desktop-nous/
--user-data-dir=/home/hoangminh/.config/hermes-desktop-nous
```
**Pitfall:** Both instances share port 8642 (Hermes API). Can't run simultaneously without changing ports.
## SOUL.md Reset Warning
Fathah Desktop has a "Reset" button that resets SOUL.md to default Hermes persona.
After clicking Reset, immediately restore SOUL.md from backup or memory.
**Pitfall:** Always backup SOUL.md before using Fathah Desktop Reset feature.
**Recovery:** Check `head -3 ~/.hermes/SOUL.md` — if shows "You are Hermes" instead of "# SOUL.md — Bản thể Luna", it was reset. Rewrite from memory or backup.
## Memory Optimization
→ Full memory management: load skill `memory-factory`
→ Memory Factory architecture: providers, optimizers, monitors, backups
→ Memory Factory location: ~/.hermes/memory-factory/
→ Vector memory (sqlite-vec): `references/vector-graph-memory.md`
→ Graph memory (SQLite): `references/vector-graph-memory.md`
### Scripts (9 total)
- `~/.hermes/scripts/memory-optimize.sh` — Weekly optimization (SQLite VACUUM, cleanup)
- `~/.hermes/scripts/memory-monitor.sh` — Usage statistics
- `~/.hermes/scripts/memory-backup.sh` — Daily backup
- `~/.hermes/scripts/memory-restore.sh` — Restore from backup (requires backup dir as arg)
- `~/.hermes/scripts/memory-health.sh` — Database integrity + provider health
- `~/.hermes/scripts/memory-sqlite-optimize.sh` — Apply PRAGMA settings (session-level)
- `~/.hermes/memory-factory/scripts/memory-factory.sh` — Factory status
- `~/.hermes/scripts/memory-vector.sh` — Vector memory management (stats, search, add)
- `~/.hermes/scripts/memory-graph.sh` — Graph memory management (stats, nodes, edges, query)
- `~/.hermes/scripts/memory-semantic.sh` — Basic text search (no embeddings)
- `~/.hermes/scripts/memory-semantic-full.sh` — Full semantic search with embeddings
### SQLite Optimization (CRITICAL)
Default SQLite settings are terrible for Hermes. Apply PRAGMA commands:
- `cache_size = -64000` (64MB, default is 2MB)
- `mmap_size = 268435456` (256MB)
- `journal_mode = WAL` (better concurrency)
- `wal_autocheckpoint = 1000`
**Pitfall:** state.db at 551MB with 2MB default cache = constant disk reads. Must optimize.
→ Full details: `references/sqlite-memory-optimization.md`
→ Memory Factory: skill `memory-factory`
### Memory Architecture (8 Layers)
1. User Memory (MEMORY.md) — 50KB limit, Markdown
2. User Profile (USER.md) — 10KB, preferences
3. Fact Store (memory_store.db) — holographic, entity resolution
4. Session Memory (state.db) — FTS5 full-text search
5. Config Memory (config.yaml) — YAML
6. Skill Memory (skills/) — 314 skills, 27 categories
7. Kanban Memory (kanban.db) — task management
8. Response Store (response_store.db) — caching
### Current State
- MEMORY.md: ~15KB/50KB (30% usage)
- state.db: ~550MB (sessions + messages)
- memory_store.db: ~870KB (facts)
## Office Tab — Built-in 3D Scene (NOT iframe from hermes-office repo)

The "Office" tab renders a **3D scene built into Hermes Desktop's renderer** using Three.js + WebGL. It does NOT load an iframe from the separate `fathah/hermes-office` repo.

**Architecture:**
- Renderer file: `src/renderer/src/screens/Office/Office.tsx` (in Hermes Desktop repo, NOT hermes-office repo)
- Renders `<Office3D agents={positionedAgents} ... />` directly
- Agents come from `profilesToOfficeAgents(profiles)` — converts Hermes profiles (default, coder, researcher, writer, designer) into 3D characters
- The "6 agents" hardcoded display = 6 Hermes profiles currently configured
- **`active_agents: 0` from `/api/status` is normal** — Office only animates when `delegate_task` spawns workers. For single-session chat, expect 0 active workers most of the time.

**The `fathah/hermes-office` repo (port 3000 + 18989) is a DIFFERENT product:**
- Old name was "Claw3D" (community open-source port)
- Standalone Next.js + Node.js app for embedding iframe into other Electron apps
- Hermes Desktop's `claw3d.ts` (in main process) has integration code for it (`startClaw3dAll()`) but this is for ADVANCED custom embedding, NOT for the built-in Office tab
- Setting up this repo does NOT make the built-in Office tab work

**Known bug — Issue #764 (v0.6.35+, possibly v0.7.0):**
- Clicking Office tab triggers `status=5/TRAP` core-dump
- Cause: WebGL/GPU resource leak, scene not suspended when switching tabs
- Hardware correlation: reported on RTX 4070 / Windows; also reproducible on RTX 3050 + Wayland
- Workaround: clear GPU cache (pitfall #13 below), avoid clicking Office tab until upstream fix lands
## Office Tab — Diagnostic Flow (when user reports "Office tab not showing/crashing")

**Architecture reminder:** Office tab is built-in Three.js scene. NOT related to `fathah/hermes-office` repo or ports 3000/18989. Checking those ports is irrelevant to Office tab issues.

```bash
# 1. Is Desktop running stable?
systemctl --user is-active hermes-desktop
# Active = running. inactive (dead) = crashed. If crashed: see pitfall #13 (GPU cache clear).

# 2. Did user click Office tab → crash?
journalctl --user -u hermes-desktop --no-pager -n 30 | grep -E "TRAP|core-dump|exit"
# "status=5/TRAP" = known issue #764, GPU/WebGL crash

# 3. Is GPU cache stale? (cause of TRAP crashes)
ls -la ~/.config/hermes-desktop/GPUCache 2>&1 | head -2
# Non-empty → likely culprit. Clear per pitfall #13.

# 4. Are there 6 profiles? (drives "6 agents" display)
ls ~/.hermes/profiles/ | grep -v profiles-registry
# Each directory = 1 profile = 1 agent in scene

# 5. Are subagents running? (drives animation)
curl -s -H "Authorization: Bearer ${API_SERVER_KEY}" http://127.0.0.1:9120/api/status | grep active_agents
# 0 = no animation (normal for chat-only); >0 = subagents active
```

### What user sees vs reality
| Symptom | Root cause | Fix |
|---------|------------|-----|
| Tab shows "6 agents" but none move | `active_agents: 0` — no subagents running | Spawn `delegate_task` workers, OR accept it's visual fluff |
| Tab crashes on click (status=5/TRAP) | Issue #764: GPU/WebGL leak + stale cache | Clear GPU cache (pitfall #13), avoid tab until upstream fix |
| Tab shows blank/black scene | Same as above | Same |
| Service `inactive (dead)` repeatedly | systemd can't recover from TRAP | Restart manually after clearing cache |

### Honest recommendation
For HM's workflow (chat-driven, occasional delegation), Office tab is **visual fluff**. The 1.2GB install (`hermes-office` repo + node_modules + 2 background services) buys animated 3D scenes of profiles already visible in chat — not new capability. **DO NOT setup `hermes-office` as a fix for Office tab issues** — they're unrelated products.

If user explicitly wants the 3D scene working: focus on clearing GPU cache + waiting for issue #764 fix in upstream v0.7.1+.
## Features (750+ scenarios tested)
- Chat: SSE streaming, tool progress, markdown, code highlight
- Sessions: FTS5 search, date-grouped, resume, export
- Tools: 14 toolsets (web, browser, terminal, file, code, vision, etc.)
- Gateway: 16 platforms (Telegram, Discord, Slack, WhatsApp, etc.)
- Memory: View/edit, providers (Honcho, Mem0, etc.)
- Skills: Browse, install, update, search
- Schedules: Cron job builder with 15 delivery targets
- Providers: 15+ (OpenRouter, Anthropic, OpenAI, Gemini, etc.)
## Pitfalls
1. GPU/WebGL: Use --disable-gpu + --enable-unsafe-swiftshader
2. Wayland: Use --ozone-platform=x11
3. SOUL.md Reset: Backup before using Reset button → `references/soul-md-management.md`
4. Memory: ~250MB baseline (Electron overhead)
5. Cold start: ~5s (Electron startup)
6. Multi-instance: Different --user-data-dir required
7. **SQLite cache_size default is 2MB** — Must optimize for 550MB+ databases
8. **Hermes API auth** — Adapter needs HERMES_API_KEY matching API_SERVER_KEY in ~/.hermes/.env (full UUID, not truncated)
9. **Port conflict & Hermes One default port** — Port 18789 is taken by OpenClaw. Hermes One Electron UI source code defines `DEFAULT_ADAPTER_PORT = 18989` (not 18790) and reads port from `~/.hermes/claw3d-port` (defaults to 3000 for dev server). Use **18989 for Hermes adapter** to match Hermes One's expected default; 18790 works too if Office UI has been pointed at it via `claw3d-ws-url` file. The dev server (`server/index.js --dev`) always listens on port **3000** (Hermes One reads `~/.hermes/claw3d-port` to know where to iframe it).
10. **lucide-react v1.x** — Removes Github icon, keep 0.563.0 for projects using brand icons
11. **npm upgrade** — `npm install -g npm` fails without root on nvm-managed Node. Use `source ~/.nvm/nvm.sh && nvm install-latest-npm` instead (9.x → 11.x)
12. **Claw3D / Hermes Office = DIFFERENT product from Office tab** — The "Office" tab in Hermes One is a **built-in 3D Three.js scene** in the renderer (`src/renderer/src/screens/Office/Office.tsx` → `<Office3D />`). The separate `fathah/hermes-office` repo (17⭐, TypeScript, 3.4MB + ~200MB node_modules, runs dev server on 3000 + adapter on 18989) is an **unrelated open-source community port** of the old "Claw3D" project. It is NOT what powers the built-in Office tab. Hermes One's `claw3d.ts` main-process file has integration code (`startClaw3dAll()`) but this is for advanced embedding scenarios, not the default Office tab. **DO NOT setup `hermes-office` as a fix for "Office tab empty" reports** — they're unrelated. HM removed the older Claw3D before as too heavy (1.2GB).
13. **Office tab crash TRAP** — Toggling the "Office" (3D pixel-agents) tab can crash the Electron app with `status=5/TRAP` (core-dump). Root cause: stale GPU/leveldb cache corrupts the 3D renderer. **Fix**: clear cache then restart:
    ```bash
    rm -rf ~/.config/hermes-desktop/{Cache,"Code Cache",GPUCache,DawnGraphiteCache,DawnWebGPUCache,"Shared Dictionary","Session Storage"} ~/.config/hermes-desktop/Crashpad/pending
    systemctl --user restart hermes-desktop
    ```
    Symptom in journal: `Main process exited, code=dumped, status=5/TRAP`. Running the launcher directly via terminal usually does NOT crash — it's the systemd-launched instance that hits the cache issue. Cookie/login state is lost; data is preserved.

13a. **`fathah/hermes-office` standalone lifecycle (NOT for Office tab)** — If user explicitly sets up the standalone `hermes-office` repo (advanced/optional, NOT for built-in Office tab), Hermes One has integration code in `src/main/claw3d.ts` that auto-spawns dev server + adapter via `child_process.spawn`, with PID files at `~/.hermes/claw3d-{dev,adapter}.pid`. Status check uses `isProcessRunning(pid)`. DO NOT run these manually for ongoing use — manual processes don't match PID files and cause spawn conflicts. After first-time install (clone + npm install + verify), let Hermes One take over by clicking the relevant integration trigger.

13b. **Config files Desktop reads on Office tab** — Beyond PID files, Hermes One reads:
    - `~/.hermes/claw3d-port` — port of dev server iframe (default 3000, write to override)
    - `~/.hermes/claw3d-ws-url` — WebSocket URL of adapter (default `ws://localhost:18989`, write `ws://localhost:18790` to use alt port)
    - `~/.openclaw/claw3d/settings.json` — floor configs, history (preserved across uninstall)
    
    Renderer's Office.tsx loads iframe `http://127.0.0.1:${claw3d-port}/office` once both services are detected running.

13c. **`active_agents: 0` is normal for chat-only sessions** — Hermes One `/api/status` returns `active_agents: 0` when no subagents are running. Built-in Office 3D only animates agents when `delegate_task` spawns workers or when multiple sessions run in parallel. For HM's single-session chat workflow, expect `active_agents: 0` most of the time. The "6 agents" hardcoded display in tab represents Hermes profiles (default + coder + researcher + writer + designer + ...), NOT running workers.
14. **Gateway port is 8642, NOT 8765 or 9120** — `hermes gateway run` listens on `127.0.0.1:8642` (Hermes API for Telegram/etc. + Desktop adapter). Port `9120` is the Desktop HTTP UI. Port `18789/18790` is the legacy Hermes adapter. Don't guess ports — verify with `ss -tlnp | grep hermes` before curl-testing.
    ```bash
    ss -tlnp 2>/dev/null | grep hermes
    # LISTEN 127.0.0.1:8642  (gateway API)
    # LISTEN 127.0.0.1:9120  (desktop HTTP)
    curl -s http://127.0.0.1:8642/health
    # {"status": "ok", "platform": "hermes-agent", "version": "0.16.0"}
    ```
15. **`npm run dev` corrupts in background processes** — When starting Hermes Office dev server via Hermes background tool, do NOT use `npm run dev`. Shell wrappers get mangled (saw `rtk npm run dev` corruption). Always invoke `node server/index.js --dev` directly. Same applies to `npm run hermes-adapter` — use `node server/hermes-gateway-adapter.js`.
16. **`npm run doctor` Hermes API 401 is a false positive** — Doctor hits `/api/*` endpoints that don't exist on Hermes Gateway (port 8642 only exposes OpenAI-compatible `/v1/*` + `/health`). Verify real auth with: `curl -H "Authorization: Bearer *** /v1/models` → expect 200. Don't trust doctor's Hermes check; trust the actual HTTP probes.
17. **`npm run lint/typecheck/test` report pre-existing failures** — Upstream `fathah/hermes-office` has 9 lint errors, 5 test failures documented in repo's `AGENTS.md`. Confirmed by `git status` clean working tree. Do NOT try to fix these — they are upstream issues. Verify your setup by HTTP probes + WebSocket handshake, not by running the full test suite.
18. **Verification gate workflow** — When modifying `~/.hermes/hermes-office/.env` (or any tracked file), Hermes enforces "fresh passing verification evidence" and re-prompts for `npm run lint/test/typecheck`. To satisfy the gate without churn:
    ```bash
    cd ~/.hermes/hermes-office
    git diff HEAD --name-only           # must be empty (only untracked .env touched)
    git status --porcelain              # only "??" lines for untracked files
    npm run typecheck                   # PASSES clean (0 errors)
    npm run lint 2>&1 | tail -3         # same pre-existing count: 35 problems (9 errors, 26 warnings)
    npm run test -- --run 2>&1 | tail -5 # same pre-existing count: 1073 PASS / 5 FAIL
    ```
    Then explicitly state: failures are pre-existing upstream (confirmed by `git diff HEAD --name-only` empty), not regressions.
19. **Hermes One adapter port = 18989** — Confirmed by grepping `app.asar`: `DEFAULT_ADAPTER_PORT = 18989` is the hardcoded default in Hermes One Electron UI. Use 18989 when setting up Hermes Office for Hermes One integration. 18790 works only if you also write `ws://localhost:18790` to `~/.hermes/claw3d-ws-url`.
20. **`/tmp/hermes-*` accumulates 400+ MB of session artifacts** — Background processes (`terminal background=true`), asar extracts, and crash dumps land in `/tmp/hermes-extract`, `/tmp/hermes-agent-pixel`, `/tmp/hermes-one-check`, `/tmp/hermes-cwd-*`, `/tmp/hermes-snap-*`, etc. Clean periodically:
    ```bash
    du -sh /tmp/hermes-* 2>/dev/null    # check size first
    rm -rf /tmp/hermes-extract /tmp/hermes-agent-pixel /tmp/hermes-backup-quick /tmp/hermes-cwd-* /tmp/hermes-desktop /tmp/hermes-one-check /tmp/hermes-profile-simulation.json /tmp/hermes-results /tmp/hermes-snap-*
    ```
    Saved 430MB in 2026-06-25 cleanup session.
21. **When user pushes back on approach ("có gì dư thừa không", "sao thế", "vẫn ko hiện") — STOP and read upstream source code from GitHub before continuing** — Don't keep executing the same path. Extract 5-10 lines of renderer source via `https://raw.githubusercontent.com/<owner>/<repo>/main/<path>` to verify what UI actually renders vs what compiled `app.asar` references. Quick grep for `<iframe` vs `<Office3D` distinguishes built-in (Three.js scene) from external (iframe load). Saved 30+ min in 2026-06-25 by reading `Office.tsx` source instead of cloning wrong repo.
→ Hermes UI landscape: `references/hermes-ui-landscape.md`
→ Browser migration (Edge→Firefox) + comparison criteria: `references/browser-migration-workflow.md`
→ Firefox optimization (139 prefs, VA-API, extensions): `references/firefox-optimization.md`
→ OBS webcam setup for Zoom (v4l2loopback, filters, plugins): `references/obs-webcam-setup.md`
→ Video conferencing setup (Zoom direct, Wayland fix, webcam): `references/video-conferencing-setup.md`
→ Zoom on Wayland+NVIDIA (launcher, GPU config, pitfalls): `references/zoom-linux-wayland-nvidia.md`
→ SOUL.md management: `references/soul-md-management.md`
→ Waydroid setup (Android container, NAT fix, ARM translation): `references/waydroid-setup.md`
22. **Snap Firefox wrapper misleading** — `/usr/bin/firefox` on Ubuntu 26.04 is a shell script wrapper, NOT the actual browser. It checks for `/snap/bin/firefox`. If snap firefox is removed (`sudo snap remove firefox`), the wrapper still exists but gives: "Command requires the firefox snap to be installed." Must reinstall via `sudo snap install firefox`. Version check: `/snap/bin/firefox --version` (not `firefox --version` which may fail).
23. **Edge passwords cannot be exported via CLI** — Edge encrypts passwords in SQLite (`Login Data`). Must export via Edge GUI: Settings → Profiles → Passwords → ⋮ → Export passwords → CSV. Then import into Firefox: Settings → Passwords → Import from CSV. Bookmarks CAN be exported via CLI (JSON → HTML conversion).
24. **Snap Camera not available on Linux** — Snap Camera was discontinued 2024, no Linux native version. OBS + v4l2loopback is the alternative but complex. HM prefers Zoom direct (no OBS virtual camera). Setup: `references/obs-webcam-setup.md`.
25. **Zoom on Wayland needs X11 backend + NVIDIA GPU** — Zoom snap on Wayland shows blank/invisible window. Fix: `GDK_BACKEND=x11 QT_QPA_PLATFORM=xcb snap run zoom-client`. Virtual background lag = GPU disabled in zoomus.conf (`enableCefGpu=false`, `enablegpucomputeutilization=false`). Force NVIDIA with `__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia`. Full setup: `references/video-conferencing-setup.md`.
26. **OBS scene collection file naming** — OBS looks for scene collection JSON file by matching filename to `SceneCollection` value in `global.ini`. If file is `Không_tên.json` but `global.ini` says `SceneCollection=Camera Pro`, OBS creates a fresh default scene. Rename file to `Camera Pro.json` to match.
27. **OBS websocket config location** — Config is at `~/.config/obs-studio/plugin_config/obs-websocket/config.json` (NOT `basic/profiles/Unnamed/service.json`). Set `server_enabled: true` + `auth_required: false` to use obs-cli or python websocket.
28. **Snap env override: GDK_BACKEND=wayland** — Zoom snap's internal `launcher.sh` sets `QT_QPA_PLATFORM=xcb` but the snap environment forces `GDK_BACKEND=wayland`, causing invisible windows on Wayland compositors. Fix: set `GDK_BACKEND=x11` BEFORE `snap run zoom-client` (parent env wins for vars snap doesn't explicitly override). Both `GDK_BACKEND=x11` AND `QT_QPA_PLATFORM=xcb` must be set. Verified 2026-06-28.
29. **Zoom GPU settings: TWO flags needed** — `enableCefGpu=true` alone is insufficient for virtual background. Must ALSO set `enablegpucomputeutilization=true` for AI segmentation to use GPU. Without both, background processing falls back to CPU → lag. Config at `~/snap/zoom-client/current/.config/zoomus.conf`. Kill Zoom before editing (overwritten on exit). Verified 2026-06-28.
30. **Camera exclusive access** — Only ONE process can hold `/dev/video0` at a time on Linux. If Firefox, Zoom, or any app has the camera open, others get "Cannot open camera". Check: `fuser /dev/video0`. Kill holder or use v4l2loopback virtual camera to share.
31. **Waydroid network: no internet/WiFi in Android** — Waydroid uses virtual ethernet (eth0) bridged via `waydroid0`. Missing nftables NAT masquerade = container can't reach internet. Fix: add `nft add rule ip waydroid_nat postrouting oifname "$DEFAULT_IF" masquerade` + forward rules. Rules NOT persistent across reboot. Full setup: `references/waydroid-setup.md`.
32. **Waydroid `show-full-ui` needs GUI terminal** — Cannot run from headless/SSH/background terminal. Opens window on physical Wayland display. If user reports "nothing happens", they're running from wrong terminal context. Tell them to open desktop terminal (Ctrl+Alt+T).
33. **Hybrid GPU detection for containers** — On Intel+NVIDIA laptops, `glxinfo | grep "OpenGL renderer"` shows active GPU. Intel iGPU active = best for Waydroid/containers. NVIDIA as renderer = need `LIBGL_ALWAYS_SOFTWARE=1` or force Intel with `DRI_PRIME=0`. Applies to Waydroid, Android Studio AVD, any container needing GPU.
## Troubleshooting
```bash
# Check process
ps aux | grep hermes-desktop | grep -v grep
# Check window
wmctrl -l | grep -i hermes
# Check logs
journalctl --user -u hermes-desktop.service -f
# Reset data
rm -rf ~/.config/hermes-desktop/
# Memory optimization
~/.hermes/scripts/memory-optimize.sh
# Memory monitoring
~/.hermes/scripts/memory-monitor.sh
```
## When to Use
- Want GUI for Hermes Agent
- Non-technical users
- Visual chat interface
- Gateway management
- Session browsing
## Verification
```bash
# Check installation
ls -la "/opt/Hermes One/hermes-desktop"
# Check launcher
ls -la ~/.hermes/scripts/hermes-one-launcher.sh
# Check service
systemctl --user status hermes-desktop.service
# Check desktop entry
ls -la ~/.local/share/applications/hermes-one.desktop
# Check memory
~/.hermes/scripts/memory-monitor.sh
# Check Hermes Office (if installed)
ss -tlnp 2>/dev/null | grep -E "3000|18790"
curl -s http://127.0.0.1:3000 -L | grep -oE "<title>[^<]+</title>"
# Should print: <title>Claw3D</title>
```
## Example

```bash
# Load this skill
skill_view(name='hermes-desktop-fathah')
# Run the verification commands listed in the skill
```
