---
name: computer-use-linux
description: >
  Triggers on 'computer use', 'desktop control', 'AT-SPI', 'Wayland input'.
  Linux desktop control for AI agents — AT-SPI accessibility tree, GNOME Shell DBus,
  Wayland input injection, screenshots. Works on Wayland + GNOME. Use when the agent
  needs to interact with desktop applications, read UI elements, or automate GUI tasks.
version: 2.1.0
tags: [computer-use, linux, wayland, gnome, accessibility, at-spi, desktop-automation]
lifecycle: active
related_skills: [browser-enhancements, browser-automation-architecture, luna-upgrade]
tier: 3
priority: 50
pinned: false---

# Computer Use — Linux (Wayland + GNOME)

> Control Linux desktop from the terminal. AT-SPI = eyes, ydotool = hands, DBus = brain.

## When to Use

- Launch/focus GUI apps from terminal (snap, flatpak, apt) → see `references/launching-gui-apps.md`
- Interact with desktop apps (LibreOffice, Settings, Files, etc.)
- Read UI elements from any GTK/Qt/Electron app
- Automate GUI workflows
- Take screenshots for visual verification

## When NOT to Use

- ❌ Web automation → use browser_* tools (faster, more reliable)
- ❌ CLI tasks → use terminal (no GUI needed)
- ❌ Simple file operations → use read_file/write_file

## Architecture

```
Agent
  ├── AT-SPI (D-Bus)     → READ: UI tree, elements, labels, roles
  ├── GNOME Shell (D-Bus) → MANAGE: windows, workspaces, focus
  ├── ydotool / wtype     → INPUT: keyboard, mouse (Wayland)
  ├── grim / portal        → SCREENSHOT: capture screen (Wayland)
  └── xclip               → CLIPBOARD: copy/paste
```

## Prerequisites

```bash
# AT-SPI (usually pre-installed on GNOME)
sudo apt install at-spi2-core python3-gi gir1.2-atspi-2.0

# Enable accessibility (REQUIRED for AT-SPI to work)
gsettings set org.gnome.desktop.interface toolkit-accessibility true

# Input injection (Wayland)
sudo apt install ydotool
sudo systemctl enable --now ydotoold

# Screenshots (Wayland)
sudo apt install grim

# Clipboard
sudo apt install xclip
```

## 0. LAUNCH — Start/Focus GUI Apps from Terminal

When user says "open X" and it seems to not work, **always check if it's already running first** — it may be hidden in system tray.

### Quick check + launch

```bash
# 1. Check if already running
ps aux | grep -i <app-name> | grep -v grep

# 2. Find desktop file
ls /var/lib/snapd/desktop/applications/ | grep -i <name>

# 3. Launch/focus via gtk-launch (most reliable)
gtk-launch <desktop-file-name-without-.desktop>
```

→ Full guide: `references/launching-gui-apps.md`

## 1. READ — AT-SPI Accessibility Tree

AT-SPI exposes every UI element with role, label, bounds, state.

### List all apps

```python
import gi
gi.require_version('Atspi', '2.0')
from gi.repository import Atspi

desktop = Atspi.get_desktop(0)
for i in range(desktop.get_child_count()):
    app = desktop.get_child_at_index(i)
    name = app.get_name()
    role = app.get_role_name()
    n_windows = app.get_child_count()
    print(f"  {name} ({role}): {n_windows} windows")
```

### Get window elements

```python
def get_window_elements(app_name, max_depth=5):
    """Get all UI elements from an app's window."""
    desktop = Atspi.get_desktop(0)
    for i in range(desktop.get_child_count()):
        app = desktop.get_child_at_index(i)
        if app.get_name().lower() == app_name.lower():
            elements = []
            _walk_tree(app, elements, 0, max_depth)
            return elements
    return []

def _walk_tree(node, elements, depth, max_depth):
    if depth > max_depth:
        return
    try:
        role = node.get_role_name()
        name = node.get_name() or ""
        desc = node.get_description() or ""
        states = [s.value_name for s in node.get_state_set()]
        bounds = node.get_extents(Atspi.CoordType.SCREEN)
        
        if role not in ("filler", "panel", "section", "unknown"):
            elements.append({
                "depth": depth,
                "role": role,
                "name": name,
                "description": desc,
                "states": states,
                "bounds": (bounds.x, bounds.y, bounds.width, bounds.height),
            })
        
        for j in range(node.get_child_count()):
            child = node.get_child_at_index(j)
            if child:
                _walk_tree(child, elements, depth + 1, max_depth)
    except Exception:
        pass
```

