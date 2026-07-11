---

## When to Use

- - zoom setup
name: zoom-linux-setup
description: "Setup, fix, and optimize Zoom on Ubuntu Linux — snap, Wayland, NVIDIA GPU, virtual camera, virtual background"
version: 1.0.0
triggers:
  - zoom
  - zoom setup
  - zoom lag
  - zoom virtual background
  - zoom camera
  - zoom wayland
---

## When to Use

- - zoom setup

# Zoom on Linux — Snap + Wayland + NVIDIA

Setup Zoom (snap) on Ubuntu with Wayland, NVIDIA GPU acceleration, and virtual backgrounds.

## Prerequisites

- Ubuntu 22.04+ with Wayland session
- NVIDIA GPU with proprietary drivers
- Snap installed (`snap install zoom-client`)

## Pitfalls (12 verified)

### P1: Window invisible on Wayland
**Symptom:** `wmctrl -l` doesn't show Zoom, but `xwininfo -root -tree` does.
**Cause:** Snap overrides `GDK_BACKEND` to `wayland` internally.
**Fix:** Set env BEFORE `snap run`:
```bash
GDK_BACKEND=x11 QT_QPA_PLATFORM=xcb snap run zoom-client
```
`GDK_BACKEND=x11` must be set in the calling shell, not inside launcher.sh — snap overrides it.

### P2: PulseAudio not connected
**Symptom:** "No PulseAudio daemon running" in logs.
**Fix:** `sudo snap connect zoom-client:pulseaudio :pulseaudio`

### P3: Multiple instances crash
**Symptom:** "Exit zoom as another zoom instance is running!"
**Fix:** `kill -9 $(pgrep -x zoom)` before restart. Check with `fuser /dev/video0`.

### P4: GPU not used (virtual background lag)
**Symptom:** `nvidia-smi` shows 0% GPU for zoom. Virtual backgrounds use CPU.
**Cause:** `~/.config/zoomus.conf` has `enableCefGpu=false` and `enablegpucomputeutilization=false` by default.
**Fix:**
```bash
sed -i 's/enableCefGpu=false/enableCefGpu=true/' ~/.config/zoomus.conf
sed -i 's/enablegpucomputeutilization=false/enablegpucomputeutilization=true/' ~/.config/zoomus.conf
```
Also add to `[General]` section:
```
enableGPUAcceleratedVideoEncode=true
enableGPUAcceleratedVideoDecode=true
```
Kill zoom before editing config.

### P5: NVIDIA GPU not targeted
**Symptom:** `glxinfo` shows Intel Iris Xe, not RTX 3050.
**Fix:** Force NVIDIA render offload:
```bash
__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia snap run zoom-client
```

### P6: Webcam YUYV 720p = 10fps
**Symptom:** Camera laggy at 1280x720.
**Cause:** `v4l2-ctl --list-formats-ext` shows YUYV 720p = 10fps, MJPG 720p = 30fps.
**Fix:** Zoom auto-selects format. Force MJPG via `v4l2-ctl --set-fmt-video` if needed.

### P7: Virtual background still CPU-bound
**Root cause:** Zoom Linux virtual background = CPU segmentation. NOT GPU-accelerated like Windows/Mac. Zoom official docs confirm this for non-VDI Linux client.
**Workaround:** External virtual camera (see "External Virtual Background" section).

### P8: enableCefGpu not working
**Symptom:** Config change ignored. **Fix:** Edit `~/.config/zoomus.conf` (NOT `~/.zoom/`). Path is `~/snap/zoom-client/current/.config/zoomus.conf`. Kill zoom before editing — config is overwritten on exit.

### P9: Hardware acceleration settings in UI
**Path:** Zoom → Settings → Video → Advanced. Enable: "Use hardware acceleration for sending video" and "Use hardware acceleration for receiving video". These are separate from `zoomus.conf` GPU settings.

### P10: Snap camera device permissions
**Symptom:** Camera not accessible. **Fix:** `sudo snap connect zoom-client:camera :camera` (usually auto-connected).

### P11: Desktop entry override needed
Snap creates `/var/lib/snapd/desktop/applications/zoom-client_zoom-client.desktop`. Copy to `~/.local/share/applications/` and modify `Exec=` line to add env vars. Otherwise app launcher uses default (no GPU, no X11).

### P12: xwayland mode
Snap's `zoomus.conf` has `xwayland=true`. This is correct — it forces X11 rendering via XWayland compositor. Don't change.

## Quick Fix Checklist

```bash
# 1. Connect PulseAudio
sudo snap connect zoom-client:pulseaudio :pulseaudio

# 2. Fix GPU config
pkill -x zoom
CONF=~/snap/zoom-client/current/.config/zoomus.conf
sed -i 's/enableCefGpu=false/enableCefGpu=true/' "$CONF"
sed -i 's/enablegpucomputeutilization=false/enablegpucomputeutilization=true/' "$CONF"

# 3. Launcher
cat > ~/.local/bin/zoom << 'EOF'
#!/bin/bash
__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia QT_QPA_PLATFORM=xcb GDK_BACKEND=x11 exec snap run zoom-client "$@"
EOF
chmod +x ~/.local/bin/zoom
```

## External Virtual Background (GPU-accelerated)

When Zoom's built-in virtual background is too laggy (CPU-bound on Linux):

### Setup
```bash
# v4l2loopback
sudo apt install v4l2loopback-dkms
sudo modprobe v4l2loopback devices=1 video_nr=2 card_label="VirtualCam" exclusive_caps=1

# Python deps (in venv)
pip install rembg opencv-python-headless numpy

# ffmpeg
sudo apt install ffmpeg
```

### Script: ~/.local/bin/virtual-bg
Reads webcam → rembg (U2Net, 176MB model auto-downloads) → composites with bg/blur → outputs to /dev/video2 via ffmpeg.

**Usage:**
```bash
virtual-bg --blur              # blur background
virtual-bg --bg ~/bg.jpg       # custom image background
```

**Startup order:** Start virtual-bg BEFORE opening Zoom. Zoom → Settings → Video → Camera → "VirtualCam".

### Launcher: ~/.local/bin/zoom-vb
```bash
#!/bin/bash
pkill -x zoom 2>/dev/null; sleep 1
source ~/.hermes/venv/ml/bin/activate
python3 -u ~/.local/bin/virtual-bg "${@:---blur}" &
sleep 3
__NV_PRIME_RENDER_OFFLOAD=1 __GLX_VENDOR_LIBRARY_NAME=nvidia QT_QPA_PLATFORM=xcb GDK_BACKEND=x11 snap run zoom-client
```

## Key Files
- `~/snap/zoom-client/current/.config/zoomus.conf` — main config (edit when zoom killed)
- `~/.local/bin/zoom` — launcher with GPU + X11
- `~/.local/bin/zoom-vb` — launcher with virtual-bg
- `~/.local/bin/virtual-bg` — external virtual background script
- `~/.virtual-bg/background.jpg` — default background image
- `/dev/video0` — physical webcam
- `/dev/video2` — virtual camera (v4l2loopback)

## MediaPipe Pitfall
MediaPipe 0.10.35 on Python 3.14: `mp.solutions` module REMOVED. Use `rembg` instead for background removal. `rembg` uses U2Net (ONNX) — 176MB model auto-downloaded on first run. CPU-only (no GPU delegate needed for 640x480 @ 15-20fps).
# Verify: skill loaded successfully if this section appears.

## Example

```bash
# Load this skill
skill_view(name='zoom-linux-setup')
# Run the verification commands listed in the skill
```
