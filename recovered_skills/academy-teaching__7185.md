---
name: academy-teaching
description: "Manage Academy learning system — teach HM by phase, track progress, manage knowledge base. Includes tutoring principles (analogies, knowledge checks, never rush). For educational content planning, teaching, and progress tracking. Triggers on 'học', 'bài', 'phase', 'academy', 'trình bày', 'dạy'."
version: 1.1.0
tags: [academy, teaching, learning, progress-tracking, phase-based]
triggers:
  - "học"
  - "bài"
  - "phase"
  - "academy"
  - "trình bày"
  - "roadmap"
  - "tiến độ"
  - "hoàn thành"
  - "dạy"
tier: 3
priority: 50
pinned: false---
- Trình bày bằng ví von đời thường (HM không phải technical)
- Dùng ví dụ thật từ Hermes Agent
- Cuối bài: hỏi "Anh nắm chưa?" + câu hỏi kiểm tra
- KHÔNG tự chuyển bài tiếp — chờ anh nói "tiếp" hoặc tên bài tiếp
- Trình bày chi tiết hơn: bản chất → cách hoạt động → ví dụ → so sánh
- Thêm bảng so sánh, sơ đồ ASCII
- Liên hệ với Hermes Agent cụ thể
- Có thể dài — HM muốn hiểu SÂU
- Theo PHASE (không theo từng bài lẻ)
- Hiển thị: phase nào có gì, đã hoàn thành gì, còn gì
- Format: ✅/⬜ cho từng bài + % cho phase
- Ví dụ: "Phase 1: 13/13 = 100% ✅"
- ROADMAP = định hướng chung (không cứng nhắc)
- PROGRESS = theo PHASE + có cấu trúc bên trong
- Mỗi phase có danh sách bài + trạng thái ✅/⬜
- HM said: "từ từ nhưng phải nhuần nhuyễn nắm chắc từng bước"
- One topic at a time, go deep
- When HM says "tiếp tục" = continue current topic, NOT jump to next
- When HM says "chưa vội" = stop, slow down, review
- Always use daily life analogies before technical explanation
- Vietnamese-specific examples (phở, quán ăn, xe máy, etc.)
- HM is non-technical — avoid jargon, use ví von đời thường
- After presenting a concept, ask HM to explain it back
- Use: "Theo anh, [question]?"
- Don't just ask yes/no — ask for understanding
- If HM doesn't understand → explain differently, don't repeat same way
- HM says "trình bày sâu" → expand significantly
- Add: internal mechanisms, step-by-step processes, real-world applications
- Add: cạm bẫy (pitfalls), so sánh (comparisons), % ratings
- Always relate concepts back to Hermes Agent
- Show how the concept applies in practice
- Use Hermes as the primary example when possible
---


## When to Use

- - "học"

# Academy Teaching — Quản lý hệ thống học tập

## When to use

Khi HM muốn học, dạy, kiểm tra tiến độ, hoặc quản lý nội dung Academy.

## Quy trình

### 1. Khi HM muốn học 1 topic

### 2. Khi HM muốn "đi sâu" vào topic

### 3. Khi trình bày tiến độ

### 4. Khi cập nhật ROADMAP/PROGRESS

## Teaching Principles (from teaching-tutoring)

### NEVER RUSH

### ANALOGIES FIRST

### KNOWLEDGE CHECK AFTER EACH SECTION

### GO DEEP WHEN ASKED

### CONNECT TO HERMES

### Teaching Format
```
## 📖 [Topic Name]
**Phase X: [Phase name] · G[X]-[name]**

## When to Use

- - "học"
[Analogy/ví dụ đời thường]
[Technical explanation with visual ASCII]
[Real-world application]
[Connection to Hermes Agent]
---

## When to Use

- - "học"
[Knowledge check question]
```

### Don't Quiz Like a Teacher
- For exam prep, HM wants to TỰ TRÌNH BÀY first, then Luna shows full answer
- KHÔNG hỏi "có mấy nhánh?" kiểu kiểm tra
- Pattern: user presents → Luna shows original answer → user compares → repeat
- Chi tiết: exam-answer-creation references/training-protocol-pattern.md

