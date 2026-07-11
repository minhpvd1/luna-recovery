---
name: hermes-desktop
description: >
  Install and run Hermes Desktop GUI app — official Nous Research release and community fork. Native macOS/Windows/Linux desktop interface for Hermes Agent. Use when the user wants to install or run the Hermes desktop application. Triggers on 'hermes desktop', 'GUI', 'desktop app', 'install desktop'.
version: 2.3.0
lifecycle: active
tier: 3
priority: 50
pinned: false---

# Hermes Desktop

Desktop companion app cho Hermes Agent — Electron-based GUI.

## Official (Nous Research) — Ra mắt 03/06/2026

**Đây là bản CHÍNH THỨC từ Nous Research**, không phải community fork.
Page: https://hermes-agent.nousresearch.com/desktop
Version: v0.15.1+ (rebuilt from main 2026-06-05, 20+ commits after v0.15.2 release)

### Tính năng
- Streaming responses + live tool activity
- Right pane preview (web, files, tool output)
- File browser tích hợp
- Voice input/output
- Settings UI (không cần config edit)
- 5 sandbox backends: Local, Docker, SSH, Singularity, Modal
- Shared sessions: Desktop ↔ CLI ↔ Gateway (cùng agent core, cùng config/skills/memory)

### Install Official

| Platform | Cách cài |
|----------|----------|
| macOS 12+ | Download từ /desktop page |
| Windows 10/11 | Download từ /desktop page |
| Linux (any distro) | `curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh \| bash --include-desktop` |

**Pitfall:** Official Desktop dùng `--include-desktop` flag trong install script. Không phải .deb/.AppImage pre-built — **build từ source** (vite + electron-builder). Cần Node.js >= 22. Thời gian: 1-3 phút (Electron ~150MB download + build). Kích thước unpacked: ~330MB. Lần đầu mở: ~5-10s (Electron cold start).

**Pitfall:** `npm run dist:linux` (build .deb/.AppImage) FAIL với error `Please specify project homepage` — electron-builder thiếu homepage metadata trong package.json. **Fix:** chỉ build unpacked directory:
```bash
cd apps/desktop
npm install
npm run build                                        # vite + tsc
npx cross-env NODE_OPTIONS=--max-old-space-size=16384 electron-builder --linux dir  # unpacked only
```
Output: `release/linux-unpacked/Hermes`. Không cần .deb cho local usage.

**Pitfall:** Community fork (fathah) có .deb/.AppImage pre-built → cài nhanh hơn. Official không có pre-built Linux packages — chỉ build-from-source hoặc macOS/Windows installer.

## Build from Source (Manual Rebuild)

Sau khi `git pull origin main`, rebuild desktop:

```bash
cd ~/.hermes/hermes-agent/apps/desktop
npm install                              # 1. Install deps
npm run build                            # 2. Build frontend (vite + tsc)
npx cross-env NODE_OPTIONS=--max-old-space-size=16384 \
  electron-builder --linux dir           # 3. Package Electron (dir mode ONLY)
```

**Pitfall:** `npm run dist:linux` FAILS — electron-builder yêu cầu `homepage` trong package.json metadata cho .deb/.rpm. Luôn dùng `--linux dir` (directory output).

**Pitfall:** Sau mỗi rebuild, `chrome-sandbox` mất SUID bit (owner reverted to user). PHẢI reset:
```bash
sudo chown root ~/.hermes/hermes-agent/apps/desktop/release/linux-unpacked/chrome-sandbox
sudo chmod 4755 ~/.hermes/hermes-agent/apps/desktop/release/linux-unpacked/chrome-sandbox
```

**Pitfall:** Stale .AppImage từ build cũ nằm trong `release/`. Xóa sau mỗi rebuild: `rm -f release/*.AppImage`

**Verification:** Check `resources/install-stamp.json` — phải có `commit` matching HEAD, `branch: main`.

## Simulation Framework (27 scenarios)

Verify desktop sau upgrade/rebuild — chạy 27 scenarios:

