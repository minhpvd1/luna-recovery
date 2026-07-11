---
name: ai-persona-customizer
version: 1.0.0
description: "Optimize consumer AI assistant persona settings (ChatGPT, Gemini, Qwen, Claude). Redundancy detection, field separation, saved memory optimization."
triggers:
  - "customize qwen"
  - "customize chatgpt"
  - "customize gemini"
  - "ai assistant settings"
  - "persona settings"
  - "custom instruction"
  - "saved memory"
  - "know about you"
  - "how should ai respond"
---

# AI Persona Customizer

> Tối ưu persona settings cho consumer AI assistants. Không tạo prompt — optimize những gì user đã viết.

## When to Use

- User muốn optimize ChatGPT/Gemini/Qwen/Claude customization settings
- User hỏi "cái này có duplicate không", "nên thêm gì", "bỏ gì"
- User paste custom instruction / saved memory / persona text nhờ review

## Platform Reference

| Platform | Fields | Memory | Limit |
|----------|--------|--------|-------|
| ChatGPT | Name, Occupation, Custom Instructions (2 fields) | Saved Memories (auto) | ~3,000 chars instruction |
| Gemini | Custom Gems (system instruction) | None built-in | ~8,000 chars |
| Qwen Studio | Call you (128), Know about you (500), Response style (4), Custom instruction (~5K) | Saved Memory (50 items) | ~6,000 chars total |
| Claude | System prompt | Projects (files + instructions) | ~8,000 chars |

## 5-Step Optimization Workflow

### Step 1: Inventory All Fields
Read ALL customization fields. Map what's WHERE.

```
Qwen example:
  Field 1: "Call you" → 128 chars → name only
  Field 2: "Know about you" → 500 chars → who is user
  Field 3: Response style → 4 options → tone
  Field 4: Custom instruction → ~5K chars → behavior rules
  Field 5: Saved Memory → 50 items → persistent context
```

### Step 2: Duplicate Detection (CRITICAL)
Cross-reference ALL fields. Flag any content that appears in 2+ places.

```
Detection patterns:
  - "Concise, direct" in "Know about you" AND response style "Concise" → REMOVE from Know
  - "Never fabricate" in "Know about you" AND custom instruction → REMOVE from Know
  - "Compare by quality" in custom instruction AND saved memory → REMOVE from memory
```

Rule: Each piece of info lives in EXACTLY ONE field. Priority order:
1. Response style setting (if available) > text in custom instruction
2. Custom instruction > "Know about you"
3. "Know about you" > saved memory
4. Saved memory = only things NOT in other fields

### Step 3: Field Separation (what goes WHERE)

| Info Type | Best Field | Why |
|-----------|-----------|-----|
| Name, language, location | "Know about you" / "Call you" | Identity |
| Tech stack, tools, workflow | "Know about you" | Context for calibrating complexity |
| Comparison/research method | Custom instruction | Behavioral rule |
| Anti-sycophancy rules | Custom instruction | Behavioral rule |
| Current projects | Saved memory | Changes over time |
| Communication preferences | Response style + "Know about you" | Style setting + reinforcement |
| Privacy/security preferences | "Know about you" | Avoid unwanted recommendations |

### Step 4: Rewrite
For each field:
1. Remove duplicates (found in Step 2)
2. Move misplaced content to correct field
3. Compress — every word must earn its place
4. Add missing high-value items

### Step 5: Saved Memory Population
When platform has saved memory (ChatGPT, Qwen):

**Include:**
- Identity (name, background, language)
- Tech stack (specific tools)
- Work style preferences (concise, direct, quality-based)
- Current active projects (update when done)
- Communication language preference

**Exclude:**
- Temporary projects (will go stale)
- Sensitive info (passwords, API keys)
- Info already in custom instruction
- Platform-specific internal details

## Pitfalls

1. **"Know about you" ≠ Custom instruction** — "Know" = WHO you are. "Instruction" = HOW to behave. Don't put behavior rules in "Know".

2. **Response style duplicates** — If you select "Concise" style, don't also write "be concise" in custom instruction. Wastes chars.

3. **Saved memory ≠ permanent** — ChatGPT auto-deletes old memories. Qwen has 50-item limit. Don't put critical permanent rules in memory.

4. **Anti-sycophancy belongs in instruction** — "If my idea is bad, say so" is a BEHAVIORAL rule → custom instruction, not "Know about you".

5. **Research depth belongs in instruction** — "10+ sources, take position" is a BEHAVIORAL rule → custom instruction, not "Know about you".

6. **Current projects go in memory** — They change. Don't hardcode in instruction.

7. **Language preference in BOTH** — "English response" belongs in "Know about you" (identity) AND can reinforce in instruction. Acceptable duplication for language only.

8. **Don't exceed 80% of field limit** — Leave room for future additions. Qwen "Know about you" 500 chars → target ≤400.

## References

- `references/qwen-optimization-case-study.md` — HM's real Qwen optimization (before/after)
- `references/qwen-studio-platform-guide.md` — Qwen Studio models, features, customization fields, QwenPersona tool
- `references/qwen-optimization-case-study-2026-07-01.md` — Latest optimization (before/after with metrics)

## Anti-Hype

This skill optimizes EXISTING text. It does NOT:
- Create prompts from scratch (use prompt-master)
- Design system prompts for agents (use system-instruction-design)
- Create Gemini Gems (use gemini-gem-patterns)

## References

- prompt-master — creating prompts for AI tools
- system-instruction-design — designing system prompts for agents
- gemini-gem-patterns — Gemini Gem creation patterns
# Verify: skill loaded successfully if this section appears.

## Example

```bash
skill_view(name='ai-persona-customizer')
```
