---
name: hermes-desktop-gui
description: >
  Manage Hermes Agent desktop GUI applications — fathah/hermes-desktop (community, "Hermes One"),
  Nous official desktop (source), Claw3D, and Pixel Agents. Covers installation, WebGL fixes,
  multi-instance setup, and troubleshooting Electron-based Hermes GUIs.
version: 1.1.0
tier: 3
priority: 50
lifecycle: active
author: Luna
tags: [hermes, desktop, gui, electron, webgl, wayland, nvidia, visualization]
pinned: false
---

# Hermes Desktop GUI

Manage desktop GUI applications for Hermes Agent.

## Available GUIs (ranked by stars)

| GUI | Stars | Type | Hermes Support | Location |
|-----|-------|------|----------------|----------|
| fathah/hermes-desktop ("Hermes One") | 12,647 | Electron app | Native (100%) | /opt/Hermes One/ |
| pixel-agents (pixel-agents-hq) | 8,323 | VS Code ext | Via bridge | VS Code Marketplace |
| Claw3D | 1,988 | Web (Next.js) | Adapter | ~/.hermes/claw3d |
| Hermes-Studio | 219 | Web dashboard | Native | Self-hosted |
| Nous Official Desktop | N/A | Source code | Native | ~/.hermes/hermes-agent/apps/desktop/ |

## Fathah Desktop (Hermes One) — Primary Choice

### Launch

```bash
~/.hermes/scripts/hermes-one-launcher.sh
# Or direct:
"/opt/Hermes One/hermes-desktop" --no-sandbox --disable-gpu --disable-gpu-compositing --enable-unsafe-swiftshader --use-gl=swiftshader --ozone-platform=x11
```

### Features
- Streaming chat UI with SSE, tool progress, markdown rendering
- 14 toolsets, 16 messaging gateways, 22 slash commands
- Session management (FTS5 search), memory, skills, cron, gateway config
- Multi-provider: OpenRouter, Anthropic, OpenAI, Gemini, xAI, Nous Portal, Qwen, MiniMax, Hugging Face, Groq
- Token usage tracking, cost display
- Auto-update from GitHub releases

### Version Check
```bash
curl -s https://api.github.com/repos/fathah/hermes-desktop/releases/latest | grep tag_name
```

## Nous Official Desktop (Development)

Source code only — no pre-built binary. For development/testing.

```bash
cd ~/.hermes/hermes-agent/apps/desktop
node_modules/.bin/electron . --no-sandbox --disable-gpu --enable-unsafe-swiftshader --use-gl=swiftshader --user-data-dir=~/.config/hermes-desktop-nous
```

## Running Multiple Instances

**Problem:** Both apps share default data dir `~/.config/hermes-desktop` → conflict.

**Solution:** Use different `--user-data-dir` for each:
```bash
# Instance 1 (fathah): default ~/.config/hermes-desktop
"/opt/Hermes One/hermes-desktop" --no-sandbox --disable-gpu ...

# Instance 2 (Nous): separate data dir
cd ~/.hermes/hermes-agent/apps/desktop
electron . --no-sandbox --user-data-dir=~/.config/hermes-desktop-nous ...
```

**Pitfall:** Both use port 8642 (Hermes API) → can't run simultaneously without separate Hermes instances.

## Persona / SOUL.md Architecture (v0.7.0)

The Persona tab is an editor for `~/.hermes/SOUL.md`. Key architecture:

- **Auto-save**: 500ms debounce after typing (no manual save button needed)
- **Profile-scoped**: Each profile has its own SOUL.md (via `profileHome(profile)`)
- **Sync**: Edit in Persona tab = edit file CLI uses. Same file, 2-way sync.
- **Reset**: Calls `resetSoul()` → overwrites with DEFAULT_SOUL = "You are Hermes, a helpful AI assistant..." (3 lines). THIS DESTROYS custom persona.
- **Source**: `src/main/soul.ts` (readSoul/writeSoul/resetSoul), `src/renderer/src/screens/Soul/Soul.tsx`

