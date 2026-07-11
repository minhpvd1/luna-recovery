---
name: memory-factory
description: >
  Modular memory management system for Hermes Agent — providers, optimizers,
  monitors, backups. Handles SQLite optimization, holographic memory, vector
  memory (sqlite-vec), graph memory (SQLite), automated backups, and monitoring.
version: 1.3.0
tier: 3
priority: 50
lifecycle: active
author: Luna
tags: [memory, sqlite, optimization, backup, monitoring, factory, holographic]
pinned: false
---

# Memory Factory — Modular Memory Management

Memory Factory is a modular system for managing Hermes Agent's 8-layer memory architecture.

## Quick Start

```bash
# Factory status
~/.hermes/memory-factory/scripts/memory-factory.sh

# Optimize (weekly via systemd)
~/.hermes/scripts/memory-optimize.sh

# SQLite optimization (apply PRAGMA settings)
~/.hermes/scripts/memory-sqlite-optimize.sh

# Monitor
~/.hermes/scripts/memory-monitor.sh

# Health check
~/.hermes/scripts/memory-health.sh

# Backup (daily via systemd)
~/.hermes/scripts/memory-backup.sh

# Restore from backup
~/.hermes/scripts/memory-restore.sh <backup_directory>
```

## Architecture (8 Layers)

```
~/.hermes/
├── memories/
│   ├── MEMORY.md          (user memory, 50KB limit)
│   ├── USER.md            (user profile, 10KB)
│   └── *.lock
├── memory-factory/
│   ├── config.yaml        (factory config)
│   ├── providers/         (pluggable providers)
│   ├── optimizers/        (SQLite optimization)
│   ├── monitors/          (health/performance/capacity)
│   ├── backups/           (daily/weekly/monthly)
│   └── scripts/           (automation scripts)
├── state.db               (sessions, 550MB+)
├── memory_store.db        (fact store, holographic)
├── vector_store.db        (sqlite-vec, semantic search)
├── graph_store.db         (SQLite graph, knowledge graphs)
├── kanban.db              (task management)
├── response_store.db      (response caching)
├── config.yaml
└── skills/                (314+ skills)
```

## Providers

| Provider | Status | Type | Features |
|----------|--------|------|----------|
| Built-in | ✅ Active | Markdown | 50KB limit, sections, backup |
| Holographic | ✅ Active | SQLite | Entity resolution, trust scoring |
| Vector | ✅ Active | sqlite-vec | Semantic search, embeddings |
| Graph | ✅ Active | SQLite | Entity relationships, knowledge graphs |

## SQLite Optimization (CRITICAL)

Default SQLite settings are terrible for Hermes. state.db at 550MB+ with 2MB default cache = constant disk reads.

```sql
PRAGMA journal_mode = WAL;           -- Better concurrency
PRAGMA cache_size = -64000;          -- 64MB (default is 2MB!)
PRAGMA mmap_size = 268435456;        -- 256MB
PRAGMA wal_autocheckpoint = 1000;    -- Checkpoint interval
PRAGMA optimize;                     -- Periodic optimization
PRAGMA integrity_check;              -- Regular verification
```

**Pitfall:** Must apply PRAGMA commands to EACH database file individually. state.db, memory_store.db, kanban.db, response_store.db all need optimization.

**Pitfall (CRITICAL):** SQLite PRAGMA settings are SESSION-LEVEL — they do NOT persist across connections. `PRAGMA cache_size = -64000;` applied in one sqlite3 session resets to default (-2000 = 2MB) in the next session. This means:
- Settings applied via `sqlite3 db "PRAGMA ..."` in a loop reset immediately after each sqlite3 invocation
- Must apply PRAGMAs within the SAME connection that runs queries
- For Hermes: the application must set PRAGMAs on each new connection (Hermes already does this for WAL)
- For scripts: use `memory-sqlite-optimize.sh` which applies + verifies in single connection
- Verification must also be in same connection: `sqlite3 db "PRAGMA cache_size = -64000; PRAGMA cache_size;"` shows -64000 correctly

## Systemd Timers

```bash
# Weekly optimization (VACUUM, cleanup)
systemctl --user enable memory-optimize.timer

# Daily backup (memory files, config, skills)
systemctl --user enable memory-backup.timer
```