### Find element by label

```python
def find_element(app_name, label_contains, role_filter=None):
    """Find UI element by label text."""
    elements = get_window_elements(app_name)
    matches = []
    for el in elements:
        if label_contains.lower() in el["name"].lower():
            if role_filter is None or role_filter.lower() in el["role"].lower():
                matches.append(el)
    return matches
```

## 2. MANAGE — Window Management

### wmctrl (simplest, works via XWayland)

```bash
# List all windows (title + workspace)
wmctrl -l

# Find a specific app's window
wmctrl -l | grep -i "Zalo"

# Focus/raise a hidden window (bring to front)
wmctrl -a "Zalo"

# Maximize a window
wmctrl -r "Zalo" -b add,maximized

# Minimize
wmctrl -r "Zalo" -b add,hidden

# Move to specific workspace (0-indexed)
wmctrl -r "Zalo" -t 1
```

**Advantages over GNOME Shell DBus Eval:**
- Simpler syntax (one-liner vs JS string in DBus call)
- More reliable — GNOME Shell Eval can return `(false, '')` silently
- Works on GNOME Wayland via XWayland (X11 compat layer)
- `wmctrl -a` can raise tray-hidden windows that Alt+Tab misses

**Install:** `sudo apt install wmctrl`

### GNOME Shell DBus (fallback when wmctrl unavailable)

### List windows

```python
import dbus
bus = dbus.SessionBus()

# Get window list
obj = bus.get_object("org.gnome.Shell", "/org/gnome/Shell")
iface = dbus.Interface(obj, "org.gnome.Shell")

# Eval JavaScript in GNOME Shell
success, result = iface.Eval("global.get_window_actors().map(a => a.meta_window.get_title()).join('\\n')")
print(result)
```

### Focus window

```python
def focus_window(title_contains):
    """Focus a window by title."""
    success, result = iface.Eval(f"""
        global.get_window_actors().forEach(a => {{
            if (a.meta_window.get_title().includes('{title_contains}')) {{
                a.meta_window.activate(global.get_current_time());
            }}
        }});
    """)
    return success
```

### Get workspace info

```python
success, result = iface.Eval("""
    JSON.stringify({
        current: global.workspace_manager.get_active_workspace_index(),
        count: global.workspace_manager.get_n_workspaces()
    })
""")
```

## 3. INPUT — Keyboard & Mouse

### ydotool (Wayland-compatible)

```bash
# Type text
ydotool type "Hello World"

# Press key
ydotool key Return
ydotool key ctrl+c
ydotool key alt+Tab

# Mouse click
ydotool click 1          # left click
ydotool click 2          # middle click
ydotool click 3          # right click

# Mouse move
ydotool mousemove --x 500 --y 300

# Mouse drag
ydotool mousemove --x 100 --y 100
ydotool mousedown 1
ydotool mousemove --x 200 --y 200
ydotool mouseup 1
```

### wtype (Wayland keyboard only)

```bash
# Type text
wtype "Hello World"

# Press key
wtype -k Return
wtype -M ctrl -k c
```

## 4. SCREENSHOT — Capture Screen

### grim (Wayland-native)

```bash
# Full screen
grim /tmp/screenshot.png

# Region select
grim -g "100,100 500x500" /tmp/screenshot.png

# Active window
grim -g "$(swaymsg -t get_tree | jq -r '.. | select(.focused?) | .rect | "\(.x),\(.y) \(.width)x\(.height)"')" /tmp/screenshot.png
```

### GNOME Portal (WORKS on GNOME Wayland — USE THIS)

```python
import dbus, dbus.mainloop.glib
from gi.repository import GLib

dbus.mainloop.glib.DBusGMainLoop(set_as_default=True)
bus = dbus.SessionBus()

obj = bus.get_object("org.freedesktop.portal.Desktop", "/org/freedesktop/portal/desktop")
iface = dbus.Interface(obj, "org.freedesktop.portal.Screenshot")

result_uri = [None]

def on_response(response, result):
    if response == 0:
        result_uri[0] = result.get("uri", "")
    loop.quit()

request_path = iface.Screenshot("", {"interactive": dbus.Boolean(False)})
bus.add_signal_receiver(
    lambda *args, **kwargs: on_response(
        kwargs.get('arg0', args[0] if args else -1),
        kwargs.get('arg1', args[1] if len(args) > 1 else {})),
    signal_name="Response",
    dbus_interface="org.freedesktop.portal.Request",
    path=request_path,
)

loop = GLib.MainLoop()
GLib.timeout_add_seconds(5, loop.quit)
loop.run()
# result_uri[0] = "file:///home/user/Ảnh/Screenshot-1.png"
```

