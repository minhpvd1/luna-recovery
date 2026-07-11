---
name: browser-platform-testing
description: >
  Test web platforms using browser tools — login, navigate, fill forms, click buttons,
  capture output, create individual test reports. Handles session instability, WordPress
  dynamic content, and JavaScript-heavy SPAs.
version: 1.2.0
author: Luna
tags: [browser, testing, qa, wordpress, web-app, forms]
lifecycle: active
triggers:
  - "browser-platform-testing"
  - "browser platform testing"
tier: 3
priority: 50
pinned: false---

# Browser Platform Testing

Test web platforms end-to-end: login → navigate → interact → capture → report.

## When to Use

- User asks to test a web application/platform
- QA testing of form submissions, button clicks, page flows
- Capturing generated content from AI-powered features
- Testing WordPress sites with dynamic JS content

## Workflow

### 1. Login + Session Management

```
# Camofox startup (if not running)
cd ~/.camofox && CAMOFOX_CRASH_REPORT_ENABLED=false npx camofox server start --port 9377 --background

# Login via JS (faster than browser_type for credentials)
browser_console: fill email + password + click submit
```

**PITFALL: Sessions drop frequently** — Camofox sessions die when switching between
browser_console and browser_click/browser_type. Mitigation:
- Use browser_console for ALL operations when possible (fill, click, navigate, extract)
- If session drops: re-navigate to login → JS fill → JS click → navigate to target
- Save progress after EACH step (don't batch 5 steps then save)

### 2. Navigate to Target Page

```
# Direct URL navigation (faster than clicking links)
browser_navigate: https://site.com/page/?param=value

# Or click via JS
browser_console: document.querySelectorAll('a[href*="target"]')[0]?.click()
```

**PITFALL: SPA pages show list view first** — WordPress/React SPAs may show the list
view instead of individual item view. Fix: click the specific link after page loads.

### 3. Fill Forms

```
# Text inputs — find by placeholder
browser_console:
  const panel = document.querySelector('.g4a-sbt-detail-panel');
  const inputs = panel.querySelectorAll('input:not([type="hidden"]), textarea:not([type="hidden"]), select');

# Select dropdowns — get options first
browser_console:
  const select = inputs[1]; // or find by tag
  const options = Array.from(select.options).map(o => ({value: o.value, text: o.text}));
  select.value = 'Vừa phải, thực tế';
  select.dispatchEvent(new Event('change', {bubbles: true}));

# Always dispatch events after changing values
input.dispatchEvent(new Event('input', {bubbles: true}));
select.dispatchEvent(new Event('change', {bubbles: true}));
```

**PITFALL: Buổi 3+ has fewer form fields than Buổi 1-2.** Buổi 1-2 has ~7 fields (name, role, industry, level, audience, select, requirements). Buổi 3+ has only 3 fields (audience, difficulty select, requirements textarea). Don't assume all forms have the same structure — check `inputs.length` first.

**CRITICAL PITFALL: JavaScript `.value` assignment does NOT persist after page reload.**
Setting `input.value = 'xxx'` via browser_console works temporarily but the form loses values when the page navigates or reloads. This caused a FALSE DIAGNOSIS in initial GO4AI testing — we thought "cá nhân hóa FAIL 100%" but the real bug was form values not persisting (form was empty, system used defaults).

When retested with proper form filling (dispatching events + immediate generation without navigating away), Marketing was PRESERVED in output (not mutated to QTKD).

**Fix options (in order of reliability):**
1. Use `browser_type` (real keyboard input) — most reliable but needs ref IDs from snapshot
2. Use JS `.value` + dispatch `input` + `change` + `blur` events — works if you generate immediately (don't navigate away)
3. Use JS `.value` + dispatch only `input` event — less reliable, may not trigger framework state

**Retest verification pattern:** When AI output shows input mutation (e.g., Marketing→QTKD), ALWAYS retest with proper form filling before reporting as AI bug. The mutation may be caused by empty form fields (system generates from defaults), not by AI behavior.

**PITFALL: AI output quality varies by Buổi.** Pattern from 10 tests + 1 retest:
- Buổi 1 (1.1-1.3): Generic, placeholder empty, 5/10
- Buổi 2 (2.1-2.2): Better data (BlueWave Solutions, Green Milk), 6/10
- Buổi 3.1: Best format (5 sections, 4,615 chars) but placeholder empty, 6.4/10
- Buổi 3.2: WORST — output truncated (1,466 chars), 4.7/10
- Buổi 4.1: Detailed brief with "GO4AI Talent Hub" company, 7.2/10
- Buổi 4.2: Most realistic fake data ("Anh Minh" email), 7.4/10
- Buổi 4.2 RETEST: Marketing preserved when form properly filled (was "FAIL" before), 7.4/10
- Buổi 5.3: Longest output (7,333 chars), 2 AI Passport use cases, 7.7/10
- **Trend: B1:5.0 → B2:6.0 → B3:5.5 → B4:7.3 → B5:7.7/10** — quality increases with Buổi number
Don't expect consistent quality across assignments.

### 4. Click Buttons + Wait for Results

```
# Click button
browser_console: document.querySelectorAll('button').forEach(b => {
  if (b.textContent.trim() === 'Target Button') b.click();
});

# Poll for result (AI generation takes 5-15 seconds)
browser_console:
  let attempts = 0;
  const check = setInterval(() => {
    attempts++;
    const text = document.body.innerText;
    if (text.includes('Expected Output')) {
      clearInterval(check); document.title = 'RESULT:GENERATED';
    } else if (text.includes('Error') || text.includes('lỗi')) {
      clearInterval(check); document.title = 'RESULT:ERROR';
    } else if (attempts >= 10) {
      clearInterval(check); document.title = 'RESULT:TIMEOUT';
    }
  }, 3000);

# Check result
browser_console: document.title  // → 'RESULT:GENERATED'
```

### 5. Extract Content

```
# Find section by heading text, extract until next heading
browser_console:
  const text = document.body.innerText;
  const start = text.indexOf('Section Title');
  const end = text.indexOf('Next Section');
  text.substring(start, end > start ? end : start + 3000);
```

**PITFALL: AI output may be TRUNCATED.** Always check `aiRaw.value.length`. If <2000 chars for a full assignment, likely truncated. Signs: output ends mid-word or mid-sentence. Cause: AI backend timeout or token limit. Report as P0 bug — truncated output is unusable.

```
# Check output completeness
browser_console:
  const panel = document.querySelector('.g4a-sbt-detail-panel');
  const aiRaw = panel.querySelector('.g4a-sbt-ai-raw');
  const len = aiRaw?.value?.length || 0;
  const endsCleanly = aiRaw?.value?.trim().match(/[.!?\]]\s*$/);
  JSON.stringify({length: len, complete: endsCleanly !== null});
```

**PITFALL: Input values may be MUTATED by the system.** The AI backend may change field of study (Marketing → QTKD), audience type, or difficulty level. Always compare input vs output to detect mutations.

### 6. Save Draft (if platform supports it)

```
browser_console: document.querySelectorAll('button').forEach(b => {
  if (b.textContent.trim() === 'Lưu nháp') b.click();
});
```

### 7. Create Individual Test Report (.docx)

**CRITICAL: One file per test case, NOT consolidated report.**
User explicitly said: "cứ làm từng cái như bài 1.1 là được làm xong bài nào thì tạo file bài đó"

Template structure:
```
I. Thông số test (URL, tài khoản, trạng thái)
II. Input đã điền (form fields)
III. Output hệ thống (nguyên văn from browser)
IV. Đánh giá (table: tiêu chí, kết quả, điểm)
V. Vấn đề (bullet list)
VI. Điểm tốt (bullet list)
```

## GO4AI Platform Testing (WordPress + Custom Plugin)

Khi test GO4AI (go4ai.life):
- **Login:** wp-login.php → 3g4a@gmail.com / 12345678 → redirects to wp-admin
- **Assignment URL:** `https://go4ai.life/learning-2/?g4a_sbt_class=1&g4a_sbt_assignment=N` (N=1-14)
- **Session drops:** Dùng `window.location.href` qua browser_console, KHÔNG dùng browser_navigate
- **Prompt extraction:** `panel.querySelector('.g4a-sbt-ai-raw').value` = full prompt cho section V report
- **Student work:** `panel.querySelectorAll('textarea')[2].value`
- **Bài 5.1, 5.2 don't exist** — only 5.3 (assignment 14)

Chi tiết: `references/go4ai-wordpress-login-pattern.md`

## Key Patterns

### Browser CDP Google Authentication (NEW — 2026-06-22)
Reuse Google login across sessions via persistent Chrome profile + CDP.
- Copy Chrome cookies to `~/.hermes/browser-profiles/google-auth/`
- Start Chrome with `--remote-debugging-port=9222`
- Set `hermes config set browser.cdp_url "http://localhost:9222"`
- Works for ANY Google-authenticated site (CES Academy, Firebase OAuth, Google Workspace)
- Details: `references/browser-cdp-google-auth.md`

### Camofox Session Instability
- Sessions drop between different browser tool calls (browser_click vs browser_console)
- Solution: use browser_console for everything when possible
- If session drops: re-login via JS, re-navigate, re-fill form
- Save after EACH successful step

### WordPress Dynamic Content
- Pages load list view first, individual views require clicking
- JavaScript-rendered content not visible in initial snapshot
- Use browser_console to check DOM state before interacting

### AI Generation Polling
- AI features take 5-15 seconds to generate
- Use setInterval polling (3s intervals, max 10 attempts)
- Check document.title for status (set by polling script)
- Common errors: HTTP 504 (timeout), HTTP 401 (bad API key)

## Pitfalls

1. **Session drops between tool calls** — Use browser_console for all operations
2. **Form values not persisting** — Always dispatch Event after setting values
3. **List view vs individual view** — Click specific link after navigation
4. **AI backend instability** — Poll for result, capture error details if failed
5. **Consolidated reports rejected** — Always create individual files per test case
6. **"Test thực sự" means DO the task** — Fill forms, click buttons, capture real output. Don't just analyze or assume.
7. **Output truncation** — Check aiRaw.value.length. If <2000 chars, likely truncated. Report as P0.
8. **Input mutation — MAY BE FORM BUG, NOT AI BUG** — System may change Marketing → QTKD, but FIRST check if form was actually filled. Retest with proper form filling before reporting as AI behavior. See retest pattern above.
9. **Buổi 3+ fewer fields** — Only 3 fields (audience, difficulty, requirements). Don't expect name/industry fields.
10. **go4ai.life sessions expire ~10min** — Re-login after browser session drops. Pattern: /login → JS fill → JS click → navigate.
11. **Camofox crashes every ~2 test cycles** — Error: "HTTPConnectionPool... Connection refused". Fix: restart server `cd ~/.camofox && CAMOFOX_CRASH_REPORT_ENABLED=false npx camofox server start --port 9377 --background` then re-login. Crash happens more with long setTimeout waits (>10s) in browser_console.
12. **python-docx via execute_code may fail** — ModuleNotFoundError even when installed. Fix: write script to `/tmp/gen_baiXX.py` and run via `terminal('python3 /tmp/gen_baiXX.py')` instead of execute_code.
13. **Syntax error in docx scripts** — `bullet doc, 'text')` missing `(` → `bullet(doc, 'text')`. Always double-check function call syntax when writing long scripts.
14. **Missing assignments on platform** — Bài 5.1 and 5.2 don't exist. Buổi 5 has only 1 assignment (Bài 5.3 = assignment 14). Don't try to navigate to assignments 12 or 13.
- **Service restart race condition** — wait for port binding before health check. Use exponential backoff.
- **Disk space exhaustion** — check df -h before large operations. Clean up temp files after.

## Test Report Generation (python-docx)

Write script to `/tmp/gen_baiXX.py` and run with `python3 /tmp/gen_baiXX.py`.

Key pattern for Vietnamese text:
```python
def set_vi(run):
    rpr = run._element.find(qn('w:rPr'))
    if rpr is None: rpr = OxmlElement('w:rPr'); run._element.insert(0, rpr)
    lang = rpr.find(qn('w:lang'))
    if lang is None: lang = OxmlElement('w:lang'); rpr.append(lang)
    lang.set(qn('w:val'), 'vi-VN')
```

Report structure:
```
I. Thông số test (URL, tài khoản, bài, trạng thái)
II. Input đã điền (form fields → table)
III. Output hệ thống (nguyên văn, section by section)
IV. Đánh giá (table: tiêu chí | kết quả | điểm | bằng chứng)
V. Vấn đề (table: bug | mức độ | mô tả)
VI. Điểm mạnh (bullet list)
VII. So sánh với các bài đã test (table)
VIII. Kết luận (summary + next steps)
```

## Verification

```bash
# Check if browser tools are available
hermes tools list 2>/dev/null | grep -i browser
echo "Browser tools: $(hermes tools list 2>/dev/null | grep -c browser)"

# Check if Camofox is available
which camofox 2>/dev/null && echo "Camofox: ✅" || echo "Camofox: ❌"

# Check browser config
grep -A 3 "browser:" ~/.hermes/config.yaml 2>/dev/null | head -4
```


## Examples

```bash
# Trigger: skill_view(name='browser-platform-testing')
# Category: devops
# Use when task matches this skill's domain
# Follow numbered steps, verify after each major step
```

## Cross-References

- system-resilience
- luna-upgrade

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