## Backup Strategy

| Level | Schedule | Targets |
|-------|----------|---------|
| Daily | 02:00 | MEMORY.md, USER.md, config.yaml, skills/ |
| Weekly | Sunday 03:00 | All databases, full skills, configuration |
| Monthly | 1st 04:00 | Full system, archive old, cleanup |

## Scalability Limits

| Resource | Comfortable | Warning | Limit |
|----------|-------------|---------|-------|
| Sessions | 1,000 | 5,000 (archive) | 10,000 (shard) |
| Facts | 10,000 | 100,000 (vector DB) | 1,000,000 |
| MEMORY.md | 50KB | 100KB (compress) | 1MB |
| Database | 1GB | 5GB (archive) | 10GB |
| Concurrent | 10 | 100 (pool) | 1,000 |

## Performance Benchmarks

| Operation | Expected | Warning | Critical |
|-----------|----------|---------|----------|
| Read | <1ms | <10ms | <100ms |
| Write | <10ms | <100ms | <1000ms |
| FTS5 Search | <100ms | <500ms | <1000ms |
| VACUUM | <5s | <30s | <120s |
| Backup | <1s | <10s | <60s |

## Pitfalls

1. **SQLite cache_size default is 2MB** — Must optimize for 550MB+ databases
2. **VACUUM locks database** — Run during low-activity periods
3. **Backup scripts need execute permission** — `chmod +x` after creation
4. **Systemd timers need daemon-reload** — After creating/modifying timer files
5. **Memory factory config is YAML** — Must be valid YAML, check with `yamllint`
6. **Holographic memory uses SQLite** — Same optimization applies
7. **Vector memory ACTIVE** — sqlite-vec v0.1.9 installed in ~/.hermes/venv/sqlite-vec/
8. **Graph memory ACTIVE** — SQLite graph at ~/.hermes/graph_store.db (15 nodes, 17 edges)
9. **sentence-transformers ACTIVE** — v5.6.0 in ~/.hermes/venv/ml/ (all-MiniLM-L6-v2, 384 dims)
10. **MEMORY.md uses § separator** — NOT `##` when indexing for vector search
11. **Semantic search scripts** — memory-semantic.sh (text), memory-semantic-full.sh (embeddings)
9. **memory-restore.sh requires backup directory as argument** — `memory-restore.sh <backup_dir>`. List available: `ls ~/.hermes/backups/memory/`
10. **memory-monitor.sh output is parseable** — Use `grep -E "^[0-9]|^   "` to extract metrics for scripting
11. **Daily backup at 02:00 may conflict with system updates** — Check cron/systemd conflicts
12. **sqlite-vec requires venv** — PEP 668 prevents system-wide pip install. Use `python3 -m venv ~/.hermes/venv/sqlite-vec && ~/.hermes/venv/sqlite-vec/bin/pip install sqlite-vec`

MEMORY.md cleanup/consolidation guide: `references/memory-cleanup-consolidation.md`

## Troubleshooting

```bash
# Check factory status
~/.hermes/memory-factory/scripts/memory-factory.sh

# Check database integrity
sqlite3 ~/.hermes/state.db "PRAGMA integrity_check;"

# Check memory usage
~/.hermes/scripts/memory-monitor.sh

# Force optimization
~/.hermes/scripts/memory-optimize.sh

# Check timers
systemctl --user list-timers | grep memory

# Check backup
ls -la ~/.hermes/backups/memory/
```

## When to Use

- Memory optimization needed
- Backup strategy required
- Database performance issues
- Memory monitoring setup
- Vector memory (semantic search)
- Graph memory (knowledge graphs)

## Verification

```bash
# Check factory directory
ls -la ~/.hermes/memory-factory/

# Check scripts
ls -la ~/.hermes/scripts/memory-*.sh

# Check timers
systemctl --user status memory-optimize.timer
systemctl --user status memory-backup.timer

# Check databases
sqlite3 ~/.hermes/state.db "PRAGMA integrity_check;"

# Check vector memory
~/.hermes/scripts/memory-vector.sh stats

# Check graph memory
~/.hermes/scripts/memory-graph.sh stats
```

## Example

```bash
# Load this skill
skill_view(name='memory-factory')
# Run the verification commands listed in the skill
```
