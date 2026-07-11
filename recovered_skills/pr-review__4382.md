---
name: pr-review
description: >
  Delegate PR review to Claude Code with scoped read-only GitHub access.
  Triggers on 'pr review', 'review pr', 'code review', 'review pull request'.
version: 1.1.0
lifecycle: active
tags: [pr, review, code-review, github, pull-request]
related_skills: [github-ops, requesting-code-review, security-review]
tier: 3
priority: 50
pinned: false---

# PR Review — Delegated Code Review

Delegate PR review to Claude Code with scoped read-only GitHub access.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: pr review


## Workflow

```
1. Get PR details (files changed, diff)
2. Load PR context (description, related issues)
3. Review for:
   - Correctness
   - Security issues
   - Performance
   - Code style
   - Test coverage
4. Post review comments
```

## Usage

```bash
# Review a PR
/pr review owner/repo#123

# Review with focus
/pr review owner/repo#123 --focus security

# Review specific files
/pr review owner/repo#123 --files src/auth.ts,src/api.ts
```

## Review Checklist

| Category | Checks |
|----------|--------|
| Correctness | Logic errors, edge cases, null handling |
| Security | SQL injection, XSS, auth bypass, secrets |
| Performance | N+1 queries, memory leaks, unnecessary loops |
| Style | Naming, formatting, dead code |
| Tests | Coverage, missing edge cases, test quality |
| Docs | README updates, API docs, comments |

## Implementation

```bash
# Get PR diff
gh pr diff 123 --repo owner/repo

# Get PR files
gh pr view 123 --repo owner/repo --json files

# Get PR description
gh pr view 123 --repo owner/repo --json body
```

## Review Output Format

```markdown
# PR Review: #123 — [Title]

## Summary
[Overall assessment in 2-3 sentences]

## Issues Found

### 🔴 Critical (must fix)
1. **src/auth.ts:45** — SQL injection vulnerability
   ```typescript
   // Current (vulnerable)
   const query = `SELECT * FROM users WHERE id = ${userId}`;
   
   // Suggested (safe)
   const query = 'SELECT * FROM users WHERE id = ?';
   db.query(query, [userId]);
   ```

### 🟡 Important (should fix)
1. **src/api.ts:120** — Missing error handling
   - No try/catch around async operation
   - Could cause unhandled promise rejection

### 🟢 Minor (nice to have)
1. **src/utils.ts:30** — Unused import
2. **src/config.ts:15** — Magic number, use constant

## Test Coverage
- ✅ New tests added for auth module
- ⚠️ No tests for error handling paths
- ❌ No integration tests

## Verdict
[APPROVE / REQUEST_CHANGES / COMMENT]
```

## Review Checklist

```
Correctness:
  □ Logic errors
  □ Edge cases handled
  □ Null/undefined handling
  □ Off-by-one errors

Security:
  □ SQL injection
  □ XSS
  □ Auth bypass
  □ Secrets exposed
  □ Input validation

Performance:
  □ N+1 queries
  □ Memory leaks
  □ Unnecessary loops
  □ Missing caching

Code Style:
  □ Naming conventions
  □ Formatting
  □ Dead code
  □ Comments

Tests:
  □ Coverage adequate
  □ Edge cases tested
  □ Test quality
```

## Pitfalls

1. **Read-only access** — review only, never suggest changes that modify code.
2. **Context limit** — large PRs (100+ files) may exceed context. Focus on changed files.
3. **False positives** — not every suggestion is valid. Use judgment.
4. **Tone** — be constructive, not critical. "Consider using X" > "This is wrong".
5. **Security focus** — always check for security issues, even if not explicitly asked.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Check gh CLI
gh --version && echo "✅ gh: OK" || echo "⚠️ gh: not installed"

# Check PR access
gh pr list --limit 1 2>/dev/null && echo "✅ PR access: OK" || echo "⚠️ PR access: check auth"
```

## Cross-References

- github-ops — GitHub operations
- requesting-code-review — pre-commit verification
- security-review — security-focused review

## Integration

- Works with other skills in the same category
- Can be chained with related workflows



## Examples

```bash
# Trigger: skill_view(name='pr-review')
# Category: software-development
# Follow numbered steps, verify after each major step

# Usage
skill_view pr-review
# Apply pattern
# Verify result
```
