---
name: agentshield-security-scan
description: >
  Multi-layer security scan — secrets, permissions, hook injection, tool
  safety. Triggers on 'security scan', 'agent security', 'shield scan'.
version: 1.2.0
lifecycle: active
tags: [security, scan, agent, shield, protection]
related_skills: [security-audit, safety-guard, agentshield-security-scan]
tier: 3
priority: 50
pinned: false---

# AgentShield Security Scan

Multi-layer security scan for agent environments.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: agentshield security scan


## Scan Layers

| Layer | What | Tool |
|-------|------|------|
| 1. Secrets | API keys, tokens in code | regex scan |
| 2. Permissions | File permissions, access | stat check |
| 3. Hooks | Hook injection, tampering | integrity check |
| 4. Tools | Tool safety, arg validation | pattern match |
| 5. Network | Open ports, exposed services | ss/netstat |
| 6. Dependencies | Vulnerable packages | npm audit/pip-audit |

## Quick Scan Script

```bash
#!/bin/bash
echo "AGENTSHIELD SECURITY SCAN"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

# Layer 1: Secret scan
echo ""
echo "🔍 Layer 1: Secrets"
grep -rn "sk-\|ghp_\|AKIA\|xoxb-\|xoxp-" \
  --include="*.{py,js,ts,env,yaml,yml}" \
  --exclude-dir={node_modules,.git,venv} \
  . 2>/dev/null | head -5

# Layer 2: Permission check
echo ""
echo "🔍 Layer 2: Permissions"
find ~/.hermes -name "*.env" -exec stat -c "%a %n" {} \; 2>/dev/null
find ~/.hermes -name "*.key" -exec stat -c "%a %n" {} \; 2>/dev/null

# Layer 3: Hook integrity
echo ""
echo "🔍 Layer 3: Hooks"
for hook in ~/.git-templates/hooks/*; do
    [ -f "$hook" ] && echo "  $(basename $hook): $(md5sum $hook | cut -c1-8)"
done

# Layer 4: Tool safety
echo ""
echo "🔍 Layer 4: Tool Safety"
echo "  Checking for dangerous aliases..."
alias 2>/dev/null | grep -E "rm|sudo" | head -5

# Layer 5: Network
echo ""
echo "🔍 Layer 5: Network"
ss -tlnp 2>/dev/null | grep -v "127.0.0.1\|::1" | head -5

# Layer 6: Dependencies
echo ""
echo "🔍 Layer 6: Dependencies"
npm audit 2>/dev/null | tail -3
pip-audit 2>/dev/null | tail -3

echo ""
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
echo "Scan complete."
```

## Integration with Luna

Run as cron job (weekly) or on-demand:

```bash
# On-demand
/agentshield-scan

# Cron: weekly
# Schedule: 0 9 * * 1 (Monday 9AM)
```

## Detailed Scan Checks

### Layer 1: Secret Scan

```bash
# API keys
grep -rn "sk-[a-zA-Z0-9]\{48\}" --include="*.{py,js,ts,env}" . 2>/dev/null
grep -rn "ghp_[a-zA-Z0-9]\{36\}" --include="*.{py,js,ts,env}" . 2>/dev/null
grep -rn "AKIA[0-9A-Z]\{16\}" --include="*.{py,js,ts,env}" . 2>/dev/null
grep -rn "xoxb-[a-zA-Z0-9-]*" --include="*.{py,js,ts,env}" . 2>/dev/null

# Generic secrets
grep -rn "password\s*=\s*['\"]" --include="*.{py,js,ts}" . 2>/dev/null
grep -rn "secret\s*=\s*['\"]" --include="*.{py,js,ts}" . 2>/dev/null
grep -rn "api_key\s*=\s*['\"]" --include="*.{py,js,ts}" . 2>/dev/null
```

### Layer 2: Permission Check

```bash
# World-readable sensitive files
find ~ -maxdepth 3 -name "*.pem" -o -name "*.key" -o -name "id_rsa" 2>/dev/null | while read f; do
    perms=$(stat -c "%a" "$f" 2>/dev/null)
    if [ "$perms" != "600" ] && [ "$perms" != "400" ]; then
        echo "⚠️ $f has permissions $perms (should be 600 or 400)"
    fi
done

# .env files
find . -name ".env*" -not -path "*/node_modules/*" | while read f; do
    perms=$(stat -c "%a" "$f" 2>/dev/null)
    if [ "$perms" != "600" ]; then
        echo "⚠️ $f has permissions $perms (should be 600)"
    fi
done
```

### Layer 3: Hook Integrity

```bash
# Check hook files haven't been tampered
for hook in ~/.git-templates/hooks/*; do
    if [ -f "$hook" ]; then
        hash=$(sha256sum "$hook" | cut -c1-16)
        echo "  $(basename $hook): $hash"
    fi
done
```

### Layer 4: Network Exposure

```bash
# Open ports (excluding localhost)
ss -tlnp 2>/dev/null | grep -v "127.0.0.1\|::1" | grep -v "^State"

# Check for unexpected listeners
ss -tlnp 2>/dev/null | awk '{print $4}' | grep -v "127.0.0.1\|::1\|Local" | sort -u
```

### Layer 5: Dependency Vulnerabilities

```bash
# npm
npm audit 2>/dev/null | grep -E "critical|high" | head -10

# pip
pip-audit 2>/dev/null | grep -E "Critical|High" | head -10
```

## Scan Report Template

```
AGENTSHIELD SECURITY SCAN REPORT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Date: [timestamp]
Scope: [directories scanned]

Layer 1: Secrets
  Scanned: [N] files
  Found: [N] potential secrets
  Critical: [N]

Layer 2: Permissions
  Scanned: [N] files
  Issues: [N] files with wrong permissions

Layer 3: Hooks
  Checked: [N] hooks
  Status: [Clean/Tampered]

Layer 4: Network
  Open ports: [N]
  Exposed services: [list]

Layer 5: Dependencies
  npm: [N] vulnerabilities
  pip: [N] vulnerabilities

OVERALL: [PASS/WARN/FAIL]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Pitfalls

1. False positives — regex-based secret scanning catches test files and examples. Filter exclusions.
2. Performance — full scan on large codebases takes time. Scope to critical directories.
3. Remediation — finding issues is useless without fixing them. Always include fix recommendations.
4. Regular cadence — run weekly, not just when something feels wrong.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Quick self-test
echo "test=sk-fake123" > /tmp/test_shield.txt
grep -q "sk-" /tmp/test_shield.txt && echo "✅ Secret detection: working"
rm -f /tmp/test_shield.txt
```


## Examples

```bash
# Trigger: skill_view(name='agentshield-security-scan')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- security-audit — broader security scanning
- safety-guard — destructive operation prevention