## Rules

### ⚠️ ACADEMY_CÓ_ÍCH — QUY TẮC BẮT BUỘC
- **KHÔNG tự lưu** vào Academy_có_ích
- **CHỈ lưu khi HM kêu** rõ ràng: "lưu cái này", "lưu ... đi em"
- Nếu lỡ tự lưu → xóa ngay khi HM phát hiện
- File trong Academy_có_ích = thông tin HM thấy CÓ ÍCH, không phải mọi thứ Luna trình bày

### ⚠️ TEACHING PACE
- KHÔNG tự chuyển bài khi chưa được phép
- Chờ HM nói "tiếp", "đi tiếp", hoặc tên bài tiếp theo
- Học đến đâu, hiểu SÂU đến đó — không vội
- Khi HM nói "nắm chắc" = dừng lại, hỏi lại, ôn lại

### ⚠️ STRUCTURE
- Tổ chức theo PHASE (không theo từng bài lẻ)
- Mỗi phase có danh sách bài bên trong (cấu trúc)
- ROADMAP = định hướng. Luna tự quyết chi tiết khi dạy.
- Anh muốn thêm/bớt/sâu hơn → OK hết

## Pitfalls

1. **Auto-save vào Academy_có_ích:** HM đã sửa 3 lần. PHẢI chờ anh kêu. Nếu lỡ → xóa ngay.
2. **Tổ chức theo bài lẻ:** HM muốn theo PHASE có cấu trúc bên trong, KHÔNG phải danh sách 62 bài riêng lẻ.
3. **Tự chuyển bài:** HM muốn học từ từ, nắm chắc. KHÔNG tự ý "Bài tiếp theo là..." khi chưa được phép.
4. **Sai số lượng bài:** ROADMAP ghi "86 bài" nhưng chỉ có 62. PHẢI kiểm tra trước khi ghi.
5. **Trình bày quá ngắn khi HM muốn sâu:** Khi anh nói "trình bày sâu" hoặc "đi sâu" → trình bày chi tiết, nhiều ví dụ, bảng so sánh.
- **Encoding issues** — UTF-8 vs locale encoding. Always specify encoding explicitly in file operations.
- **Concurrent edits** — lock files before writing. Use file locks or version control.

## Progress Display Format

```
 PHASE 1: Foundation        13/13  ████████████████████   100% ✅
 PHASE 2: Hermes Core        0/12  ░░░░░░░░░░░░░░░░░░░░   0%
 PHASE 3: Practical          0/20  ░░░░░░░░░░░░░░░░░░░░   0%
```

## Teaching Style

- Ngôn ngữ đời thường (HM không phải technical)
- Ví von từ đời sống (phở, xe đạp, bàn làm việc)
- Ví dụ thật từ Hermes Agent
- Bảng so sánh đơn giản (%, ✅/❌)
- 1 câu insight cuối mỗi bài
- Hỏi lại để kiểm tra hiểu

## Academy Structure

```
~/Academy/
├── ROADMAP.md          ← Định hướng chung
├── PROGRESS.md         ← Theo PHASE + cấu trúc bên trong
├── S1-foundation/
├── S2-hermes-core/
├── S3-practical/
├── S4-advanced/
├── S5-ai-knowledge/
├── S6-workflow/
├── S7-edge-cases/
└── S8-mastery/

~/Academy_có_ích/
├── README.md           ← Quy tắc: chỉ lưu khi anh kêu
└── S1-foundation/      ← Nội dung HM thấy có ích
```

## Verification

After completing the task:

1. Check output matches expected format
2. Verify no errors in logs/console
3. Test edge cases if applicable
4. Confirm user requirements met

## Integration

- Works with terminal tool for execution
- Can combine with web_search for research
- Use execute_code for multi-step workflows


## Examples

```bash
# Trigger: skill_view(name='academy-teaching')
# Category: productivity
# Follow numbered steps, verify after each major step
```

## Cross-References

- simulate — verify before deploy
- brainstorm — plan before execute
- luna-upgrade — for systematic upgrades

## Pitfalls