| Category | Scenarios |
|----------|-----------|
| Binary | exists, executable, size (~193MB) |
| Deps | chrome-sandbox SUID (4755 root), 10 required files |
| Config | shared config.yaml, electron main.cjs, app.asar |
| Build | vite assets (60+), TS compiled, fresh build (<1h) |
| Security | react-router ≥7.17.0 (GHSA-8x6r-g9mw-2r78), no orphan files |
| Features | profiles, OAuth remote, gateway sockets, drag sessions, onboarding skip, thinking block fix, WS probe, multi-profile |
| Infra | desktop entry, native deps, install stamp, no node_modules in unpacked |

Chi tiết script: `references/desktop-simulation.md`

## Community Fork (fathah/hermes-desktop) — Hermes One

Repo: https://github.com/fathah/hermes-desktop
Version mới nhất: v0.7.0 (23/06/2026)
**Rebranded:** "Hermes Desktop" → "Hermes One" (từ v0.6.2+)

### Install (Ubuntu/Debian x86_64)

```bash
# Download .deb (latest)
wget "https://github.com/fathah/hermes-desktop/releases/download/v0.7.0/hermes-desktop_0.7.0_amd64.deb" -O /tmp/hermes-desktop.deb

# Cài (upgrade từ version cũ)
sudo dpkg -i /tmp/hermes-desktop.deb

# Fix sandbox permission (bắt buộc)
sudo chown root "/opt/Hermes One/chrome-sandbox"
sudo chmod 4755 "/opt/Hermes One/chrome-sandbox"
```

**Pitfall:** Path đổi từ `/opt/Hermes Agent/` → `/opt/Hermes One/` (từ v0.6.2+). Desktop entry, alias cũ cần update.

### Features mới (v0.6.2 → v0.6.35)

| Version | Features |
|---------|----------|
| v0.6.2 | Slash commands (/), Profile switcher, Collapsible code blocks, Hebrew RTL, Model picker fix (session-scoped) |
| v0.6.32 | White screen fix, Main-process refactor, CSP alignment, GPU fallback, Remote dashboard, Session model override |
| v0.6.33 | GPU fallback fix, Profile mismatch bug fix, Desktop update controls, Notification sound |
| v0.6.34 | Kanban board restructure, Backend analytics, Sidebar + Chat actions |
| v0.6.35 | Latest stable |
| v0.7.0 | Current release (23/06/2026) |

## Chạy

```bash
# Community (Hermes One) — FULL GPU disable (BẮT BUỘC):
DISPLAY=:0 "/opt/Hermes One/hermes-desktop" --no-sandbox --disable-gpu --disable-gpu-compositing --disable-software-rasterizer --ozone-platform=x11
```

**⚠️ CRITICAL FLAGS:**
- `--ozone-platform=x11` — Wayland backend tạo process nhưng KHÔNG hiện window
- `--disable-gpu` — tránh GPU errors
- `--disable-gpu-compositing` — tránh WebGL crash (gles2_cmd_decoder_passthrough.cc error)
- `--disable-software-rasterizer` — tránh software fallback crash

**Pitfall:** Chỉ `--disable-gpu` KHÔNG đủ. Hermes One vẫn crash với WebGL errors nếu thiếu `--disable-gpu-compositing`. Phải dùng ĐẦY ĐỦ 3 flags: `--disable-gpu --disable-gpu-compositing --disable-software-rasterizer`.

**Pitfall (2026-06-24):** Trên Wayland + NVIDIA hybrid (Ubuntu 26.04), 3 flags trên có thể VẪN crash với `Error creating WebGL context`. Thêm `--enable-unsafe-swiftshader --use-gl=swiftshader` để force software WebGL. ĐÃ VERIFY trên Acer Nitro AN515-58 (RTX 3050 Mobile).

**Pitfall (2026-06-24):** Nous Desktop (official) có thể crash silent trên Wayland — process chạy nhưng window không hiện. Thêm `--enable-unsafe-swiftshader` nếu window không hiện. Verify: `wmctrl -l | grep -i hermes` phải thấy window title.

## Alias & Desktop Entry (Community — Hermes One)