**Note:** grim KHÔNG hoạt động trên GNOME Wayland (cần wlr-screencopy protocol — chỉ có trên wlroots compositors như Sway/Hyprland). Dùng Portal thay thế.

## 5. CLIPBOARD

```bash
# Copy to clipboard
echo "text" | xclip -selection clipboard

# Paste from clipboard
xclip -selection clipboard -o

# Copy image
xclip -selection clipboard -t image/png < /tmp/image.png
```

## Combined Workflow: Read → Decide → Act

```python
# 1. Read: get UI elements
elements = get_window_elements("Firefox")
buttons = [e for e in elements if "button" in e["role"].lower()]
print(f"Found {len(buttons)} buttons")

# 2. Decide: find target element
target = find_element("Firefox", "Save")
if target:
    x, y, w, h = target[0]["bounds"]
    cx, cy = x + w//2, y + h//2
    
    # 3. Act: click
    import subprocess
    subprocess.run(["ydotool", "mousemove", "--x", str(cx), "--y", str(cy)])
    subprocess.run(["ydotool", "click", "1"])
```

## Advanced Patterns (v2 mới)

### Multi-App Workflow

```python
def multi_app_workflow():
    """Read from one app, act on another."""
    # 1. Read data from LibreOffice
    elements = get_window_elements("soffice")
    cells = [e for e in elements if "table-cell" in e["role"]]
    data = [c["name"] for c in cells[:10]]
    
    # 2. Switch to Edge
    focus_window("Microsoft Edge")
    time.sleep(0.5)
    
    # 3. Type data into web form
    for value in data:
        subprocess.run(["ydotool", "type", value])
        subprocess.run(["ydotool", "key", "Tab"])
```

### Visual Verification (Screenshot → Compare)

```python
def verify_action(expected_change=True):
    """Take before/after screenshots to verify action."""
    before = take_portal_screenshot()
    # ... perform action ...
    time.sleep(1)
    after = take_portal_screenshot()
    
    # Compare file sizes (simple change detection)
    before_size = os.path.getsize(before)
    after_size = os.path.getsize(after)
    changed = before_size != after_size
    
    if expected_change and not changed:
        print("⚠️ Action may have failed — screenshots identical")
    elif not expected_change and changed:
        print("⚠️ Unexpected change detected")
    return changed
```

### OCR Integration (read text from screenshots)

```python
def read_screen_text(app_name=None):
    """Screenshot + OCR to read text from screen."""
    # Take screenshot
    uri = take_portal_screenshot()
    path = uri.replace("file://", "")
    # URL decode
    from urllib.parse import unquote
    path = unquote(path)
    
    # OCR with Pillow + tesseract (if installed)
    try:
        import pytesseract
        from PIL import Image
        img = Image.open(path)
        text = pytesseract.image_to_string(img)
        return text
    except ImportError:
        # Fallback: use AT-SPI text extraction
        if app_name:
            elements = get_window_elements(app_name)
            return " ".join(e["name"] for e in elements if e["name"])
        return ""
```

### Retry Pattern (AT-SPI can be flaky)

```python
def find_element_retry(app_name, label, max_retries=3, delay=0.5):
    """Find element with retry — AT-SPI sometimes needs time to update."""
    for attempt in range(max_retries):
        matches = find_element(app_name, label)
        if matches:
            return matches[0]
        time.sleep(delay)
    return None
```

### Error Handling

```python
def safe_click(app_name, element_label):
    """Click with error handling."""
    # 1. Find element
    el = find_element_retry(app_name, element_label)
    if not el:
        return {"error": f"Element '{element_label}' not found in {app_name}"}
    
    # 2. Get coordinates
    x, y, w, h = el["bounds"]
    if w == 0 or h == 0:
        return {"error": f"Element has zero size: {el['bounds']}"}
    
    cx, cy = x + w // 2, y + h // 2
    
    # 3. Click
    try:
        subprocess.run(["ydotool", "mousemove", "--x", str(cx), "--y", str(cy)], 
                       check=True, timeout=5)
        subprocess.run(["ydotool", "click", "1"], check=True, timeout=5)
        return {"success": True, "clicked": element_label, "at": (cx, cy)}
    except subprocess.TimeoutExpired:
        return {"error": "ydotool timeout — daemon running?"}
    except subprocess.CalledProcessError as e:
        return {"error": f"ydotool failed: {e}"}
```

