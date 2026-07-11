---
name: codex-review
description: Code review skill for Codex. Use when the user asks to review code, check a diff, audit changes, or assess code quality. Triggers on review, audit, check, diff, PR review requests.
---

# Code Review Skill

## Process

1. Run `git diff` or read the specified files
2. Check each change against these criteria:
   - Security: no secrets, no injection, no unsafe patterns
   - Performance: no N+1, no unnecessary loops, no memory leaks
   - Correctness: logic is sound, edge cases handled
   - Style: follows project conventions
   - Tests: new code has test coverage

## Output Format

Rate each category 1-10:
- 🔴 Security: X/10
- 🟡 Performance: X/10
- 🟢 Correctness: X/10
- 🔵 Style: X/10
- 🟣 Test Coverage: X/10

Overall: X/10

List issues by severity:
1. 🔴 CRITICAL (must fix)
2. 🟡 WARNING (should fix)
3. 🟢 SUGGESTION (nice to have)
