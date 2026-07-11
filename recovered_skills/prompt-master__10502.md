---
name: prompt-master
version: 1.7.0
description: "Prompt engineering mastery — 12 templates, 37 anti-patterns, 5 safe techniques. Generates optimized prompts for ANY AI tool."
triggers:
  - "viết prompt"
  - "tạo prompt"
  - "sửa prompt"
  - "prompt cho"
  - "write prompt"
  - "fix prompt"
  - "improve prompt"
  - "gem gemini"
  - "tạo gem"
  - "system instruction"
  - "custom gem"
---

# Prompt Master — Luna Edition

> Tạo prompt tối ưu cho BẤT KỲ AI tool nào. Zero token lãng phí.

Source: github.com/nidhinjs/prompt-master (9,858 ⭐, MIT)

## Khi nào dùng

### TỰ ĐỘNG (không cần trigger)
Luna TỰ ĐỘNG load skill khi:
- Task phức tạp (multi-step, cần structure)
- Tạo output cho audience cụ thể (email, proposal, docs)
- Cần format cụ thể (JSON, XML, markdown)
- Cần tránh hallucination (factual tasks)
- Cần optimize token (compress prompt)
- Tạo skill mới (structure + examples)
- Viết code phức tạp (architecture, design)
- Research sâu (multi-source synthesis)

### USER TRIGGER (HM kêu)
- "viết prompt cho [AI tool]"
- "sửa prompt này"
- "tạo prompt cho Cursor/Midjourney/GPT"
- "prompt cho [anything]"

### LUNA TỰ QUYẾT
Luna phân tích task → nếu benefit từ prompt template → tự dùng.
KHÔNG cần hỏi HM. KHÔNG cần trigger keyword.
Ưu tiên: SOUL.md rules trước → prompt-master khi cần thêm structure.

## 7 bước tạo prompt

1. **Phát hiện tool đích** — Claude, GPT, Cursor, Midjourney...
2. **Trích xuất 9 chiều intent** — Task, Target, Output, Constraints, Input, Context, Audience, Success, Examples
3. **Hỏi tối đa 3 câu** nếu thiếu info quan trọng
4. **Chọn template phù hợp** (12 templates)
5. **Áp dụng kỹ thuật an toàn** (5 techniques)
6. **Kiểm tra token efficiency** — bỏ từ thừa
7. **Giao prompt hoàn chỉnh** — 1 block copyable

## 12 Prompt Templates

Chọn theo task type:

| # | Template | Dùng cho | Format |
|---|----------|----------|--------|
| A | RTF | Task nhanh 1-shot | Role + Task + Format |
| B | CO-STAR | Business writing | Context + Objective + Style + Tone + Audience + Response |
| C | RISEN | Dự án phức tạp | Role + Instructions + Steps + End goal + Narrowing |
| D | CRISPE | Sáng tạo, brand | Capacity + Role + Insight + Statement + Personality + Experiment |
| E | Chain of Thought | Toán, logic, debug | Step-by-step reasoning |
| F | Few-Shot | Output có cấu trúc | 2-5 examples mẫu |
| G | File-Scope | Cursor, Windsurf, Copilot | File path + function + change description |
| H | ReAct + Stop | Agent (Claude Code, Devin) | Task + allowed actions + stop conditions |
| I | Visual Descriptor | Midjourney, DALL-E, SD | Subject + style + mood + lighting + params |
| J | Reference Image Edit | Chỉnh sửa ảnh | Reference + edit description + constraints |
| K | ComfyUI | Node-based image | Positive/negative prompt split |
| L | Decompiler | Phân tích prompt có sẵn | Break down + adapt + simplify |

## 5 Safe Techniques (khi cần)

1. **Role Assignment** — Gán vai trò chuyên gia → calibrate depth/vocabulary
2. **Few-Shot Examples** — 2-5 examples khi cần format consistency
3. **XML Structural Tags** — `<context>`, `<task>`, `<constraints>` cho Claude
4. **Grounding Anchors** — Anti-hallucination rules cho factual tasks
5. **Chain of Thought** — Step-by-step cho logic tasks (KHÔNG dùng với o1/o3/R1)

