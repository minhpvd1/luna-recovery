---
name: academy-factory
description: >
version: 4.0.0
tier: 3
priority: 50
pinned: false
lifecycle: active
---


# 🏭 Academy Factory v2.0 — Tier 1 Meta-Orchestrator

> **TIER 1 META-SKILL** — entry point cho MỌI work với academy-factory.
> Plugin-based architecture: SQLite registry + unified CLI + multi-format pipeline.

> Location: ~/1.academy-factory/
> Factories: book-factory (production, 291 files) + learning-factory (education, 35 files)

## Architecture v2.0 (2026-06-24)

```
academy-factory/
│
├── _engine/                   ← CORE ENGINE (merged _core + _lib + .factory)
│   ├── registry.py             ← SQLite registry (replaces JSON)
│   ├── registry.db             ← FTS5-enabled database
│   ├── standards/              ← Factory schema, naming, quality gate
│   ├── templates/              ← Factory skeleton template
│   ├── tools/                  ← Unified CLI + utilities
│   │   ├── academy.py          ← ⭐ Unified CLI (13 commands)
│   │   ├── validate.py         ← Validate all factories
│   │   ├── scaffold.py         ← Scaffold factory/topic/book
│   │   ├── doctor.py           ← Health check (7 checks)
│   │   ├── create-factory.py   ← Legacy factory creator
│   │   └── list-factories.py   ← Legacy lister
│   ├── plugins/                ← Plugin system
│   │   ├── base.py             ← BasePlugin + PluginManager
│   │   ├── epub_plugin.py      ← MD → EPUB (Pandoc)
│   │   └── html_plugin.py      ← MD → HTML (dark theme)
│   ├── pipeline/               ← Multi-format rendering
│   │   └── __init__.py         ← Pipeline orchestrator
│   ├── vector/                 ← Semantic search
│   │   └── search.py           ← Vector search (sentence-transformers)
│   ├── i18n/                   ← Internationalization
│   │   ├── glossary.py         ← Term glossary manager
│   │   └── locales/            ← vi.yaml, en.yaml
│   ├── events/                 ← Event log directory
│   └── cache/                  ← Build cache
│
├── .ci/                        ← CI/CD workflows
├── _governance/                ← Governance docs
├── _external/                  ← External integrations
│
├── book-factory/               ← ✅ Production (291 files, v2.0.0)
└── learning-factory/           ← ✅ Education (35 files, v3.0.0)
```

**Lưu ý:** Old _core/, _lib/, .factory/ vẫn tồn tại vì factories con dùng internal. KHÔNG xóa.

## Unified CLI — academy.py (13 commands)

```bash
cd ~/1.academy-factory

python3 _engine/tools/academy.py list [--type X] [--status Y]
python3 _engine/tools/academy.py create <slug> --type <type> [--dry-run]
python3 _engine/tools/academy.py validate [--all] [--factory X]
python3 _engine/tools/academy.py search <query>
python3 _engine/tools/academy.py doctor
python3 _engine/tools/academy.py info <slug>
python3 _engine/tools/academy.py stats
python3 _engine/tools/academy.py scan
python3 _engine/tools/academy.py export <slug> --format docx|pdf|html
python3 _engine/tools/academy.py events [--limit N] [--type X]
python3 _engine/tools/academy.py backup
python3 _engine/tools/academy.py restore <file> [--yes] [--list]
python3 _engine/tools/academy.py backups
```

## SQLite Registry

Thay thế JSON (factories-index.json) bằng SQLite + FTS5.

```python
# Direct Python access
from _engine.registry import Registry
db = Registry()
db.list_factories()           # List all
db.get_factory("book-factory")  # Get one
db.search("hermes")           # FTS5 search
db.get_stats()                # Aggregate stats
db.log_event("build", "Built tap-1", "book-factory")
db.close()
```

Tables: `factories`, `content_items`, `events`, `search_index` (FTS5).

## Plugin System

```python
# Create new plugin: _engine/plugins/<name>_plugin.py
from plugins.base import BasePlugin  # MUST use plugins.base, NOT base

class MyPlugin(BasePlugin):
    name = "myformat"
    version = "0.1.0"
    description = "My custom format"

    def execute(self, context):
        input_file = context.get("input")
        # ... render logic ...
        return {"success": True, "output": "path/to/output"}
```

**Pitfall (CRITICAL):** Plugin files MUST use `from base import BasePlugin` (NOT `from plugins.base`). PluginManager adds plugins dir to sys.path. Using `from plugins.base` creates a DIFFERENT BasePlugin class object → issubclass() fails silently. Verified 2026-06-24.

## Multi-Format Pipeline

```python
from _engine.pipeline import Pipeline
pipe = Pipeline()
pipe.render("input.md", formats=["html", "epub"], title="My Book")
pipe.list_formats()  # Available plugins
```

## 120-Scenario Simulation Results (2026-06-24)

