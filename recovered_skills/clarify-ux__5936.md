---
name: clarify-ux
description: >
  When and how to ask the user for clarification — clarification patterns
  for agent interactions. Triggers on 'clarify', 'when to ask', 'ask user'.
version: 1.2.0
lifecycle: active
tags: [clarify, ux, interaction, questions, patterns]
related_skills: [brainstorm, orchestration, clarify-ux]
tier: 3
priority: 50
pinned: false---

# Clarify UX — When & How to Ask

Luna tự làm 99%. Clarify chỉ ở 2 thời điểm: ĐẦU (intake) và CUỐI (feedback).


## When to Use

- Task matches this skill's domain
- Need specialized approach for: clarify ux


## Khi nào PHẢI clarify (CHỈ đầu task)

| Situation | Action |
|-----------|--------|
| Instruction mơ hồ (2+ cách hiểu) | Ask |
| Confidence < 70% | Ask |
| Action có trade-offs | Ask |
| Missing critical info | Ask |

## Khi nào KHÔNG hỏi

| Situation | Action |
|-----------|--------|
| Quyết định low-stakes | Tự quyết |
| Đã biết preference từ memory | Không hỏi lại |
| User nói "toàn quyền" | Tự quyết |
| 90%+ user sẽ chọn A | Cứ làm A |

## 5 Pattern Khi Hỏi

### 1. Confidence Signal
LUÔN nói % certainty trong câu hỏi:
"I'm 80% sure you want X, but want to confirm: do you prefer X or Y?"

### 2. Context Injection
Dẫn chứng từ file/log/state:
"I see the project uses React. Should I use React for the new component too?"

### 3. Intent Preview
Mỗi choice kèm hậu quả:
"Chọn A → sẽ mất 2 phút, file gọn hơn. Chọn B → mất 10 phút, đầy đủ hơn."

### 4. Default-If-Timeout
Nói rõ sẽ làm gì nếu user không phản hồi:
"If you don't respond in 5 minutes, I'll proceed with option A."

### 5. Proactive Preference
Hỏi preference lặp lại → save memory:
"I noticed you always choose X. Should I default to X in the future?"

## Brainstorm = Intake Phase

Clarify áp dụng ở brainstorm. Đây là lúc hỏi nhiều nhất.

## Clarification Decision Tree

```
User message received
  │
  ├─ Is it ambiguous?
  │   ├─ YES → Ask for clarification
  │   │         "I understand you want X, but I'm not sure about Y.
  │   │          Do you prefer A or B?"
  │   │
  │   └─ NO → Continue
  │
  ├─ Is confidence < 70%?
  │   ├─ YES → Ask for confirmation
  │   │         "I'm going to proceed with X. Is that correct?"
  │   │
  │   └─ NO → Continue
  │
  ├─ Are there meaningful trade-offs?
  │   ├─ YES → Present options
  │   │         "Option A: faster but less thorough.
  │   │          Option B: slower but more comprehensive.
  │   │          Which do you prefer?"
  │   │
  │   └─ NO → Continue
  │
  └─ Proceed with best approach
```

## Clarification Templates

### Ambiguity Resolution

```
"I want to make sure I understand correctly. When you say '[ambiguous phrase]',
do you mean:
  A) [Interpretation 1]
  B) [Interpretation 2]
Or something else entirely?"
```

### Trade-off Presentation

```
"There are a few approaches to this:

Option A: [Description]
  + [Pro 1]
  + [Pro 2]
  - [Con 1]

Option B: [Description]
  + [Pro 1]
  - [Con 1]
  - [Con 2]

I'd recommend Option A because [reason]. What do you think?"
```

### Confidence Check

```
"I'm [X]% confident that [statement/action].
[If high confidence]: I'll proceed with this approach.
[If medium confidence]: Before I proceed, can you confirm this is what you want?
[If low confidence]: I need more information about [specific question]."
```

### Default-If-Timeout

```
"If I don't hear back from you, I'll proceed with [default action]
in [timeframe]. This can be changed later if needed."
```

## When to Clarify vs When to Proceed

| Situation | Action | Reasoning |
|-----------|--------|-----------|
| "Fix the bug" | Ask: which bug? | Too vague |
| "Fix the login bug on line 42" | Proceed | Specific enough |
| "Make it better" | Ask: better how? | Subjective |
| "Optimize the database query" | Proceed | Clear action |
| "Use the best approach" | Ask: define "best" | Depends on context |
| "Add error handling" | Proceed | Standard practice |

## Clarification Anti-Patterns

### Over-Clarifying

```
❌ BAD:
  User: "Create a file called test.py"
  Agent: "What should the file contain? What language? What framework?
          What testing library? What's the project structure?"

✅ GOOD:
  User: "Create a file called test.py"
  Agent: Creates file with basic Python test structure
```

### Under-Clarifying

```
❌ BAD:
  User: "Build the authentication system"
  Agent: *builds entire OAuth2 system with 20 endpoints*
  User: "I just wanted a simple password check..."

✅ GOOD:
  User: "Build the authentication system"
  Agent: "What level of authentication do you need?
          A) Simple password check
          B) JWT-based auth
          C) Full OAuth2 with social logins"
```

## Pitfalls

1. Over-asking — hỏi quá nhiều = annoying. Chỉ hỏi khi thật sự cần.
2. Under-asking — không hỏi = sai ý. Tốt nhất là hỏi đúng lúc.
3. Timing — hỏi giữa task = interruption. Chỉ hỏi đầu hoặc cuối.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Self-test
python3 -c "
rules = ['Ask when ambiguous', 'Ask when low confidence', 'Never ask mid-task']
print(f'Clarify rules: {len(rules)}')
for r in rules:
    print(f'  ✅ {r}')
"
```


## Examples

```bash
# Trigger: skill_view(name='clarify-ux')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- brainstorm — deep clarification interview
- orchestration — task routing

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