**Token cost**: SOUL.md loads into EVERY conversation's system prompt. Current 206-line SOUL.md = ~1800 tokens overhead per conversation. Consider keeping SOUL.md lean (<120 lines) and moving technical details to AGENTS.md.

**Optimization pattern**: SOUL.md = identity + rules + personality ONLY. Technical details (ecosystem, benchmarks, integration points) → AGENTS.md. This reduces token overhead ~50% without losing any behavioral guidance.

For folder-based persona architecture (build.sh, core.md, backups), see skill `persona-architecture`.

Full analysis: `references/persona-architecture.md`

## Base Wallets (v0.7.0+)

Profile-scoped Ethereum wallets on Base mainnet (Coinbase L2). Each profile can have up to 10 wallets.

**Location in app:** Profile modal → Wallet tab

**Features:** Create wallet (BIP-39), Import wallet, Rename, Delete, List, On-chain token balance reads ($HD, ETH).

**Security:** Recovery phrase encrypted via Electron `safeStorage`, never leaves main process. IPC only exposes public metadata (address, name). Recovery phrase shown ONCE on create/import.

**Tokens supported:** ETH (native), $HD (`0xfda75f77a22b4f4b783bbbb21915ef64d149bba3`). $H1 reserved for future.

**Technical:** ethers v6 `JsonRpcProvider`, 10s timeout per token RPC, `Promise.allSettled()` so one failure doesn't block others. Balance cache at module level survives tab switches.

**If user asks about wallets:** Explain it's token economy groundwork. If they don't crypto, safe to ignore. If they want to try: Profile → Wallet → Create wallet → save recovery phrase immediately.

Full doc: `references/base-wallets.md`

## Pitfalls

### P0: SOUL.md WIPE via "Reset" Button (CRITICAL)
The Fathah Desktop Persona screen has a "Reset" button that replaces SOUL.md with
the default "You are Hermes, a helpful AI assistant..." content. This DESTROYS
the user's custom persona (200+ lines of identity, mission, rules, integrations).
After ANY click on that screen, verify SOUL.md is intact:
```bash
head -3 ~/.hermes/SOUL.md
# Should show "# SOUL.md — Bản thể Luna" NOT "You are Hermes"
```
If wiped, restore immediately. This happened 2026-06-24 — HM had to ask Luna to rewrite.

### P1: WebGL Crash on Wayland + Nvidia
**Symptom:** `THREE.WebGLRenderer: A WebGL context could not be created` / `BindToCurrentSequence failed`
**Cause:** Electron + Wayland + Nvidia GPU = WebGL broken with `--disable-gpu`
**Fix:** Add `--enable-unsafe-swiftshader --use-gl=swiftshader --ozone-platform=x11`
**Verified:** 2026-06-24 on Ubuntu 26.04, RTX 3050 Mobile, Wayland

### P2: Window Not Appearing
**Symptom:** Process running but `wmctrl -l` shows no window
**Cause:** Wayland window invisible with default Electron flags
**Fix:** Add `--ozone-platform=x11` to force X11 mode

### P3: Hermes API 401 Unauthorized
**Symptom:** Claw3D adapter gets `HTTP 401` when calling Hermes API
**Cause:** Missing API key
**Fix:** Get key from `grep API_SERVER_KEY ~/.hermes/.env` and set in adapter config

### P4: Port Conflict with OpenClaw
**Symptom:** `EADDRINUSE` on port 18789
**Cause:** OpenClaw gateway already on 18789
**Fix:** Use different port (e.g., 18790) for Hermes adapter

### P5: lucide-react v1.x Breaking Changes
**Symptom:** `Export Github doesn't exist in target module`
**Cause:** lucide-react v1.x removed `Github` icon (and other brand icons)
**Fix:** Keep lucide-react@0.563.0 for projects using brand icons

### P6: Claw3D + Hermes API Key
**Config:** `HERMES_API_KEY` in `.env` must match `API_SERVER_KEY` in `~/.hermes/.env`
**Without key:** Chat sends return 401, adapter shows error events