```bash
# Alias
echo 'alias hermes-one="~/.hermes/scripts/hermes-one-launcher.sh &"' >> ~/.bashrc

# Desktop entry (system-wide)
sudo tee /usr/share/applications/hermes-desktop.desktop << 'EOF'
[Desktop Entry]
Name=Hermes One
Exec=/opt/Hermes One/hermes-desktop --no-sandbox --disable-gpu --disable-gpu-compositing --disable-software-rasterizer --ozone-platform=x11 %U
Terminal=false
Type=Application
Icon=hermes-desktop
StartupWMClass=Hermes One
Comment=Hermes One - AI Agent Desktop
Categories=Utility;
EOF
```

## Auxiliary Vision Setup

Desktop Settings → Model → Auxiliary Models → Vision.
See `references/vision-api-setup.md` for full provider comparison, Gemini API quirks,
and workaround for the vision_analyze routing bug.

## Releases

| Platform | File |
|:---|:---|
| Linux x86_64 .deb | `hermes-desktop_X.X.X_amd64.deb` |
| Linux AppImage | `hermes-desktop-X.X.X.AppImage` |
| Windows setup | `hermes-desktop-X.X.X-setup.exe` |
| macOS arm64 | `hermes-desktop-X.X.X-arm64-mac.zip` |

## Verification

```bash
# Check GitHub CLI
which gh 2>/dev/null && gh auth status 2>&1 | head -3 && echo "✅ GitHub CLI: OK" || echo "❌ GitHub CLI: need setup"
```
## Post-Install Setup (Settings UI)

Sau khi cài xong, vào **Settings (bánh răng ⚙️)** trong Desktop để cấu hình:

| Section | Cài gì | Ghi chú |
|---------|--------|---------|
| **Model** | Provider, model, API key | Shared với CLI — đổi ở Desktop = đổi ở CLI |
| **Voice / TTS** | Text-to-speech provider + voice | Default: `edge` (en-US-AriaNeural). Muốn tiếng Việt → đổi voice hoặc dùng OpenAI TTS |
| **STT** | Speech-to-text provider | Default: `local` (Whisper base). Cloud nhanh hơn nhưng tốn token |
| **Display** | Theme, skin, personality, language | `language: vi` cho tiếng Việt |
| **Sandbox** | Backend (Local/Docker/SSH/Singularity/Modal) | Default: Local. Docker cách ly tốt hơn |
| **MCP** | MCP servers | Shared với config.yaml — thấy ở Settings UI |
| **Browser** | Engine, timeout, session recording | Default: auto engine |
| **Memory** | Provider, char limits | Default: holographic |

**Shared Session**: Desktop ↔ CLI ↔ Gateway dùng chung agent core. Conversation history, skills, memory đều sync. Đổi config ở Desktop = đổi ở CLI (cùng `~/.hermes/config.yaml`).

**Voice tiếng Việt**: Hiện TTS default là `edge` (en-US-AriaNeural) — tiếng Anh. Để có tiếng Việt:
- Option 1: Đổi edge voice → `vi-VN-HoaiMyNeural` hoặc `vi-VN-NamMinhNeural`
- Option 2: Dùng OpenAI TTS (cần OPENAI_API_KEY)
- Config: `tts.edge.voice` hoặc `tts.provider`

Chi tiết: `references/desktop-settings-guide.md`

## Auxiliary Models (Settings > Model)

Desktop có mục **Auxiliary Models** cho phép set model riêng cho từng task type:
- **Vision** — phân tích ảnh (cần model multimodal)
- **Web extract** — tóm tắt web page
- **Compression** — nén context
- **Session search** — tìm session cũ
- **Skills hub** — skill discovery
- **Approval** — quyết định approve/deny
- **MCP** — MCP tool routing

Mặc định tất cả = `auto`. Có thể override từng cái bằng nút "Change" → chọn model → "Apply".

**Lưu ý:** Nếu dùng model text-only (như MiMo), **Vision PHẢI set thủ công** sang model có vision (như `cx/gpt-5.5` trên 9Router). `auto` sẽ thử dùng model chính → fail nếu model chính không có vision.

