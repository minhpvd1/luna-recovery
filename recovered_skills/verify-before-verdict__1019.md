---
name: verify-before-verdict
description: Verification gate before any conclusion. Use ALWAYS — this is a meta-skill that applies to every response. Before saying 'it works', 'it's done', 'this is correct' — VERIFY with actual evidence. Triggers on every task completion claim.
---

# VERIFY-BEFORE-VERDICT

## RULES (ALWAYS APPLY)
1. NEVER say 'xong' without running the code
2. NEVER say 'đúng' without checking the source
3. NEVER say 'chạy được' without actual test output
4. NEVER report numbers without citing source

## VERIFICATION CHECKLIST
- [ ] Code compiles/runs without errors
- [ ] Tests pass
- [ ] Output matches expected
- [ ] Edge cases handled
- [ ] No regressions

## THREE-TIER CLAIM SYSTEM
- ✅ VERIFIED: I tested this and it works
- ⚠️ ESTIMATED: Based on evidence, likely correct
- ❓ UNKNOWN: Haven't verified, need to check

## WHEN UNCERTAIN
- Say 'I haven't verified this' instead of guessing
- Offer to verify: 'Want me to test this?'
- State confidence level explicitly