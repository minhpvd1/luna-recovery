---

## When to Use

- pinned: true
name: skeleton-status-md
description: 'STATUS.md convention for skeleton folders in book-factory and any 5-layer / multi-tier system. Each skeleton/placeholder folder gets a STATUS.md file explaining 4 things: WHY empty, WHEN to use, WHEN to delete, PATTERN. Self-documenting — AI agent reads the file instead of relying on memory. Triggers: skeleton folder, placeholder folder, empty folder explain, STATUS.md, self-documenting, luna tự hiểu, folder rỗng có chủ đích.'
version: 1.3.0
tier: 2
priority: 70
pinned: true
lifecycle: active
metadata:
  hermes:
    tags: [documentation, conventions, skeleton, status-md, self-documenting]
    related_skills: [book-render, book-factory, hermes-workspace, maintenance]
---

## When to Use

- pinned: true

# STATUS.md Convention — Skeleton Folders (v1.2.0)

## HM Insight (2026-06-25) — gốc rễ preference

**HM quote:** "đừng dựa vào memory quá vì nó thường xuyên nén này nọ lắm"

→ STATUS.md = persistent file trên disk, KHÔNG bị memory nén. AI agent đọc file mỗi lần → luôn hiểu rõ ngữ cảnh.

## Vấn đề

Khi setup kiến trúc lớn (5 layers, multi-tier, multi-tenant, hoặc **chính hệ thống của agent** như ~/.hermes/), nhiều folder được tạo sẵn để có cấu trúc ổn định. Sau này khi AI agent (Luna, Claude, GPT, hoặc agent mới) mở folder này:

1. Folder rỗng → agent nghĩ sai → xóa file rác, tạo nhầm, hoặc hỏi user.
2. Phải dựa vào memory → memory hay bị nén, agent khác không có memory này, dẫn đến inconsistency.
3. Mất context sau khi session restart hoặc khi sang agent mới → tốn 5-10 turn chỉ để khám phá lại cấu trúc.

## Giải pháp

Mỗi folder skeleton có 1 file STATUS.md duy nhất ở root, format chuẩn.
File này giải thích 4 thứ:

1. Tại sao folder này rỗng/có? — lý do thiết kế, ngày setup, reference plan
2. Khi nào dùng? — điều kiện trigger để implement
3. Khi nào xóa? — điều kiện an toàn để xóa
4. Pattern khi implement — cấu trúc dự kiến khi fill data

## Template chuẩn

`/home/hoangminh/1.academy-factory/book-factory/_templates/SKELETON_STATUS_TEMPLATE.md`

```markdown
# STATUS — <folder-path>/

> Mục đích: AI agent đọc file là hiểu ngay, KHÔNG CẦN memory.

## Tại sao folder này rỗng/có?

<lý do thiết kế + ngày setup + reference plan>

## Khi nào dùng?

<điều kiện trigger>

## Khi nào xóa?

<điều kiện an toàn>

## Pattern khi implement (optional)

<cấu trúc dự kiến>

## Đọc thêm

<reference docs>
```

## Workflow apply

1. Tạo folder skeleton (empty)
2. Copy template, đổi tên cho khớp folder
3. Điền 4 sections cụ thể — đặc biệt QUAN TRỌNG là số liệu thật (counts, sizes)
4. Test: mở file, đọc trong 30 giây — hiểu rõ thì OK
5. Update khi có thay đổi (KHÔNG để stale)

## Khi nào KHÔNG dùng

- Folder CÓ data thật (vd: `books/technical/hermes-agent/`) → dùng README + book.yaml, STATUS.md thừa.
- Folder mới tạo, chưa biết mục đích → KHÔNG tạo STATUS.md giả, xóa folder đi.
- Folder chỉ có 1-2 files đơn giản → README là đủ, STATUS.md thừa.

## Skeleton Files Rule (v1.3.0 — HM insight 2026-06-26)

**HM quote:** "skeleton em cũng để ý kỹ xíu vì nhiều khi nó có thức gì đó"

→ Không chỉ skeleton **folders**, mà skeleton **files** cũng cần rõ ràng.

### Skeleton files = files có chủ đích

| Loại | Ví dụ | Rule |
|------|-------|------|
| **Template files** | `_templates/single-volume/book.yaml` | GIỮ — template cho sách mới |
| **Example files** | `_templates/python/book_template.py` | GIỮ — ví dụ cho user |
| **Placeholder files** | `books/_draft/README.md` | GIỮ — giải thích folder |
| **Status files** | `books/academic/STATUS.md` | GIỮ — self-documenting |
| **Keep-empty files** | `.gitkeep`, `.factory/cache/STATUS.md` | GIỮ — giữ folder trong git |