**9Router vision-capable models** (tính 06/2026):
| Model | Vision | Ghi chú |
|-------|--------|---------|
| `cx/gpt-5.5` | ✅ | Test OK, base64 image input |
| `xmtp/mimo-v2-omni` | ❓ | "Omni" nhưng trả 401 |

Chi tiết workaround + code mẫu: `references/vision-workaround.md`

## Auxiliary Models (Vision, Web extract, etc.)

Desktop Settings > Model > Auxiliary Models. 7 tasks: Vision, Web extract, Compression, Session search, Skills hub, Approval, MCP.

**Set via CLI (nhanh hơn UI):**
```bash
hermes model  # interactive menu → "Configure auxiliary models"
```

**Set via config.yaml:**
```yaml
auxiliary:
  vision:
    provider: custom          # hoặc openrouter, google
    model: cx/gpt-5.5         # model có vision capability
    base_url: http://127.0.0.1:20128/v1
    api_key: ''
    timeout: 120
```

**Vision model rankings (MMMU benchmark, 2026):**
- cx/gpt-5.5 (9Router): 83% — FREE, đã có sẵn
- Gemini 3 Flash: 83% — FREE (Google API, reduced quota)
- Gemini 2.5 Flash: 75% — FREE (1,500 req/ngày)
- Qwen2.5-VL-72B (OpenRouter:free): 70% — FREE
- GPT-4o (OpenAI): 70% — ~$0.003/image

**Gemini API setup:**
1. Get key: https://aistudio.google.com/apikey (bắt đầu bằng AIza...)
2. Add to ~/.hermes/.env: `GEMINI_API_KEY=AIza...`
3. Hermes tự detect Gemini provider

**Pitfall:** GEMINI_API_KEY phải bắt đầu bằng `AIza`. Key format `AQ.xxx` là invalid/expired.

## GPU Crash Fix

Hermes One (community) bị crash do WebGL/GPU errors. Fix bằng flags disable GPU hoàn toàn:

```bash
"/opt/Hermes One/hermes-desktop" --no-sandbox \
  --disable-gpu \
  --disable-gpu-compositing \
  --disable-software-rasterizer \
  --ozone-platform=x11
```

Lỗi cụ thể:
- `Automatic fallback to software WebGL has been deprecated` → crash
- `GL Driver Message: GPU stall due to ReadPixels` → crash
- Chỉ `--disable-gpu` KHÔNG đủ, cần thêm `--disable-gpu-compositing` + `--disable-software-rasterizer`

**Verify:** Process chạy >30s mà KHÔNG crash = OK.

## Memory Limits Config

Giới hạn memory hiển thị trong Desktop Settings. Muốn tăng:

```yaml
# ~/.hermes/config.yaml → section memory:
memory:
  memory_char_limit: 50000    # default: 12000
  user_char_limit: 10000      # default: 4000
```

**Pitfall:** Phải restart Hermes Agent SAU KHI đổi config. Desktop tự detect config mới khi restart.

**Verify:** Desktop Settings → Agent Memory → hiển thị limit mới.

## Running TWO Desktops Simultaneously

Chạy CẢ Official (Nous) + Community (fathah) cùng lúc bằng cách dùng **different user-data-dir**:

```bash
# Instance 1: Fathah (Hermes One) — user-data-dir default: ~/.config/hermes-desktop
"/opt/Hermes One/hermes-desktop" --no-sandbox --disable-gpu --disable-gpu-compositing --disable-software-rasterizer --ozone-platform=x11

# Instance 2: Official Nous — user-data-dir khác: ~/.config/hermes-desktop-nous
cd ~/.hermes/hermes-agent/apps/desktop
node_modules/.bin/electron . --no-sandbox --disable-gpu --user-data-dir=/home/$USER/.config/hermes-desktop-nous
```

**Pitfall:** Cả 2 đều kết nối Hermes API trên port 8642 → chỉ 1 agent backend. Không conflict vì dùng cùng Hermes daemon, nhưng conversations chia sẻ qua cùng `~/.hermes/` data.

**Window titles:**
- Fathah: `"Hermes One"` (wmctrl title)
- Nous: `"Hermes"` (wmctrl title)

**Verify:** `wmctrl -l | grep -i hermes` → thấy 2 windows riêng biệt.