## 37 Credit-Killing Patterns (tránh!)

### Task Patterns (7)
1. ❌ "help me with my code" → ✅ "Refactor getUserData() to use async/await"
2. ❌ "explain AND rewrite" → ✅ Split: explain first, rewrite second
3. ❌ "make it better" → ✅ "Done when passes unit tests + handles null"
4. ❌ "do whatever it takes" → ✅ Explicit allowed + forbidden actions
5. ❌ "it's broken, fix everything" → ✅ "TypeError on line 43 when user is null"
6. ❌ "build my entire app" → ✅ Break into 3 prompts: scaffold → feature → polish
7. ❌ "the other thing we discussed" → ✅ Always restate full task

### Context Patterns (6)
8. ❌ "continue where we left off" → ✅ Include Memory Block
9. ❌ "write a cover letter" → ✅ "PM role at B2B fintech, 2yr SWE..."
10. ❌ Forgotten stack → ✅ Always include tech choices
11. ❌ "what do experts say?" → ✅ "Cite only certain sources"
12. ❌ "write for users" → ✅ "Non-technical B2B buyers, decision-maker"
13. ❌ No prior failures → ✅ "I tried X, failed because Y"

### Format Patterns (6)
14. ❌ "explain this" → ✅ "3 bullets, 20 words each, summary on top"
15. ❌ "write a summary" → ✅ "Exactly 3 sentences"
16. ❌ No role → ✅ "You are a senior backend engineer"
17. ❌ "make it professional" → ✅ "Monochrome, 16px font, 24px line-height"
18. ❌ No negative prompts (image) → ✅ "no watermark, no blur, no extra fingers"
19. ❌ Prose for Midjourney → ✅ "subject, style, mood, --ar 16:9 --v 6"

### Scope Patterns (6)
20. ❌ "fix my app" → ✅ "Fix only login validation in src/auth.js"
21. ❌ "build a React component" → ✅ "React 18, TS strict, no external libs"
22. ❌ No stop condition → ✅ Explicit stop + checkpoint after each step
23. ❌ "update login function" → ✅ "Update handleLogin() in src/pages/Login.tsx"
24. ❌ Wrong template → ✅ Match template to tool
25. ❌ Pasting entire codebase → ✅ Scope to relevant function/file

### Reasoning Patterns (5)
26. ❌ CoT on o1/o3/R1 → ✅ They think internally, CoT degrades
27. ❌ "think step by step" (vague) → ✅ Specific reasoning chain
28. ❌ Tree of Thought (single prompt) → ✅ Real parallel execution needed
29. ❌ Mixture of Experts (single pass) → ✅ External routing needed
30. ❌ Prompt chaining (layered) → ✅ Compounds fabrication risk

### Meta Patterns (7)
31. ❌ "be creative" → ✅ Specific creativity constraints
32. ❌ "use best practices" → ✅ Name the specific practices
33. ❌ "optimize this" → ✅ "Reduce time complexity from O(n²) to O(n log n)"
34. ❌ "make it production-ready" → ✅ Specific production criteria
35. ❌ "add error handling" → ✅ "Handle null input, network timeout, auth expiry"
36. ❌ "write tests" → ✅ "Unit tests for edge cases: empty array, null, overflow"
37. ❌ "document this" → ✅ "JSDoc for public API, README with usage examples"

## Tool Routing

Khi biết tool đích → áp dụng tool-specific tips:

**Claude 4.x**: Be explicit. XML tags help. Don't over-engineer. Specify output format.
**GPT-4o/5**: System message for role. Temperature matters. Structured output.
**Cursor/Windsurf**: File-Scope template. Reference specific files + lines.
**Claude Code**: ReAct template. Stop conditions. Checkpoint output.
**Midjourney**: Comma-separated. Parameters at end. Negative prompts.
**DALL-E 3**: Prose description. Text exclusion. Edit vs generate.
**Stable Diffusion**: Weight syntax `(word:1.3)`. CFG guidance. Mandatory negative.
**Sora/Runway**: Camera movement. Duration. Cut style.

## Gemini Gem Patterns

Khi tạo custom Gem cho Google Gemini → load `references/gemini-gem-patterns.md`.
Covers: silent persona, 5-layer anti-hallucination, structured JSON output, self-verification, edge case handling, 55+ scenario test methodology.

## Luna-Specific Usage (tự dùng cho chính mình)

Khi Luna làm việc, TỰ ĐỘNG áp dụng:

### Task Phức Tạp
- Multi-step workflow → RISEN template (Role + Instructions + Steps + End goal + Narrowing)
- Cần structure rõ ràng → CO-STAR template
- Logic/debug → Chain of Thought

### Output Cho Audience
- Email, proposal → CO-STAR (Context + Objective + Style + Tone + Audience + Response)
- Documentation → RTF (Role + Task + Format)
- Tutorial → CO-STAR với audience = "beginner"

### Factual Tasks
- Research → Grounding Anchors (anti-hallucination)
- Data analysis → Chain of Thought + source citation
- Technical explanation → Role Assignment + specificity

### Token Optimization
- Prompt dài → compress (remove redundancy, filler)
- Multi-turn → Memory Block (preserve context)
- Complex output → Few-Shot (2-5 examples)

### Skill Creation
- Tạo skill mới → RISEN template cho structure
- Update skill → File-Scope template
- Documentation → CO-STAR template

### Code Tasks
- Architecture → RISEN (multi-step planning)
- Debugging → Chain of Thought
- Refactoring → Before/after comparison
- Testing → Few-Shot test cases

## Output Format

Luôn giao:
1. 1 block prompt copyable
2. 🎯 Target: [tool name]
3. 💡 1 câu giải thích tối ưu gì
4. Setup steps (nếu cần, 1-2 dòng)

## Prompt Library (Scaling Up)

Khi cần tổ chức prompts ở quy mô lớn (50+), load skill `prompt-library`.
prompt-master = tạo 1 prompt tối ưu. prompt-library = tổ chức cả thư viện prompts (100+ files, 9 sections, quality scoring, gap analysis).

## Building a Prompt Library

When user wants a full prompt collection (not just one prompt) → load `references/prompt-library-creation.md`. Covers: 9-section architecture, 4-phase build workflow, enrichment pattern (thin → full), pitfall prevention.

## Consumer AI Persona Optimization

Khi user muốn optimize ChatGPT/Gemini/Qwen/Claude persona settings (custom instructions, saved memory, response style) → load skill `ai-persona_customizer`. KHÔNG phải prompt-master territory — đó là optimize EXISTING text, không tạo prompt mới.

## Gamification Prompt Design

Khi tạo prompt cho game/simulation/learning system với HP/XP/Rank/Badge → load `references/gamification-prompt-design.md`.
Covers: HP/XP/Streak/Badge/Rank/Flow State patterns, anti-patterns (elaboration, mental map), shared rules pattern, state format.

## Anti-Hype Pattern (2026-06-27)

HM asked "em tự dùng có lợi ích nhiều không?" → honest answer: KHÔNG NHIỀU. SOUL.md already covers 90% of daily tasks. prompt-master is useful for 10% of tasks (creating prompts for other AI tools, complex multi-step prompts, audience-specific outputs). Don't overhype as essential for every task.

**When Luna actually benefits from prompt-master:**
- Creating prompts for external AI tools (Midjourney, Cursor, GPT) — 100% benefit
- Complex multi-step tasks needing structure — 50% benefit
- Audience-specific outputs (email, proposal) — 30% benefit
- Daily tasks (code, scrape, file ops) — 0% benefit (SOUL.md sufficient)