| Metric | Before (v1.0) | After (v2.0) | Change |
|--------|--------------|--------------|--------|
| PASS | 35 (29%) | 53 (44%) | +15% |
| FAIL | 55 (46%) | 31 (26%) | -20% |
| WARN | 30 (25%) | 36 (30%) | +5% |

Best categories: ARCH 80%, TOOLING 75%, SCALE 50%
Worst: FUTURE 13%, INTEGRATION 13%

17 items fixed: SQLite registry, event system, unified CLI, validate.py, scaffold.py, doctor.py, cross-factory search, plugin system, MD→HTML, MD→EPUB, dependency checker, logging, health check, cache, i18n, vector search, pipeline orchestrator.

## When to Load

- "tạo factory mới" / "add factory" / "new factory"
- "công xưỡng" / "meta-factory" / "academy-factory"
- "list factories" / "show all factories"
- "validate" / "check factories"
- "scale" / "1000 factories"
- Bất kỳ task liên quan đến ~/1.academy-factory/

## When NOT to Use

- Tạo 1 file .docx → `office-automation`
- Học 1 topic → `learning-factory`
- Viết sách → `book-factory`
- Exam answers → `exam-answer-creation`

## 5 Factory Types

| Type | Examples | Characteristics |
|---|---|---|
| `production` | book-factory | Autonomous, 100% complete output |
| `education` | learning-factory | Progressive, mastery-tracking |
| `research` | research-factory | Paper reading, synthesis |
| `content` | video, podcast, design | Media production |
| `service` | code, data, template | Tool/utility generation |

## Cross-Factory Auto-Links

```
book → learning: Sách → learning track
learning → book: Course → viết sách
research → learning: Report → module
research → book: Research → chapter
video → learning: Video → course material
```

## 3-Stage Roadmap

| Stage | Goal | Status |
|---|---|---|
| **Stage 1** | Bootstrap v2.0 (engine + CLI + plugins) | ✅ DONE 2026-06-24 |
| **Stage 2** | Add 3 future factories (research, video, podcast) | 🔮 Planned |
| **Stage 3** | Scale 10+ factories + community | 🔮 Long-term |

## Pitfalls

1. **Plugin import path.** MUST use `from plugins.base import BasePlugin` in plugin files. `from base` (direct) creates a DIFFERENT class object → issubclass() fails silently. PluginManager adds plugins dir to sys.path, but modules loaded via importlib get separate class hierarchies. See `references/plugin-import-pitfall.md`.
2. **Old dirs still exist.** _core/, _lib/, .factory/ still exist because factories use them internally. KHÔNG xóa. Only meta-level moved to _engine/.
3. **SQLite date adapter.** Python 3.12+ shows DeprecationWarning for default date adapter. Harmless, ignore.
4. **Course ≠ Book ≠ Knowledge.** Course = progressive learning. Book = complete product. Knowledge = tips/insights.
5. **metadata.yaml required.** Every factory, course, book, topic must have metadata.
6. **Standards = guidelines.** Not rigid rules. Flexible per-project.
7. **Self-contained factories.** Each factory works standalone. Linked but autonomous.
8. **scaffold.py creates from template.** Don't manually create factory directories — use scaffold.py or academy.py create.
9. **Registry scan needed after manual changes.** If you add/remove factory directories manually, run `academy.py scan` to update SQLite.
10. **Plugin PluginManager path.** When instantiating PluginManager, pass a Path object or absolute path string. Relative paths work from cwd.

## Version History

| Version | Date | Changes |
|---------|------|---------|
| v4.0.0 | 2026-06-24 | **MAJOR**: Merged _core+_lib+.factory → _engine/. SQLite registry (3 tables + FTS5). 13 CLI commands (academy.py). Plugin system (PluginManager + 2 plugins). Pipeline orchestrator. i18n glossary. Vector search. Backup/restore. 120 scenario simulation: 29%→44% PASS. |
| v3.0.0 | 2026-06-23 | 7-layer architecture. 2 factories. CLI tools. |
| v2.0.0 | 2026-06-23 | Scale verification (7 loops). |
| v1.0.0 | 2026-06-22 | Initial bootstrap. |
| v3.0.0 | 2026-06-23 | 7-layer architecture. 2 factories. JSON registry. |
| v2.0.0 | 2026-06-23 | Initial meta-factory bootstrap |
| v1.0.0 | 2026-06-22 | Academy_fatory initial |

## Related Skills

- `book-factory` — book production
- `learning-factory` — education + knowledge
- `book-design`, `book-render`, `book-planning` — book specifics
- `learning-design`, `learning-planning`, `learning-progress` — learning specifics
- `simulate` — quality check
- `deep-research` — research pipeline
# Verify: skill loaded successfully if this section appears.

## Example

```bash
# Load this skill
skill_view(name='academy-factory')
# Follow the workflow steps
```
