---
name: ecc-cmd-update-docs
description: >
  Sync documentation from source-of-truth files such as schemas, configs,
  and code. Triggers on 'update docs', 'sync docs', 'generate docs'.
version: 1.1.0
lifecycle: active
tags: [docs, sync, generation, documentation]
related_skills: [code-wiki, release-notes, codebase-inspection]
tier: 3
priority: 50
pinned: false---

# Update Docs Command

Sync documentation from source-of-truth files.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: ecc cmd update docs


## Sources of Truth

| Source | Generates | Tool |
|--------|-----------|------|
| Code comments | API docs | JSDoc, Sphinx, pdoc |
| Schema files | Data model docs | JSON Schema → Markdown |
| Config files | Configuration docs | YAML → Markdown |
| OpenAPI spec | REST API docs | Swagger → Markdown |
| README.md | Project overview | Manual or template |

## Usage

```bash
/update-docs [scope] [--format md|html]

# scope: api, config, schema, all
```

## Implementation

### Code → API Docs

```bash
# Python: pdoc
pip install pdoc
pdoc --html --output-dir docs/ src/

# JavaScript: JSDoc
npx jsdoc src/ -d docs/

# TypeScript: TypeDoc
npx typedoc src/ --out docs/
```

### Schema → Data Model Docs

```python
import json

def schema_to_markdown(schema_file):
    """Convert JSON Schema to Markdown."""
    with open(schema_file) as f:
        schema = json.load(f)
    
    lines = [f"# {schema.get('title', 'Schema')}\n"]
    lines.append(schema.get('description', '') + '\n')
    
    for prop_name, prop in schema.get('properties', {}).items():
        lines.append(f"### {prop_name}")
        lines.append(f"- Type: `{prop.get('type', 'unknown')}`")
        lines.append(f"- Description: {prop.get('description', 'N/A')}")
        if 'enum' in prop:
            lines.append(f"- Values: {', '.join(str(v) for v in prop['enum'])}")
        lines.append('')
    
    return '\n'.join(lines)
```

### Config → Configuration Docs

```python
import yaml

def config_to_markdown(config_file):
    """Convert YAML config to Markdown."""
    with open(config_file) as f:
        config = yaml.safe_load(f)
    
    lines = ["# Configuration\n"]
    for key, value in config.items():
        lines.append(f"## {key}")
        if isinstance(value, dict):
            for k, v in value.items():
                lines.append(f"- `{k}`: {v}")
        else:
            lines.append(f"- Value: `{value}`")
        lines.append('')
    
    return '\n'.join(lines)
```

## Documentation Sources

| Source | Generate | Tool |
|--------|----------|------|
| Code comments | API docs | pdoc, JSDoc, TypeDoc |
| Schema files | Data model | JSON Schema → MD |
| Config files | Config docs | YAML → MD |
| OpenAPI spec | REST API | Swagger → MD |
| README | Overview | Template |

## Update Script

```bash
#!/bin/bash
# update-docs — sync documentation
TARGET="${1:-.}"

echo "Updating docs for: $TARGET"

# Python docs
if which pdoc > /dev/null 2>&1; then
    pdoc --html --output-dir docs/ "$TARGET"/*.py 2>/dev/null
    echo "✅ Python docs updated"
fi

# JS/TS docs
if which typedoc > /dev/null 2>&1; then
    typedoc "$TARGET"/src --out docs/ 2>/dev/null
    echo "✅ TypeScript docs updated"
fi

# Schema docs
for schema in "$TARGET"/*.json; do
    [ -f "$schema" ] || continue
    python3 -c "
import json
with open('$schema') as f: s = json.load(f)
print(f'# {s.get(\"title\", \"Schema\")}')
for p, v in s.get('properties', {}).items():
    print(f'- {p}: {v.get(\"type\", \"unknown\")}')
" > "${schema%.json}.md" 2>/dev/null
done
echo "✅ Schema docs updated"
```

## Pitfalls

1. **Don't manually edit generated docs** — changes will be overwritten on next sync. Edit the source, regenerate.
2. **Doc drift** — if docs haven't been regenerated in weeks, they're probably stale. Automate regeneration.
3. **Format choice** — Markdown for README/wiki, HTML for hosted docs. Match your audience.
4. **Large codebases** — generating docs for 1000+ files takes time. Scope to changed files only.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Check doc tools
for tool in pdoc jsdoc typedoc; do
    which $tool 2>/dev/null || npx $tool --version 2>/dev/null && echo "✅ $tool: available" || echo "⚠️ $tool: not installed"
done

# Check docs exist
ls docs/ 2>/dev/null && echo "✅ docs/: found" || echo "⚠️ docs/: not found"
```

## Cross-References

- code-wiki — generate wiki documentation
- release-notes — generate changelog
- codebase-inspection — analyze codebase structure

## Integration

- Works with other skills in the same category
- Can be chained with related workflows



## Examples

```bash
# Trigger: skill_view(name='ecc-cmd-update-docs')
# Category: software-development
# Follow numbered steps, verify after each major step

# Usage
skill_view ecc-cmd-update-docs
# Apply pattern
# Verify result
```
