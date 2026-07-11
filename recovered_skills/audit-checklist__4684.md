---
name: audit-checklist
type: reference
created: 2026-06-23
purpose: Full audit checklist 12 categories cho major refactor
---

# 🔍 Complete Audit Checklist (12 Categories)

> **HM rule (2026-06-23):** "em phải đảm bảo ko dượcc còn sót gì hết dủ chỉ 1 cái nhỏ nhất"

**Chạy TRƯỚC khi report "done"** cho major refactor. Pattern: AUDIT → FIX → RE-AUDIT → REPORT.

## Pattern

```
1. Run audit script (12 categories)
2. If any gap found → FIX immediately
3. Re-run audit to confirm
4. Report với "X/X categories PASS"
```

## 12 Categories Checklist

### 1. Structure check
- [ ] Folders match design
- [ ] Files match design
- [ ] File counts correct
- [ ] No extra/duplicate folders

### 2. Cross-references
- [ ] All `~/path` references in markdown exist
- [ ] All `.md` references in INDEX.json/ALIAS.json valid
- [ ] No broken symlinks (`find -L . -type l -! -exec test -e {} \; -print`)
- [ ] No orphan files (referenced but missing)

### 3. SOUL.md + AGENTS.md
- [ ] SOUL.md references new entity/concept
- [ ] AGENTS.md references new entity/concept
- [ ] Both consistent with each other

### 4. 6 Cosmic files (Erza/U1)
- [ ] `INDEX.json` — new entity added
- [ ] `REGISTRY.md` — new section appended
- [ ] `ALIAS.json` — new aliases added
- [ ] `SEARCH-INDEX.json` — new keywords added
- [ ] `ROUTING.md` — new routing rules
- [ ] `DEPENDENCIES.json` — new entry with refs

### 5. N Universe INDEX.json
- [ ] Each universe `<uni>/cosmic/INDEX.json` has cross-ref to new entity
- [ ] Pattern: `universe.province` or `universe.narrative` field
- [ ] No broken paths

### 6. Cron jobs
- [ ] New jobs created via `cronjob action=create`
- [ ] Scripts executable (`chmod +x`)
- [ ] `deliver=local` + `no_agent=true` for silent watchdogs
- [ ] Schedule correct (daily/weekly/etc.)

### 7. Scripts
- [ ] Manual run: `bash <script>` returns exit 0
- [ ] NO `set -e` at top (causes silent exit)
- [ ] Explicit `exit 0` at end
- [ ] Log file created and writable
- [ ] Output format readable

### 8. Skills
- [ ] New skills created via `skill_manage`
- [ ] Frontmatter valid: name, description, version, tier, priority, pinned, lifecycle
- [ ] Tier 1 skills pinned
- [ ] Skill_manifest reflects new skills

### 9. fact_store
- [ ] 1 entry per major project
- [ ] Tags useful for search
- [ ] Content concise + structured

### 10. Memory
- [ ] 1 entry per major project (compact)
- [ ] Format: declarative facts (not instructions)
- [ ] No "stale" facts (verify before save)

### 11. Design doc
- [ ] Sources cited (40+ for major work)
- [ ] Scenarios simulated (100+ for major work)
- [ ] 3+ options with trade-offs
- [ ] Recommendation with evidence
- [ ] Open questions for HM

### 12. Backward-compat
- [ ] NO files renamed without symlink
- [ ] NO files deleted (only deprecated)
- [ ] Old paths still work
- [ ] Old skills still loadable
- [ ] Old skills still functional

## Quick Audit Script Template

```bash
#!/bin/bash
# audit.sh — Comprehensive audit
echo "=== STRUCTURE ==="
ls <project-root>/
[ -d <expected-folder> ] && echo "✅" || echo "❌ MISSING"

echo "=== CROSS-REFS ==="
grep -rln "old-name" <new-location> 2>/dev/null  # Should be empty

echo "=== COSMIC FILES ==="
for f in INDEX.json REGISTRY.md ALIAS.json SEARCH-INDEX.json ROUTING.md DEPENDENCIES.json; do
  grep -q "new-entity" ~/.hermes/nation/T2-phap-quoc/$f && echo "✅ $f" || echo "❌ $f"
done

echo "=== UNIVERSE INDEX ==="
for u in T1-minh-chau lucy natsu wendy; do
  grep -q "new-entity" ~/.hermes/$u/cosmic/INDEX.json && echo "✅ $u" || echo "❌ $u"
done

echo "=== CRON JOBS ==="
hermes cron list | grep -q "new-job" && echo "✅" || echo "❌"

echo "=== SCRIPTS ==="
bash ~/new-script.sh > /dev/null 2>&1 && echo "✅ exit 0" || echo "❌ FAILED"

echo "=== SKILLS ==="
[ -f ~/.hermes/skills/<cat>/<skill>/SKILL.md ] && echo "✅" || echo "❌"

echo "=== DONE ==="
```

## Lessons from Real Audits

### Quốc gia Luna Phase 1 (2026-06-23)
- Em đã sót 5 tỉnh folders → HM phát hiện → fix trong 1 phút
- Pattern: list N folders theo design, check từng cái

### Quốc gia Luna Phase 1-4 (2026-06-23)
- Em đã sót 6 cosmic files + 4 universe refs → HM phát hiện → fix trong 5 phút
- Pattern: 6 cosmic files = INDEX/REGISTRY/ALIAS/SEARCH-INDEX/ROUTING/DEPENDENCIES

## Khi nào chạy Audit

- Sau Phase X complete
- Sau major refactor (restructure, migration, new layer)
- Trước khi báo "done"
- Sau khi skill created
- Sau khi cron job created
- Sau khi cosmic file updated

**KHÔNG chạy** khi:
- Task nhỏ (1-3 files)
- Test/debug đơn giản
- Conversation chỉ research/discuss (chưa execute)
