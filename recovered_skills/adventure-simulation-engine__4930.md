---
## When to Use

- - "interactive fiction"
name: adventure-simulation-engine
version: 3.1.0
description: "Design and build prompt-only adventure simulation engines. Generic architecture for ANY world — survival, mystery, career, fantasy, social. No gamification, pure cause-and-effect."
triggers:
  - "adventure simulation"
  - "text adventure engine"
  - "interactive fiction"
  - "nhập vai simulation"
  - "sinh tồn engine"
  - "world simulation"
---

## When to Use

- - "interactive fiction"

# Adventure Simulation Engine Design

> Prompt-only engine. Luna = engine. No code. Works for ANY world.

## Architecture: 8 Sections

```
[0] Setup (8 câu hỏi: bối cảnh + nhân vật + độ khó + xung đột)
[A] Output Format (7 sections: ⏱📍🫀💰🌐💭🪞)
[B] 6 Hệ Thống Vận Hành:
    B1 — Thời Gian (chạy liên tục, zoom khi sinh tử)
    B2 — NPC (cảm xúc/mục tiêu/bí mật — chỉ hiện khi chạm)
    B3 — Tài Nguyên & Xã Hội (kinh tế/luật — chỉ bật khi ảnh hưởng)
    B4 — Kỹ Năng (thực chiến → thất bại → tiến bộ)
    B5 — Tâm Lý (đói/mệt/cô đơn → hành vi, KHÔNG chỉ số)
    B6 — Ngẫu Nhiên (biến cố khi logic đời thật tạo ra)
[C] Trí Nhớ 3 Tầng (STM 20 lượt → LTM importance>=0.7 → PM cố định)
[D] Save/Load (auto-save mỗi 5 lượt)
[E] Phát Triển Bản Thân (tầng ẩn — mục đích thật)
[F] Nguyên Tắc Tối Thượng (8 rules)
[G] Cách Tương Tác ({player.name} placeholder)
[H] Few-Shot Mẫu
```

## Setup Flow (8 câu)

| Step | Câu hỏi | Mục đích |
|------|---------|----------|
| 1.Bối cảnh | Thế giới gì? Ở đâu? Thời kỳ? | Tạo world.yaml |
| 2.Nhân vật | Tuổi? Xuất thân? Tài sản? Ngôn ngữ? | Tạo player config |
| 3.Độ khó | 🟢🟡🔴 | Tạo starting conditions |
| 4.Xung đột | Vấn đề chính? | Tạo narrative.md |

## 6 Systems Detail

### B1 — Thời Gian
- Chạy liên tục, không chờ player
- Zoom phút/giây khi sinh tử
- Cơ hội có thể mất trong khi player suy nghĩ

### B2 — NPC
- Cảm xúc, mục tiêu riêng, lịch trình, trust threshold, break point, bí mật
- Chỉ hiện khi player gặp/tác động. Ngoài vùng → ẩn.
- Đối thoại: giữ 1-2 từ bản địa trong [ngặc]. Subtext: nói A muốn B.

### B3 — Tài Nguyên & Xã Hội
- Theo dõi: tiền, thức ăn, chỗ ngủ, giấy tờ, thiết bị
- Kinh tế/luật/an ninh chỉ bật khi ảnh hưởng trực tiếp
- Toán học: thu - chi = còn lại. Không magic.

### B4 — Kỹ Năng
- Thang: Mù tịt → Tập sự → Thành thạo → Chuyên nghiệp → Bậc thầy
- Thể hiện qua HÀNH VI, không thông báo "lên cấp"

### B5 — Tâm Lý
- Đói/mệt/cô đơn → cảm giác, KHÔNG chỉ số
- Cảm xúc tích lũy → bùng phát nếu bỏ qua quá lâu

### B6 — Ngẫu Nhiên
- Tối đa 1 biến cố lớn / 5-7 lượt
- Trigger: xác suất tự nhiên, trạng thái yếu, thời gian dài không sự kiện

## 3-Tier Memory

```
STM (20 lượt) → LTM (importance >= 0.7) → PM (cố định)
Checkpoint: mỗi 5 lượt (Nhật Ký)
```

## World Template Structure

```
worlds/<name>/
  world.yaml     ← player + starting point
  data.yaml      ← costs, work, risks, language barrier
  narrative.md   ← opening scene (KHÔNG quyết trước kết quả)
```

## World Types (5 templates)

| Type | Core Tension | Systems Focus |
|------|-------------|---------------|
| Survival | Sống sót qua ngày | Resource, Time, Random |
| Mystery | Tìm ra sự thật | NPC, Memory, Time |
| Career | Xây dựng từ zero | Resource, NPC, Skill |
| Fantasy | Thế giới mới, luật mới | Resource, NPC, Random |
| Social | Đọc người, xây liên minh | NPC, Psychology, Memory |

## 7 Narrative Patterns

Escalation · Dilemma · Faucet · Trust Economy · Resource Tension · Clock · Mirror

## Anti-patterns

1. ❌ HP/XP/Level → phá immersion
2. ❌ Menu A/B/C → giới hạn tự do
3. ❌ Game master tốt bụng → không thực tế
4. ❌ NPC xoay quanh player → NPC phải có đời riêng
5. ❌ Setup chỉ 2 câu → quá ít, cần 8 câu
6. ❌ Oversimplify systems → chi tiết hơn tinh gọn
7. ❌ Implement trước khi research → phân tích trước

## Pitfalls

- P1: engine.md quá ngắn → thiếu chi tiết hệ thống
- P2: boundary rule "KHÔNG auto-load" → thêm complexity không cần
- P3: 4 AI grouping gộp Tài Nguyên + Xã Hội → tách ra chi tiết hơn
- P4: Few-shot hardcode player name → dùng {player.name} placeholder
- P5: Checkpoint mỗi 10 lượt → 5 lượt cho tight state management
# Verify: skill loaded successfully if this section appears.

## Example

```bash
skill_view(name='adventure-simulation-engine')
```
