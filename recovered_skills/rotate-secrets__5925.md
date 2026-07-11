---
name: rotate-secrets
description: >
  Rotate webhook HMACs, API keys, and OAuth tokens atomically. Update .env,
  propagate to services, restart affected gateways. Triggers on 'rotate secrets',
  'rotate keys', 'update API key', 'refresh token'.
version: 1.1.0
lifecycle: active
tags: [secrets, rotation, security, api-keys, env]
related_skills: [security-review, system-resilience, security-audit]
tier: 3
priority: 50
pinned: false---

# Atomic Secret Rotation

Rotate secrets in `~/.hermes/.env`, propagate to consuming services, restart only affected gateways.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: rotate secrets


## Procedure

```
1. Parse pattern → match keys in .env
2. For each matched key:
   a. Determine secret kind (API key, HMAC, OAuth token, etc.)
   b. Generate new value (or fetch from provider)
   c. Update .env atomically (write tmpfile → rename)
   d. Propagate to consuming service
   e. Restart affected gateway/service
3. Verify all services healthy
4. Log rotation event
```

## Secret Types & Rotation

| Type | Generate Method | Propagation |
|------|----------------|-------------|
| API Key | Provider dashboard | Update .env → restart service |
| HMAC | `openssl rand -hex 32` | Update .env → restart webhook handler |
| OAuth Token | `hermes auth <provider>` | Auto-propagated |
| PAT (GitHub) | github.com/settings/tokens | Update .env → restart MCP |
| JWT Secret | `openssl rand -base64 64` | Update .env → restart auth |

## Usage

```bash
# Rotate specific key
/rotate-secrets GITHUB_TOKEN

# Rotate by pattern
/rotate-secrets "GITHUB_*"

# Rotate all webhook HMACs
/rotate-secrets "*_HMAC"

# Dry run
/rotate-secrets GITHUB_TOKEN --dry-run

# Rotate ALL (dangerous)
/rotate-secrets all --confirm
```

## Atomic .env Update

```bash
# Safe update pattern (atomic via rename)
#!/bin/bash
ENV_FILE=~/.hermes/.env
BACKUP="${ENV_FILE}.bak.$(date +%s)"
TMP="${ENV_FILE}.tmp"

# 1. Backup
cp "$ENV_FILE" "$BACKUP"

# 2. Update in temp file
sed "s/^GITHUB_TOKEN=.*/GITHUB_TOKEN=$NEW_VALUE/" "$ENV_FILE" > "$TMP"

# 3. Atomic rename
mv "$TMP" "$ENV_FILE"

# 4. Verify
grep -q "$NEW_VALUE" "$ENV_FILE" && echo "✅ Updated" || { echo "❌ Failed"; mv "$BACKUP" "$ENV_FILE"; exit 1; }
```

## Service Propagation

```bash
# After updating .env, restart affected services:

# GitHub MCP
hermes restart mcp github

# n8n
systemctl --user restart n8n 2>/dev/null || docker restart n8n

# 9Router
systemctl --user restart 9router

# Gateway
hermes restart gateway
```

## Rotation Log

```bash
# Log rotation event
echo "$(date -Iseconds) ROTATE $KEY_NAME by $USER" >> ~/.hermes/logs/secret-rotation.log
```

## Rotation Script

```bash
#!/bin/bash
# rotate-secret — rotate a single secret
KEY_NAME="$1"
NEW_VALUE="$2"

if [ -z "$KEY_NAME" ] || [ -z "$NEW_VALUE" ]; then
    echo "Usage: rotate-secret <KEY_NAME> <NEW_VALUE>"
    exit 1
fi

ENV_FILE=~/.hermes/.env
BACKUP="${ENV_FILE}.bak.$(date +%s)"
TMP="${ENV_FILE}.tmp"

# 1. Backup
cp "$ENV_FILE" "$BACKUP"
echo "✅ Backup: $BACKUP"

# 2. Update
sed "s/^${KEY_NAME}=.*/${KEY_NAME}=${NEW_VALUE}/" "$ENV_FILE" > "$TMP"
mv "$TMP" "$ENV_FILE"
echo "✅ Updated: $KEY_NAME"

# 3. Verify
if grep -q "^${KEY_NAME}=${NEW_VALUE}" "$ENV_FILE"; then
    echo "✅ Verified"
else
    echo "❌ Verification failed — restoring backup"
    mv "$BACKUP" "$ENV_FILE"
    exit 1
fi

# 4. Log
echo "$(date -Iseconds) ROTATE $KEY_NAME" >> ~/.hermes/logs/secret-rotation.log
echo "✅ Logged"
```

## Pitfalls

1. **NEVER log secret values** — log only key names, never values. `echo "Rotating $KEY"` not `echo "New value: $NEW_VALUE"`.
2. **Atomic update** — don't use `sed -i` directly on .env. Write to tmpfile, then rename. Prevents partial writes on crash.
3. **Backup before rotation** — ALWAYS backup .env before any rotation. `cp .env .env.bak.$(date +%s)`.
4. **Service restart order** — some services depend on others. Restart order: auth → MCP → gateway → cron.
5. **OAuth token refresh ≠ key rotation** — OAuth tokens auto-refresh. Don't manually rotate unless the refresh token itself is compromised.
6. **Propagation failure** — if a service fails to pick up the new key, it may cache the old one. Force restart (not just reload).
7. **Rotation frequency** — API keys: rotate quarterly. HMACs: rotate after any suspected breach. OAuth: auto-refresh handles this.
8. **Multi-service keys** — if one key is used by multiple services (e.g., GITHUB_TOKEN used by both MCP and gh CLI), rotate ALL consumers.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Check .env exists and is readable
test -f ~/.hermes/.env && echo "✅ .env: found" || echo "❌ .env: missing"
test -r ~/.hermes/.env && echo "✅ .env: readable" || echo "❌ .env: not readable"

# Check key exists (without revealing value)
grep -q "^GITHUB_TOKEN=" ~/.hermes/.env && echo "✅ GITHUB_TOKEN: set" || echo "⚠️ GITHUB_TOKEN: missing"

# Check services healthy after rotation
for svc in mcp n8n 9router; do
    systemctl --user is-active $svc 2>/dev/null && echo "✅ $svc: active" || echo "⚠️ $svc: inactive"
done

# Check rotation log
tail -5 ~/.hermes/logs/secret-rotation.log 2>/dev/null || echo "No rotation log yet"
```

## Cross-References

- security-review — broader security checklist
- security-audit — automated secret scanning
- system-resilience — system health checks

## Integration

- Works with other skills in the same category
- Can be chained with related workflows



## Examples

```bash
# Trigger: skill_view(name='rotate-secrets')
# Category: software-development
# Follow numbered steps, verify after each major step

# Usage
skill_view rotate-secrets
# Apply pattern
# Verify result
```