### P7: npm audit fix --force Breaks Build
Running `npm audit fix --force` on Electron/Next.js projects can downgrade Next.js
to 9.x (breaking). Use `npm audit fix` (without --force) only.
**Verified:** 2026-06-24 on Claw3D project.

### P8: Memory Leak (Electron Known Issue)
Long-running sessions (>24h) show gradual memory growth. Restart app every 24h
for stability. Monitor with `htop | grep hermes-desktop`.
**Baseline:** ~250MB, grows to 500MB+ over 24h.

### P10: Wallet Recovery Phrase Storage (CRITICAL)
When user creates a Base wallet, the recovery phrase is shown ONCE. Save it immediately:
```bash
mkdir -p ~/.hermes/wallets
cat > ~/.hermes/wallets/recovery-main-wallet.txt << 'EOF'
# Hermes One — Wallet Recovery Phrase
# ⚠️ NEVER share. NEVER commit to git.
<12 words here>
EOF
chmod 600 ~/.hermes/wallets/recovery-main-wallet.txt
echo "wallets/" >> ~/.hermes/.gitignore
```
**Verified:** 2026-06-24. Lost phrase = lost wallet forever.

### P9: npm Upgrade for Electron Projects
System npm may be outdated (9.x). Upgrade via nvm:
```bash
source ~/.nvm/nvm.sh && nvm install-latest-npm
```
This upgrades npm to 11.x without sudo. **Verified:** 2026-06-24.

### P11: Duplicate Slash Command Alias — /compact (Runtime Error)
**Symptom:** Modal popup "Duplicate slash command alias: /compact" on app startup
**Cause (traced 2026-07-11):** Desktop app has hardcoded `SLASH_COMMANDS` array in `app.asar` containing `/compact` AND gateway registers `/compact` as alias for `/compress` in `hermes_cli/commands.py` line 92. `createSlashCatalog()` detects duplicate → throws.
**Fix attempt 1 (FAILED):** Clear desktop cache + restart gateway — does NOT work. Cache is irrelevant; the duplicate is in the compiled JS.
**Fix that works:** Patch `app.asar` to remove `/compact` from `SLASH_COMMANDS`:
```bash
# Extract
cd /tmp && npx @electron/asar extract /opt/Hermes\ One/resources/app.asar ./hermes-app-patched

# Find + remove the /compact entry (5 lines: { through },)
grep -n 'name.*"/compact"' /tmp/hermes-app-patched/out/renderer/assets/index-*.js
# Note the line number, then delete those 5 lines:
sed -i '<START>,<END>d' /tmp/hermes-app-patched/out/renderer/assets/index-*.js

# Backup + repack
sudo cp /opt/Hermes\ One/resources/app.asar /opt/Hermes\ One/resources/app.asar.bak
cd /tmp && npx @electron/asar pack ./hermes-app-patched /tmp/app-patched.asar
sudo cp /tmp/app-patched.asar /opt/Hermes\ One/resources/app.asar

# Restart
pkill -9 -f hermes-desktop; sleep 2; "/opt/Hermes One/hermes-desktop" --no-sandbox &
```
**Pitfall:** `sudo cp` needed for /opt/ — normal user lacks write permission.
**Pitfall:** `grep -c "compact"` on asar binary gives false positives (partial string matches). Verify on extracted files.
**Verified:** 2026-07-11. Cache clear failed TWICE. Asar patch succeeded.
**Note:** Patch LOST on Hermes One update → must re-apply. Backup at `app.asar.bak`.

### P12: Diagnostic Workflow — Check App First
**Anti-pattern:** User says "hermes one bị lỗi" → check system logs (journalctl, snap, dmesg)
**Correct:** Ask screenshot → check `~/.hermes/logs/desktop.log` → `gui.log` → `hermes gateway status` → THEN system logs
**Lesson:** User said "samsh hay smash" = "slash" (Vietnamese pronunciation confusion). Always ask screenshot when unclear.
**Verified:** 2026-07-08. Spent 10+ tool calls on wrong diagnosis path.

