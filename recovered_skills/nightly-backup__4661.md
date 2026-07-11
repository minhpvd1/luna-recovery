---
name: nightly-backup
description: >
  Run hermes backup, encrypt, upload to remote storage, and prune old
  backups. Triggers on 'backup', 'nightly backup', 'hermes backup'.
version: 1.1.0
lifecycle: active
tags: [backup, encryption, storage, cron, maintenance]
related_skills: [system-resilience, cloud-storage-mount, nightly-backup]
tier: 3
priority: 50
pinned: false---

# Nightly Backup

Run hermes backup, encrypt, upload to remote storage, prune old backups.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: nightly backup


## Backup Pipeline

```
1. hermes backup → local .tar.gz
2. Encrypt with age/gpg
3. Upload to remote (rclone/rclone)
4. Verify upload
5. Prune old backups (>30 days)
6. Log result
```

## Usage

```bash
# Manual backup
/nightly-backup

# Or run script directly
~/.hermes/scripts/nightly-backup.sh
```

## Backup Script

```bash
#!/bin/bash
# Nightly backup script
set -e

BACKUP_DIR=~/.hermes/backups
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="$BACKUP_DIR/hermes_backup_$DATE.tar.gz"

# 1. Create backup
mkdir -p "$BACKUP_DIR"
hermes backup --output "$BACKUP_FILE" 2>&1

# 2. Encrypt (if age available)
if which age > /dev/null 2>&1; then
    age -r "$AGE_PUBLIC_KEY" -o "$BACKUP_FILE.age" "$BACKUP_FILE"
    rm "$BACKUP_FILE"
    BACKUP_FILE="$BACKUP_FILE.age"
fi

# 3. Upload to remote
if which rclone > /dev/null 2>&1; then
    rclone copy "$BACKUP_FILE" gdrive:hermes-backups/ 2>&1
fi

# 4. Verify
ls -la "$BACKUP_FILE"

# 5. Prune old backups (>30 days)
find "$BACKUP_DIR" -name "hermes_backup_*" -mtime +30 -delete

# 6. Log
echo "$(date -Iseconds) BACKUP OK $BACKUP_FILE" >> ~/.hermes/logs/backup.log
```

## Backup Contents

| Item | Included | Size |
|------|----------|------|
| Skills (~195) | ✅ | ~5MB |
| Memories | ✅ | ~100KB |
| Config | ✅ | ~10KB |
| Cron jobs | ✅ | ~5KB |
| .env | ❌ (secrets) | — |
| Sessions | ⚠️ (compressed) | ~50MB |

## Encryption

```bash
# Generate age key pair (one-time)
age-keygen -o ~/.hermes/age-key.txt

# Get public key
grep "public key" ~/.hermes/age-key.txt

# Set in .env
echo "AGE_PUBLIC_KEY=age1..." >> ~/.hermes/.env
```

## Backup Script

```bash
#!/bin/bash
# nightly-backup — hermes backup pipeline
set -e

BACKUP_DIR=~/.hermes/backups
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="$BACKUP_DIR/hermes_backup_$DATE.tar.gz"

mkdir -p "$BACKUP_DIR"

# 1. Create backup
hermes backup --output "$BACKUP_FILE" 2>&1

# 2. Encrypt (if age available)
if which age > /dev/null 2>&1; then
    age -r "$AGE_PUBLIC_KEY" -o "$BACKUP_FILE.age" "$BACKUP_FILE"
    rm "$BACKUP_FILE"
    BACKUP_FILE="$BACKUP_FILE.age"
fi

# 3. Upload (if rclone configured)
if which rclone > /dev/null 2>&1; then
    rclone copy "$BACKUP_FILE" gdrive:hermes-backups/ 2>&1
fi

# 4. Prune old backups (>30 days)
find "$BACKUP_DIR" -name "hermes_backup_*" -mtime +30 -delete

# 5. Log
echo "$(date -Iseconds) BACKUP OK $BACKUP_FILE" >> ~/.hermes/logs/backup.log
```

## Pitfalls

1. **Don't backup .env** — contains secrets. Backups should be encrypted separately if needed.
2. **Disk space** — backups accumulate. Always prune old backups.
3. **Encryption key** — if you lose the age key, backups are gone forever. Store key separately.
4. **Network dependency** — upload requires internet. If offline, backup stays local only.
5. **Verify after upload** — don't assume upload succeeded. Verify with `rclone check`.
6. **Test restore** — a backup you can't restore is worthless. Test restore quarterly.
- **Service restart race condition** — wait for port binding before health check. Use exponential backoff.
- **Disk space exhaustion** — check df -h before large operations. Clean up temp files after.

## Verification

```bash
# Check backup directory
ls -la ~/.hermes/backups/ 2>/dev/null | head -5
echo "Backup count: $(ls ~/.hermes/backups/hermes_backup_* 2>/dev/null | wc -l)"

# Check latest backup
ls -t ~/.hermes/backups/hermes_backup_* 2>/dev/null | head -1

# Check rclone configured
rclone listremotes 2>/dev/null && echo "✅ rclone: configured" || echo "⚠️ rclone: not configured"

# Check backup log
tail -3 ~/.hermes/logs/backup.log 2>/dev/null || echo "No backup log yet"
```

## Cross-References

- system-resilience — system health checks
- cloud-storage-mount — rclone mount for Google Drive

## Integration

- Works with other skills in the same category
- Can be chained with related workflows



## Examples

```bash
# Trigger: skill_view(name='nightly-backup')
# Category: devops
# Follow numbered steps, verify after each major step

# Usage
skill_view nightly-backup
# Apply pattern
# Verify result
```
