---
name: linux-snap-apps
description: "Setup, optimize, and troubleshoot Snap applications on Linux — especially with Wayland + NVIDIA GPU hybrid sessions."
version: 1.0.0
triggers:
  - "snap app not showing window"
  - "zoom linux lag"
  - "snap wayland x11"
  - "nvidia snap gpu"
  - "virtual background linux"
  - "zalo linux"
  - "zalo login"
  - "zalo snap"
  - "zalo stuck"
  - "cài zalo"
---


## When to Use

- - "zoom linux lag"

## When to Use

- - "zoom linux lag"

# Snap Apps on Linux (Wayland + NVIDIA)

## Pitfalls

1. **Electron snap GPU sandbox crash**: Electron/Chromium snaps on Wayland+NVIDIA may crash with `FATAL:content/browser/gpu/gpu_data_manager_impl_private.cc:417] GPU process isn't usable. Goodbye.` — blank window or immediate exit. Root cause: snap sandbox blocks GPU access. Fix: `--disable-gpu --in-process-gpu` flags. Verified with zalo-unofficial v1.2.0 on Ubuntu 26.04.

```bash
# Create launcher at ~/.local/bin/<app>
#!/bin/bash
exec env GDK_BACKEND=x11 QT_QPA_PLATFORM=xcb snap run <app> --disable-gpu --in-process-gpu "$@"
```

2. **Snap overrides GDK_BACKEND**: Snap's internal `launcher.sh` may force `GDK_BACKEND=wayland` even if you set `GDK_BACKEND=x11` in your launcher. Solution: set env vars BEFORE `snap run`, not in a wrapper script that calls the snap's launcher.

```bash
# WRONG — snap launcher.sh overrides GDK_BACKEND
#!/bin/bash
export GDK_BACKEND=x11
exec snap run zoom-client  # snap resets to wayland

# RIGHT — env vars survive snap's launcher.sh
#!/bin/bash
exec env GDK_BACKEND=x11 QT_QPA_PLATFORM=xcb snap run zoom-client
```

2. **Wayland window not in wmctrl**: Snap apps on Wayland may show windows in `xwininfo -root -tree` but NOT in `wmctrl -l`. This is normal — Wayland compositors don't expose all XWayland windows to wmctrl. Verify with `xwininfo` instead.

3. **NVIDIA PRIME on snap**: Even with `prime-select query` returning `nvidia`, snap apps may use Intel GPU. Force with:
```bash
__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia snap run <app>
```

4. **Zoom snap config path**: `~/snap/zoom-client/current/.config/zoomus.conf` (NOT `~/.config/zoomus.conf`). Settings like `enableCefGpu=true` go here.

5. **Camera contention**: Only ONE process can hold `/dev/video0`. If virtual-bg reads webcam, Zoom must read virtual camera (`/dev/video2`). Start virtual-bg FIRST, then Zoom.

## Zoom Linux Optimization

Config: `~/snap/zoom-client/current/.config/zoomus.conf`

```ini
enableCefGpu=true
enablegpucomputeutilization=true
enableGPUAcceleratedVideoEncode=true
enableGPUAcceleratedVideoDecode=true
```

## Virtual Background Pipeline (no OBS)

rembg (U2Net) + v4l2loopback + ffmpeg pipe. Works on Python 3.14 (unlike MediaPipe which lost `solutions` module in 0.10.35).

```bash
# Setup
sudo apt install v4l2loopback-dkms ffmpeg
pip install rembg opencv-python-headless numpy
sudo modprobe v4l2loopback devices=1 video_nr=2 card_label="VirtualCam" exclusive_caps=1

# Run: webcam → blur → virtual camera
python3 virtual-bg --blur
# Then in Zoom: Settings → Video → Camera → "VirtualCam"
```

See `references/virtual-bg-pipeline.md` for full script.

## Zalo Linux

Best snap: `zalo-linux` (v1.2.1, 2026-06-13, macOS port). NOT `zalo-unofficial-2020` (dead since 2020).

**Login stuck at "Đang đăng nhập…"** = network issue, NOT app. `api.zalo.me:443` unreachable.
```bash
nc -w 3 49.213.114.134 443 && echo OPEN || echo CLOSED
```
Fix: stop WARP/VPN, check ISP, try phone on same WiFi. See `references/zalo-linux-troubleshooting.md` for full diagnostic.

**Calls not supported** — zcall module is macOS-only, not ported to Linux.

## Launcher Template

For any snap with GPU/display issues, create `~/.local/bin/<app>`:

```bash
#!/bin/bash
exec env GDK_BACKEND=x11 QT_QPA_PLATFORM=xcb snap run <snap-name> --disable-gpu --in-process-gpu "$@"
```

See `references/electron-snap-gpu-sandbox.md` for Zalo/Slack/VSCode cases and diagnostic steps.

## Snap Desktop File Overrides

Override snap's built-in `.desktop` with a minimal file in `~/.local/share/applications/`. Pitfalls:

1. **Icon path wrong**: Snap icons are at `/snap/<app>/<rev>/usr/share/icons/hicolor/256x256/apps/<app>.png`, NOT `/snap/<app>/<rev>/meta/gui/icon.png`. Verify: `find /snap/<app>/ -name "*.png" | grep icon`.

2. **Missing action groups**: If `Actions=Store;Games;Settings;` is declared, each needs a matching `[Desktop Action X]` group. `desktop-file-validate` catches this. Fix: remove `Actions=` line or define all groups.

3. **Exec path**: Use wrapper script (`/usr/local/bin/<app>-nvidia`) for NVIDIA GPU forcing, not bare `snap run`.

```ini
# Minimal override (~/.local/share/applications/<app>.desktop)
[Desktop Entry]
X-SnapInstanceName=<app>
Name=<App>
Exec=/usr/local/bin/<app>-nvidia %U
Icon=/snap/<app>/261/usr/share/icons/hicolor/256x256/apps/<app>.png
Terminal=false
Type=Application
Categories=Game;
```

Validate: `desktop-file-validate ~/.local/share/applications/<app>.desktop`
Refresh: `update-desktop-database ~/.local/share/applications/`

4. **Duplicate entries**: Both `AppName.desktop` and `app-name.desktop` → shows twice in app grid. Keep one, delete the other.

## Verify Checklist

```bash
# 1. Snap connections OK
snap connections <app> | awk '$3 == "-" {print "BROKEN:", $1}'

# 2. GPU in use
nvidia-smi | grep <app>

# 3. Window visible
wmctrl -l | grep -i <app>
# OR
xwininfo -root -tree | grep -i <app>

# 4. Camera free
fuser /dev/video0
```
# Verify: skill loaded successfully if this section appears.

## Example

```bash
# Load this skill
skill_view(name='linux-snap-apps')
# Run the verification commands listed in the skill
```