## Integration với Agent Harness

```
computer-use-linux ←→ browser-enhancements: web vs desktop decision
computer-use-linux ←→ browser-automation-architecture: hybrid approach
computer-use-linux ←→ think-in-code: batch desktop operations
computer-use-linux ←→ simulate v2: desktop automation scenarios
computer-use-linux ←→ safety-guard: destructive action prevention
```

## Pitfalls

1. **AT-SPI requires accessibility enabled.** Run `gsettings set org.gnome.desktop.interface toolkit-accessibility true` + relogin.
2. **AT-SPI API: `get_child_at_index()` not `get_child()`.** Verified on GNOME 50.1 + python3-gi. `get_child()` raises AttributeError. Always use `get_child_at_index(i)`.
2. **grim KHÔNG hoạt động trên GNOME Wayland.** grim cần wlr-screencopy protocol — chỉ có trên wlroots (Sway, Hyprland). GNOME dùng Mutter → dùng Portal screenshot thay thế.
3. **ydotool needs daemon.** `ydotoold` phải chạy trước. Socket ở `/run/user/<uid>/.ydotool_socket`.
4. **AT-SPI doesn't work on all apps.** Electron apps (VS Code, Discord) có thể không expose đầy đủ elements.
5. **Bounds coordinates = logical pixels.** HiDPI: nhân với scale factor. `xrandr | grep "Scale"` để biết.
6. **Wayland security = restrictive.** Không như X11, Wayland chặn app đọc input app khác. AT-SPI là exception (accessibility).
7. **GNOME Shell Eval = powerful nhưng dangerous.** Có thể chạy JS arbitrary trong Shell. Chỉ dùng cho window management.
8. **Portal screenshot = async.** Phải dùng GLib MainLoop + signal receiver. KHÔNG phải sync call.
9. **gnome-screenshot fail trên Wayland.** Fallback X11 không hoạt động. Dùng Portal thay thế.
10. **AT-SPI flaky trên app load nặng.** App đang load → AT-SPI trả elements rỗng. Dùng retry pattern (3 lần, 0.5s delay).
11. **ydotool coordinates = pixels, KHÔNG phải %.** Resolution 1920×1080 → click (960, 540) = giữa màn hình. Đừng dùng %.
12. **Portal screenshot lưu ~/Ảnh/.** Path có dấu tiếng Việt → URL encode. Dùng `urllib.parse.unquote()` để decode.
13. **`snap run` may exit silently for tray apps.** Electron apps (Zalo, Discord, Slack) minimize to tray. Use `gtk-launch` instead. See `references/launching-gui-apps.md`.
14. **Gtk-WARNING 'font-feature-settings'** — harmless CSS theme warning. Does NOT affect functionality.
15. **GNOME Shell DBus Eval can return `(false, '')`** — silently fails to find windows even when they exist. Use `wmctrl -l` instead for window detection.
16. **Kill-reopen-focus pattern for stuck tray apps** — when app is running but window is invisible and user can't find it: `pkill -f <app>` → wait 2s → `gtk-launch <desktop-entry>` → wait 5s → `wmctrl -a "WindowTitle"` → `wmctrl -r "WindowTitle" -b add,maximized`.


## Examples

```bash
# Trigger: skill_view(name='computer-use-linux')
# Category: software-development
# Follow numbered steps, verify after each major step
```


## Industry Standards (2026)

- Desktop automation: follow latest best practices from official docs
- Community patterns: check GitHub trending for new approaches
- Quality gate: test before deploy, verify after change
- Luna integration: load this skill when task matches domain

## Cross-References

- agentic-engineering
- orchestration
- systematic-debugging


## Verification

```bash
# 1. AT-SPI works
python3 -c "
import gi; gi.require_version('Atspi', '2.0')
from gi.repository import Atspi
d = Atspi.get_desktop(0)
print(f'AT-SPI: {d.get_child_count()} apps')
"

# 2. GNOME DBus works
dbus-send --session --dest=org.gnome.Shell --print-reply /org/gnome/Shell org.gnome.Shell.Eval string:'global.get_window_actors().length' 2>&1 | head -3

# 3. ydotool works (if installed)
ydotool click 1 2>&1 || echo "ydotool: need daemon"

# 4. grim works (if installed)
grim /tmp/test-ss.png 2>&1 && echo "grim: OK" || echo "grim: need install"
```