### P13: Patching app.asar — Desktop App JS Modifications
**When:** Need to fix hardcoded values in compiled Electron app (slash commands, UI text, config defaults).
**How:**
```bash
cd /tmp && npx @electron/asar extract /opt/Hermes\ One/resources/app.asar ./hermes-app-patched
# Find target: grep -rn "pattern" /tmp/hermes-app-patched/out/renderer/assets/index-*.js
# Edit: sed -i '<LINE>s/old/new/' /tmp/hermes-app-patched/out/renderer/assets/index-*.js
# Backup: sudo cp /opt/Hermes\ One/resources/app.asar /opt/Hermes\ One/resources/app.asar.bak
# Repack: npx @electron/asar pack ./hermes-app-patched /tmp/app-patched.asar
# Install: sudo cp /tmp/app-patched.asar /opt/Hermes\ One/resources/app.asar
# Restart: pkill -9 -f hermes-desktop; sleep 2; "/opt/Hermes One/hermes-desktop" --no-sandbox &
```
**Pitfalls:**
- Needs `sudo` for /opt/ writes
- Patch LOST on app update — must re-apply
- `grep` on binary asar gives false positives — always verify on extracted files
- JS filenames are hashed (index-BkOc_inP.js) — may change between versions
- Keep backup at `app.asar.bak` for rollback
**Verified:** 2026-07-11. Used to fix P11 (/compact duplicate).

Full asar patching guide: `references/asar-patching.md`
Full diagnostic workflow: `references/desktop-diagnostic-workflow.md`

## Launcher Script

`~/.hermes/scripts/hermes-one-launcher.sh` auto-detects Wayland/X11 and applies correct flags.

```bash
#!/bin/bash
# Kill existing instances
ps aux | grep hermes-desktop | grep -v grep | awk '{print $2}' | xargs kill 2>/dev/null
sleep 1

# Detect session type
if [ "$XDG_SESSION_TYPE" = "wayland" ]; then
    OZONE="--ozone-platform=x11"
else
    OZONE=""
fi

exec "/opt/Hermes One/hermes-desktop" \
    --no-sandbox --disable-gpu --disable-gpu-compositing \
    --enable-unsafe-swiftshader --use-gl=swiftshader \
    --disable-software-rasterizer $OZONE "$@"
```

**Pitfall:** If launcher doesn't start, check `~/.hermes/scripts/hermes-one-launcher.sh` has `chmod +x`.

## Systemd Service (Auto-Start)

```bash
# Service file: ~/.config/systemd/user/hermes-desktop.service
systemctl --user enable hermes-desktop.service   # auto-start on login
systemctl --user start hermes-desktop.service    # start now
systemctl --user status hermes-desktop.service   # check status
```

## Desktop Entry (Application Menu)

`~/.local/share/applications/hermes-one.desktop` — appears as "Hermes One" in app launcher.

## Source Code Stats (v0.7.0)

- 92,804 lines of TypeScript across 501 files
- 28 test files (Vitest)
- Key modules: config-health.ts (1,088 lines), installer.ts (1,516 lines), sessions.ts (780 lines)
- 13 security vulnerabilities (npm audit: 2 low, 6 moderate, 5 high)
- 28 outdated packages

## When to Use

- User asks for "desktop app" for Hermes
- User wants GUI to manage Hermes (chat, sessions, skills, memory, cron, gateway)
- User wants to visualize agents (3D office, pixel art)
- WebGL/Electron troubleshooting

## Verification

```bash
# Check running
ps aux | grep "opt/Hermes" | grep -v grep
wmctrl -l | grep -i hermes

# Check version
curl -s https://api.github.com/repos/fathah/hermes-desktop/releases/latest | grep tag_name
```

## Example

```bash
# Load this skill
skill_view(name='hermes-desktop-gui')
# Run the verification commands listed in the skill
```
