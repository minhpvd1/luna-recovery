---
name: weekly-dep-audit
description: >
  Audit dependencies across configured repos for security advisories and
  outdated packages. Triggers on 'dep audit', 'dependency audit', 'security audit'.
version: 1.1.0
lifecycle: active
tags: [dependencies, security, audit, npm, pip]
related_skills: [security-audit, weekly-dep-audit, security-review]
tier: 3
priority: 50
pinned: false---

# Weekly Dependency Audit

Audit dependencies for security vulnerabilities and outdated packages.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: weekly dep audit


## Pipeline

```
1. For each configured repo:
   a. Detect package manager (npm/pip/go/cargo)
   b. Run security audit
   c. Check for outdated packages
   d. Collect results
2. Generate summary report
3. Alert on critical vulnerabilities
```

## Commands by Package Manager

### Node.js (npm/pnpm)

```bash
# Security audit
npm audit 2>/dev/null
npm audit --audit-level=critical 2>/dev/null

# Outdated packages
npm outdated 2>/dev/null

# Fix automatically
npm audit fix 2>/dev/null
```

### Python (pip)

```bash
# Security audit
pip-audit 2>/dev/null

# Outdated packages
pip list --outdated 2>/dev/null

# Check specific package
pip-audit --fix 2>/dev/null
```

### Go

```bash
# Security audit
govulncheck ./... 2>/dev/null

# Outdated modules
go list -m -u all 2>/dev/null
```

## Output Format

```
WEEKLY DEP AUDIT — 2026-06-16
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Repository: ~/project-a (npm)
  🔴 Critical: 2 vulnerabilities
  🟡 Moderate: 5 vulnerabilities
  📦 Outdated: 12 packages

Repository: ~/project-b (pip)
  ✅ No known vulnerabilities
  📦 Outdated: 3 packages

Repository: ~/project-c (go)
  🟡 Moderate: 1 vulnerability
  📦 Outdated: 5 modules
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
TOTAL: 2 critical, 6 moderate, 20 outdated
```

## Audit Script

```bash
#!/bin/bash
# dep-audit — audit dependencies across repos
REPOS="${1:-.}"

echo "WEEKLY DEPENDENCY AUDIT — $(date)"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

for repo in $REPOS/*/; do
    [ -d "$repo" ] || continue
    
    echo ""
    echo "📦 $(basename $repo):"
    
    # npm
    if [ -f "$repo/package.json" ]; then
        echo "  npm:"
        cd "$repo"
        npm audit 2>/dev/null | tail -3
        npm outdated 2>/dev/null | head -5
        cd - > /dev/null
    fi
    
    # pip
    if [ -f "$repo/requirements.txt" ] || [ -f "$repo/pyproject.toml" ]; then
        echo "  pip:"
        pip-audit 2>/dev/null | tail -3
    fi
done

echo ""
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
```

## Audit Commands

```bash
# npm
npm audit 2>/dev/null
npm outdated 2>/dev/null

# pip
pip-audit 2>/dev/null
pip list --outdated 2>/dev/null

# Go
govulncheck ./... 2>/dev/null
```

## Pitfalls

1. **False positives** — some advisories are for unused code paths. Check if vulnerable function is actually called.
2. **Breaking changes** — updating deps may break code. Run tests after updates.
3. **Dev dependencies** — security vulns in dev deps are lower risk (not in production). But still fix.
4. **Transitive deps** — `npm audit` checks transitive deps too. May need to update parent package.
- **Service restart race condition** — wait for port binding before health check. Use exponential backoff.
- **Disk space exhaustion** — check df -h before large operations. Clean up temp files after.

## Verification

```bash
# Check tools
for tool in npm pip-audit govulncheck; do
    which $tool 2>/dev/null && echo "✅ $tool: available" || echo "⚠️ $tool: not installed"
done

# Quick audit
npm audit 2>/dev/null | tail -5
```


## Examples

```bash
# Load this skill when relevant triggers match
skill_view(name='weekly-dep-audit')
# Follow the numbered steps in the skill
# Verify results after each major step
```

## Cross-References

- security-audit — broader security scanning
- security-review — security checklist for code

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