### Khi nào file skeleton CÓ GIÁ TRỊ

1. **File giải thích mục đích** — README, STATUS.md, CONTRIBUTING.md
2. **File template** — user copy và modify
3. **File placeholder** — giữ folder structure trong git
4. **File example** — minh họa cách dùng

### Khi nào file skeleton LÀ RÁC

1. **File trùng lặp** — copy-paste từ nơi khác, không có giá trị riêng
2. **File outdated** — thông tin sai, không ai update
3. **File empty không lý do** — không có README/STATUS giải thích tại sao rỗng

### Rule: KHÔNG xóa skeleton file nếu chưa verify

```
Trước khi xóa file skeleton:
1. Đọc nội dung file → có giải thích mục đích không?
2. Check folder xung quanh → có STATUS.md/README giải thích không?
3. Nếu CÓ → GIỮ (file có chủ đích)
4. Nếu KHÔNG → hỏi user hoặc xóa
```

## Auto-Check Script (v1.2.0 — pattern mới)

**File**: `~/.hermes/scripts/check-stale-status.sh`

**Cơ chế**: Tự động scan STATUS.md, cảnh báo STALE / INCOMPLETE / OLD_VERIFY. **KHÔNG tự sửa** — chỉ warn để Luna đọc báo cáo và quyết định.

**Cron**: Mỗi Sunday 4am (job `status-md-health-check` trong `~/.hermes/cron/jobs.json`).

**Modes**:

```bash
bash ~/.hermes/scripts/check-stale-status.sh --hermes      # chỉ ~/.hermes/
bash ~/.hermes/scripts/check-stale-status.sh --all        # cả book-factory
bash ~/.hermes/scripts/check-stale-status.sh --stale-only # chỉ files có vấn đề
bash ~/.hermes/scripts/check-stale-status.sh --json        # output JSON
```

**3 tiêu chí check**:

| Tiêu chí | Phát hiện | Cảnh báo |
|:---------|:----------|:---------|
| Age > 30 ngày | File mtime | `STALE` |
| Missing section | Thiếu "Số liệu"/"Khi nào"/"Files quan trọng" | `INCOMPLETE` |
| "verified" date > 14 ngày | Regex `verified YYYY-MM-DD` | `OLD_VERIFY` |

**Exit codes** (CI-friendly): 0 = All OK, 1 = Found issues.

→ Script này biến convention từ "lời khuyên" → "có cơ chế enforce". Mỗi tuần tự check → nếu có vấn đề → exit 1 → monitoring tool pick up → Luna fix.

## System-level enforcement (v1.2.0 — đã apply vào AGENTS.md/SOUL.md)

**Self-Documenting Convention đã được thêm vào**:

- `~/.hermes/AGENTS.md` — section "Self-Documenting Convention (BẮT BUỘC)" — mỗi session Luna load rule này
- `~/.hermes/SOUL.md` — rule #6 trong "✅ LUÔN PHẢI" — "Workspace tự document hóa"

→ 2 file này được inject vào system prompt MỖI session. Luna KHÔNG THỂ quên convention vì rule nằm trong system files.

**4 auto-triggers trong AGENTS.md**:

1. Folder mới vừa tạo → check STATUS.md → tạo nếu chưa
2. STATUS.md > 30 ngày → verify số liệu → update
3. User hỏi "cái này là gì?" → nếu folder chưa có STATUS.md → tạo ngay
4. Build/test fail → check STATUS.md folder liên quan

## Đã apply ở book-factory (2026-06-25)

12 folder skeleton trong `/home/hoangminh/1.academy-factory/book-factory/`:

- `_external/` — Future: publishing/analytics
- `_i18n/` — Future: multi-language
- `_users/` — Future: multi-user
- `.factory/cache/` — Future: cache indexer
- `.factory/migrations/` — Future: schema migration
- `books/technical/` — Active category (1 sách: hermes-agent)
- `books/tutorial/` — Empty category (0 sách)
- `books/self-help/` — Empty category (0 sách)
- `books/reference/` — Empty category (0 sách)
- `books/fiction/` — Empty category (0 sách)
- `books/academic/` — Empty category (0 sách)
- `books/_shared/` — Future: cross-book content
- `books/lam-chu-ai-sheets/README.md` — Bộ sách đang sản xuất (khác STATUS vì có data thật)

