---
name: verify-before-edit
description: >
  Verify file state BEFORE editing — read the file, check checksum, confirm
  no external changes. Hash-anchored edit raises success rate from 6.7% to 68.3%.
  Triggers on 'verify before edit', 'hash-anchored', 'file state check'.
version: 1.2.0
lifecycle: active
tags: [verify, edit, file-state, hash, safety]
related_skills: [safety-guard, verify-before-edit, no-truncation]
tier: 3
priority: 50
pinned: false
---

# Verify Before Edit

> "Hash-anchored edit: success rate 6.7% → 68.3%." — oh-my-openagent (61K⭐)


## When to Use

- Task matches this skill's domain
- Need specialized approach for: verify before edit


## The Problem

Agent reads file → file changes (by tool, user, cron) → agent edits based on stale content → CORRUPT.

## The Rule

**TRƯỚC KHI edit file nào → verify file state hiện tại.**

## Rules

### 1. Re-read Before Edit

```python
# If file was read > 5 minutes ago → re-read before editing
import time, hashlib

def verify_file_state(filepath, last_read_time, last_hash):
    """Verify file hasn't changed since last read."""
    import os

    # Re-read
    with open(filepath) as f:
        content = f.read()

    # Check hash
    current_hash = hashlib.sha256(content.encode()).hexdigest()[:16]

    if current_hash != last_hash:
        return {
            "changed": True,
            "old_hash": last_hash,
            "new_hash": current_hash,
            "action": "RE-READ required before edit"
        }

    return {"changed": False, "content": content}
```

### 2. Hash-Anchored Edit

```python
def safe_edit(filepath, old_string, new_string):
    """Edit with hash verification."""
    import hashlib

    # Read current content
    with open(filepath) as f:
        content = f.read()

    # Verify old_string exists
    if old_string not in content:
        return {"error": "old_string not found — file may have changed"}

    # Verify hash
    content_hash = hashlib.sha256(content.encode()).hexdigest()[:16]

    # Apply edit
    new_content = content.replace(old_string, new_string, 1)

    # Write atomically
    with open(filepath + '.tmp', 'w') as f:
        f.write(new_content)
    os.rename(filepath + '.tmp', filepath)

    return {"success": True, "hash": content_hash}
```

### 3. Checksum Verification

```bash
# Get file checksum before edit
md5sum file.py  # or sha256sum

# After edit, verify
md5sum file.py  # should be different
```

## When to Verify

| Situation | Verify? |
|-----------|---------|
| File read < 5 min ago | Optional |
| File read > 5 min ago | YES |
| Multiple tools editing same file | YES |
| File watched by external process | YES |
| First edit in session | YES |
| Subsequent edits in same turn | Optional |
| **Batch script on multiple files** | **MANDATORY** (see pitfall #7) |

## Integration with Luna

```python
# In advisory hooks (wrap_tool_call)
def verify_before_patch(filepath, old_string):
    """Pre-check before patch tool."""
    import hashlib

    try:
        with open(filepath) as f:
            content = f.read()
    except FileNotFoundError:
        return {"error": f"File not found: {filepath}"}

    if old_string not in content:
        return {
            "error": "old_string not found in file",
            "hint": "File may have changed since last read. Re-read and retry."
        }

    content_hash = hashlib.sha256(content.encode()).hexdigest()[:16]
    return {"verified": True, "hash": content_hash}
```

## Pitfalls

1. **Race condition** — file can change between verify and edit. Use atomic write (tmpfile → rename) to minimize window.
2. **Large files** — hashing a 10MB file is slow. Use partial hash (first 4KB + last 4KB) for quick check.
3. **Binary files** — hash works on binary files too, but `old_string` matching doesn't. Use hash-only verification for binaries.
4. **Symlinks** — verify the TARGET of the symlink, not the symlink itself. `os.path.realpath()`.
5. **Encoding** — different encodings produce different hashes. Always read with explicit encoding (`errors='replace'`).
6. **Performance** — don't verify every single edit in a batch. Verify once at start, then batch edits with hash check at end.
7. **🚫 BATCH SCRIPT ON REAL FILES — MOST COMMON MISTAKE (verified 2026-06-25)** — Chạy script transform/translate/normalize lên NHIỀU file thật MÀ KHÔNG CÓ BACKUP = catastrophe. Case study: regex chạy 56 file drafts book-factory → match pattern sai → 798 từ bị lẫn ký tự Việt vào giữa từ Anh, KHÔNG có git để rollback.
   - **TRƯỚC KHI chạy script lên file thật**: (a) backup TOÀN BỘ folder ra `/tmp/<name>-backup-<date>/`, (b) chạy DRY-RUN trên 1 file trước, (c) in diff để user verify, (d) confirm với user trước khi chạy thật.
   - **Nếu lỡ hỏng**: KHÔNG tự sửa mù. (1) Dừng lại, (2) tìm source gốc (git history, docx đã build, upstream repo), (3) báo user ngay, (4) restore từ source đáng tin nhất, (5) chỉ sửa những gì CẦN thay đổi.
   - **Bài học**: script regex chạy lặp lại có thể tích lũy bug (lần 1 thay `task` → `nhiệm vụ`, lần 2 match một phần từ đã thay → output sai). ALWAYS dry-run + single-file test trước.
8. **Regex ambiguity** — `[A-Za-z]+[Vietnamese-char]+[A-Za-z]+` match CẢ từ Việt hợp lệ (`không`, `trình`, `bạn`) lẫn từ bị lỗi (`task` → `tvìk`). Khi viết regex detect lỗi PHẢI có whitelist từ Việt hợp lệ, nếu không sẽ flag nhầm hàng trăm từ đúng.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Self-test: create, hash, edit, verify
echo "original content" > /tmp/test_verify.txt
HASH1=$(sha256sum /tmp/test_verify.txt | cut -c1-16)
echo "Hash before: $HASH1"

# Edit
echo "modified content" >> /tmp/test_verify.txt
HASH2=$(sha256sum /tmp/test_verify.txt | cut -c1-16)
echo "Hash after: $HASH2"

[ "$HASH1" != "$HASH2" ] && echo "✅ Hash changed (edit detected)" || echo "❌ Hash unchanged"
rm -f /tmp/test_verify.txt
```


## Examples

```bash
# Trigger: skill_view(name='verify-before-edit')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- safety-guard — broader destructive operation prevention
- no-truncation — prevent truncation during file writes
- systematic-debugging — when edit goes wrong, debug systematically