**Pitfall:** Nous desktop có thể crash silently trên Wayland nếu thiếu `--enable-unsafe-swiftshader`. Thêm flag này nếu window không hiện.

## Visual Agent Alternatives (Pixel Art & 3D)

Ngoài Hermes Desktop, còn các UI khác cho AI agents. Chi tiết:
- `references/claw3d-hermes-integration.md` — Claw3D setup + Hermes adapter
- `references/pixel-agents-bridge.md` — Hermes × Pixel Agents bridge
- `references/dual-desktop-setup.md` — Chạy cả 2 desktop cùng lúc

Ngoài Hermes Desktop, còn các UI khác cho AI agents:

| Project | Stars | Hermes | Visual | Type |
|---------|-------|--------|--------|------|
| pixel-agents | 8,323 | Bridge | Pixel Art | VS Code ext |
| Claw3D | 1,988 | Adapter | 3D | Web |
| agent-monitor | 55 | ❌ | Pixel Art | Web |

### pixel-agents + hermes-agent-pixel bridge

[hermes-agent-pixel](https://github.com/aiunlocked1412/hermes-agent-pixel) kết nối Hermes với Pixel Agents UI:

```
Hermes (pixel_observer plugin) → HTTP POST → Pixel Agents server → WebSocket → office UI
```

- Mỗi Hermes session = 1 pixel art character
- Subagents = teammates (nhân vật riêng)
- Chạy CÙNG với Claude Code trong 1 office
- Không cần sửa Hermes core (plugin-based)

**Pitfall:** Pixel Agents là VS Code extension — cần VS Code để chạy. Không standalone.

### Claw3D (3D Office)

Claw3D có **official Hermes adapter** (`server/hermes-gateway-adapter.js`):
- Port: 18790 (tránh conflict với Hermes API 8642)
- Config: `HERMES_API_URL=http://localhost:8642`
- Test: WebSocket connect → hello-ok → chat.send → streaming response
- Features: 30 methods (agents, sessions, chat, cron, config, approvals)

**Pitfall:** Claw3D là Next.js app (npm install + npm run dev). Nặng ~1.2GB. Chỉ nên cài nếu thực sự cần 3D visualization.

## Official vs Community Decision

| Criteria | Official (Nous) | Community (fathah) |
|----------|----------------|-------------------|
| Stability | ✅ Stable | ❌ 338 open issues |
| Shared sessions | ✅ Desktop↔CLI↔Gateway | ❌ Không |
| 3D Office | ❌ Không | ✅ Có |
| Token Wallet | ❌ Không | ✅ Có |
| GPU crash | ✅ Không | ❌ WebGL crash |
| Wayland | ⚠️ Same issue | ⚠️ Same issue |
| Updates | ✅ Auto via hermes-agent | ❌ Manual .deb |

**Recommendation:** Official cho production (stable). Community cho experimentation (features).

## Rebuild Official Desktop

Sau khi xóa official build, rebuild từ source:

```bash
cd ~/.hermes/hermes-agent
git checkout main && git pull origin main
cd apps/desktop
npm install
npm run build
npx cross-env NODE_OPTIONS=--max-old-space-size=16384 electron-builder --linux dir

# Fix SUID (BẮT BUỘC)
sudo chown root release/linux-unpacked/chrome-sandbox
sudo chmod 4755 release/linux-unpacked/chrome-sandbox
```

Output: `release/linux-unpacked/Hermes` (194MB)
Version check: `cat release/linux-unpacked/resources/install-stamp.json`

## Pitfalls
- **Wayland window invisible** — Hermes One chạy với `--ozone-platform=wayland` tạo process nhưng KHÔNG hiện window trên X11 (wmctrl/xwininfo không thấy). Fix LUÔN: `--ozone-platform=x11`. ĐÃ VERIFY 2026-06-23 trên Ubuntu 26.04 + Wayland + NVIDIA hybrid.
- **GPU crash (WebGL)** — Hermes One crash với `gles2_cmd_decoder_passthrough.cc` error và `GPU stall due to ReadPixels`. Chỉ `--disable-gpu` KHÔNG đủ. Fix: `--disable-gpu --disable-gpu-compositing --disable-software-rasterizer`. ĐÃ VERIFY 2026-06-23.
- **Multiple installations conflict**
- **Desktop entry conflict** — System entry `/usr/share/applications/hermes-desktop.desktop` + User entry `~/.local/share/applications/hermes-desktop.desktop`. Remove user entry nếu dùng community: `rm ~/.local/share/applications/hermes-desktop.desktop`.
- **Alias cũ** — `.bashrc` có alias `hermes-desktop` trỏ official. Update thành `hermes-one` trỏ community với `--ozone-platform=x11`.
- **Wayland window invisible** — Hermes One chạy với `--ozone-platform=wayland` tạo process nhưng KHÔNG hiện window trên X11. Fix: dùng `--ozone-platform=x11`. Command: `"/opt/Hermes One/hermes-desktop" --no-sandbox --disable-gpu --ozone-platform=x11`
- **`--linux deb/rpm` build fails** — electron-builder lỗi `Please specify project homepage` khi build .deb/.AppImage. Fix: dùng `--linux dir` thay vì `--linux deb`. Command: `npm run build && npx cross-env NODE_OPTIONS=--max-old-space-size=16384 electron-builder --linux dir`. Output ở `release/linux-unpacked/`.
- **chrome-sandbox SUID reset mỗi lần rebuild** — `electron-builder --linux dir` xóa và tạo lại `release/linux-unpacked/` → mất SUID bit. Phải chạy lại `sudo chown root chrome-sandbox && sudo chmod 4755 chrome-sandbox` SAU MỖI LẦN BUILD.
- **react-router-dom in monorepo** — desktop package dùng npm workspace hoisting. `react-router-dom` nằm ở root `node_modules/`, KHÔNG phải `apps/desktop/node_modules/`. Security patches (như GHSA-8x6r-g9mw-2r78) cần check root `node_modules/react-router-dom/package.json`.
- **install-stamp.json** — file ở `release/linux-unpacked/resources/install-stamp.json` chứa commit hash, branch, builtAt. Dùng để verify build freshness.
- **vision_analyze routing bug** — `vision_analyze` tool may ignore `auxiliary.vision` config and use wrong provider (e.g. "kiro" instead of configured custom/gemini). Workaround: call Gemini native API directly via Python (`generateContent` endpoint with `?key=` param). Hermes auxiliary routing code (`resolve_vision_provider_client()`) has issues with custom providers. See `references/vision-api-setup.md`.
- **Gemini key format** — Keys starting with `AQ.` work with native Gemini API (`/v1beta/models/{model}:generateContent?key=KEY`) but NOT with OpenAI-compatible endpoint (`/v1beta/openai/chat/completions`). Standard Google API keys start with `AIza...`. Native endpoint uses `?key=` query param or `x-goog-api-key` header, NOT `Authorization: Bearer`.
- **Gemini free tier** — Gemini 2.5 Flash available free (1,500 req/day). Gemini 3 Flash NOT on free tier (404). Pro models removed from free tier (Apr 2026).
- **electron-builder .deb fails** — `npm run dist:linux` (builds .deb + AppImage + rpm) fails with `Please specify project homepage` error. Workaround: use `--linux dir` instead (directory-only output, no packaging). Command: `cd apps/desktop && npm run build && npx cross-env NODE_OPTIONS=--max-old-space-size=16384 electron-builder --linux dir`. Output goes to `release/linux-unpacked/`. The unpacked directory IS the runnable app — no .deb needed.
- **Rebuild from source** — Official desktop has no pre-built Linux packages. Must build from source. Steps: (1) `cd ~/.hermes/hermes-agent`, (2) `git pull origin main`, (3) `cd apps/desktop`, (4) `npm install`, (5) `npm run build`, (6) `npx cross-env NODE_OPTIONS=--max-old-space-size=16384 electron-builder --linux dir`. Requires Node.js >= 22. Build time: ~2 minutes.
- **Stale AppImage cleanup** — After failed .deb/AppImage builds, stale artifacts may remain in `release/`. Check for unexpected files: `ls release/ | grep -v "linux-unpacked\|builder-debug.yml"`. Remove stale ones: `rm release/*.AppImage release/*.deb release/*.rpm`.
- **VA-API error** `vaInitialize failed` → không ảnh hưởng, chỉ là GPU acceleration warning — app vẫn chạy
- **CSP/PostHog errors** → telemetry bị block, bình thường
- **Path change v0.6.2+** — `/opt/Hermes Agent/` → `/opt/Hermes One/`. Desktop entry, alias, skill cần update.
- **Desktop entry fix** → thêm `--no-sandbox`: `sudo sed -i 's|Exec=.*hermes-desktop.*%U|& --no-sandbox|' /usr/share/applications/hermes-desktop.desktop`
- **Alias tiện dụng** → `echo 'alias hermes-one="DISPLAY=:0 WAYLAND_DISPLAY=wayland-0 \"/opt/Hermes One/hermes-desktop\" --no-sandbox &"' >> ~/.bashrc`
- Binary path có space: `/opt/Hermes Agent/hermes-desktop` — luôn quote
- Cần `--no-sandbox` flag trên Linux không có sandbox setup
- Lỗi CSP/PostHog analytics bị block — bình thường, không ảnh hưởng app
- Lỗi `vaInitialize failed` — VA-API không có, không ảnh hưởng app
- Cần display server (X11/Wayland) — không chạy headless
- Kiểm tra display: `echo $DISPLAY $WAYLAND_DISPLAY`




## Examples

```bash
# Trigger: skill_view(name='hermes-desktop')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Auto-Launcher Script

Tạo script tự detect Wayland/X11, apply GPU disable, và launch:

```bash
~/.hermes/scripts/hermes-one-launcher.sh
```

Script pattern:
- Detect XDG_SESSION_TYPE → Wayland dùng X11 backend
- LUÔN disable GPU (--disable-gpu --disable-gpu-compositing --disable-software-rasterizer)
- Kill instances cũ trước khi launch
- Dùng `exec` để replace shell process

**Pitfall:** Chỉ `--disable-gpu` KHÔNG đủ cho Hermes One. Cần cả 3 flags GPU.
- **Disable GPU hoàn toàn** (tránh WebGL crash)

```bash
#!/bin/bash
# Hermes One Launcher
ps aux | grep hermes-desktop | grep -v grep | awk '{print $2}' | xargs kill 2>/dev/null
sleep 1
if [ "$XDG_SESSION_TYPE" = "wayland" ]; then
    export DISPLAY=:0
    export WAYLAND_DISPLAY=""
    OZONE="--ozone-platform=x11"
fi
exec "/opt/Hermes One/hermes-desktop" \
    --no-sandbox --disable-gpu --disable-gpu-compositing \
    --disable-software-rasterizer $OZONE "$@"
```

## Community Stats (23/06/2026)

- Stars: 12,625
- Forks: 1,441
- Open issues: 338
- Contributors: 10+ (fathah: 665 commits, pmos69: 187)
- Language: TypeScript (3.6MB), CSS (247KB)
- Latest: v0.7.0 (Token Wallet, Sidebar Animation)

## Known Issues (Open)

| Issue | Description | Status |
|-------|-------------|--------|
| #764 | 3D Office tab UI lag | Investigating |
| #760 | /api/model/options timeout (1s vs 33s) | Investigating |
| #757 | Message text truncation in streaming | Investigating |
| #753 | Virtual scrolling jump | Investigating |

## Open PRs

| PR | Description |
|----|-------------|
| #763 | Graphnosis provider UI, MCP install surfaces |
| #762 | recall-sqlite memory provider |
| #759 | SSH remote launcher hooks |
| #755 | Active profile avatar fix |
| #739 | Box-drawing code block rendering |
## Cross-References
## Cross-References

- systematic-debugging
- orchestration
- agent-harness-construction
- **hermes-registry** — community skill/MCP/agent catalog. Chi tiết: `references/hermes-registry-integration.md`

## When to Use

- Task matches description/tags
- User explicitly requests
- No better-fit skill available

## When NOT to Use

- Simpler direct tool call suffices
- More specific skill exists

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