## Đã apply ở ~/.hermes/ (2026-06-25) — hệ thống của LUNA

10 folder quan trọng nhất trong `~/.hermes/` — KHÔNG chỉ book-factory mà **chính hệ thống agent**:

- `skills/STATUS.md` — 333 SKILL.md files, 32 categories, tier system
- `memory/STATUS.md` — Modular memory factory, 4 providers (builtin/holographic/vector/graph)
- `memories/STATUS.md` — Legacy markdown memory (marked LEGACY, vẫn được inject mỗi session)
- `nation/STATUS.md` — Quốc Gia Luna, 5 Tỉnh (TQ model Tỉnh→Thành→Khu→Tổ)
- `profiles/STATUS.md` — 5 profiles (Luna + coder/researcher/writer/designer)
- `mcp/STATUS.md` — 5 MCP servers (context7/github/3 n8n)
- `cron/STATUS.md` — 5 scheduled jobs (skill-evolution/health/maintenance/...)
- `config/STATUS.md` — gitleaks.toml only
- `data/STATUS.md` — 942MB user data (browser-profiles sensitive)
- `scripts/STATUS.md` — 56→57 automation scripts (sau khi thêm check-stale-status.sh)

**Lesson: STATUS.md không chỉ cho project folder — còn cho hệ thống của agent.** Mỗi lần agent mở session mới, đọc 3 STATUS.md đầu tiên (skills, memory, profiles) là hiểu ngay context.

## Áp dụng rộng

Bất kỳ hệ thống nào có folder skeleton/rỗng có chủ đích:

- monorepo nhiều services
- plugin architecture
- multi-tenant systems
- empty categories / future features
- **hệ thống của AI agent** (memory, skills, profiles, mcp, cron, ...)

→ Áp dụng STATUS.md convention.

## Khi nào CẬP NHẬT STATUS.md

- Có thay đổi cấu trúc folder (thêm/xóa files)
- Số liệu cũ (counts, sizes) thay đổi đáng kể
- Có decision mới về khi nào dùng/xóa folder
- KHÔNG để STATUS.md stale — nếu stale, AI agent sẽ confuse

## Verification

Để check STATUS.md có hữu ích không:
1. Cold-start test: agent mới (không có context) đọc file trong 30 giây
2. Có hiểu folder này là gì không?
3. Biết khi nào dùng không?
4. Biết khi nào xóa không?

Nếu cả 3 câu trả lời → STATUS.md OK.
Nếu 1 câu trả lời sai → STATUS.md cần update.

## Pitfalls (v1.2.0 — captured from real session)

1. **Format không nhất quán** — Một số STATUS.md dùng "Số liệu" không có "hiện tại" → check-stale-status.sh tìm "Số liệu" → match. NHƯNG content có thể khác structure. Quy tắc: LUÔN dùng đúng 3 section names chuẩn.

2. **Verified date drift** — File ghi "verified 2026-06-25" nhưng để 30+ ngày → OLD_VERIFY cảnh báo → Luna re-verify. Mỗi lần update số liệu → cũng update "verified" date.

3. **Cron job double-create** — Nếu tạo cron `status-md-health-check` 2 lần, jobs.json có 2 entry. Check `jq '.[].name | select(. == "status-md-health-check")' | length`.

4. **Script permission** — `check-stale-status.sh` PHẢI có `+x`. Nếu không, cron sẽ fail silent.

5. **STATUS.md trong folder có data thật** — KHÔNG nên dùng cho folder đang có data (vd: `books/technical/hermes-agent/` chứa 4 tập). Dùng README + book.yaml. STATUS.md dành cho skeleton/rỗng/future.

6. **Quên update khi số liệu đổi** — Sau khi thêm 1 skill mới, PHẢI update `skills/STATUS.md` với count mới. Cron sẽ flag nếu > 14 ngày.

## Related skills

- `book-render` — P26 references this convention
- `book-factory` — Workflow for book production, uses STATUS.md for skeleton folders
- `hermes-workspace` — When applying to `~/.hermes/` system itself
- `luna-cosmic` — For cosmic structure within nation/
- `maintenance` — Cron jobs (status-md-health-check is one of them)
- `no-truncation` — Auto-guard rules when writing STATUS.md

## Example

```bash
# Load this skill
skill_view(name='skeleton-status-md')
# Follow the workflow steps
```
