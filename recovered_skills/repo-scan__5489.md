---
name: repo-scan
description: >
  Cross-stack source code asset audit — classify every file by language,
  identify dead code, measure code-to-dependency ratio. Triggers on
  'repo scan', 'code audit', 'dead code', 'codebase overview'.
version: 1.1.0
lifecycle: active
tags: [repo, scan, audit, codebase, dead-code, dependencies]
related_skills: [codebase-inspection, code-wiki, repo-scan]
tier: 3
priority: 50
pinned: false---

# Repo Scan — Cross-Stack Codebase Audit

> Every ecosystem has its own dependency manager, but no tool looks across C++, Android, iOS, and Web to tell you: how much code is actually yours, what's third-party, and what's dead weight.

## When to Use

- Taking over a large legacy codebase and need a structural overview
- Before major refactoring — identify what's core, what's duplicate, what's dead
- Auditing third-party dependencies for security or bloat
- Estimating technical debt

## Scan Categories

| Category | What It Finds |
|----------|--------------|
| Language breakdown | Lines of code per language |
| File classification | Source / config / test / doc / generated |
| Dead code | Unreferenced files, unused imports |
| Dependency analysis | Direct vs transitive, outdated, vulnerable |
| Code duplication | Similar/identical code blocks |
| Complexity hotspots | Files with highest cyclomatic complexity |

## Implementation

### Quick Scan (30 seconds)

```bash
# Language breakdown with pygount
pygount --format=summary .

# Or with cloc (if installed)
cloc --by-percent .

# File type distribution
find . -type f -name '*.*' | sed 's/.*\.//' | sort | uniq -c | sort -rn | head -20
```

### Dead Code Detection

```bash
# Python: unused imports
pylint --disable=all --enable=W0611 . 2>/dev/null

# JavaScript/TypeScript: unused exports
npx ts-prune 2>/dev/null

# General: files not referenced anywhere
for f in $(find . -name '*.py' -not -path '*/test*'); do
    basename=$(basename "$f" .py)
    refs=$(rg -l "$basename" --type py | wc -l)
    [ "$refs" -le 1 ] && echo "⚠️ Possibly unused: $f"
done
```

### Dependency Analysis

```bash
# Python
pip list --outdated 2>/dev/null
pip-audit 2>/dev/null  # security vulnerabilities

# Node.js
npm outdated 2>/dev/null
npm audit 2>/dev/null

# Go
go list -m -u all 2>/dev/null
```

### Complexity Hotspots

```bash
# Python: find high-complexity files
radon cc . -a -nc 2>/dev/null | head -20

# JavaScript: find large files
find . -name '*.js' -o -name '*.ts' | xargs wc -l | sort -rn | head -20
```

## Output Format

```
REPO SCAN REPORT — /path/to/project
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Languages: Python (45%), TypeScript (35%), CSS (10%), Other (10%)
Total files: 1,247 | Source: 834 | Test: 201 | Config: 89 | Doc: 67 | Other: 56

Code Ownership
  Your code:     67% (834 files)
  Dependencies:  28% (node_modules, venv)
  Generated:      5% (build output)

Dead Code Candidates
  ⚠️ src/utils/old_helper.py — 0 references
  ⚠️ src/components/unused_widget.tsx — 0 references
  ⚠️ lib/deprecated_api.py — only referenced by tests

Dependency Health
  Outdated: 12 packages
  Vulnerable: 2 packages (1 critical)
  Unused: 5 packages (not imported anywhere)

Complexity Hotspots
  🔴 src/core/engine.py — complexity 47 (very high)
  🟠 src/services/auth.ts — complexity 28 (high)
  🟡 src/utils/parser.py — complexity 15 (moderate)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Pitfalls

1. **Generated code** — `node_modules/`, `__pycache__/`, `dist/`, `build/` must be excluded. Use `.gitignore` patterns.
2. **False dead code** — dynamic imports (`__import__`, `importlib`), string references, and configuration files may appear unused but aren't.
3. **Language detection** — `.h` files could be C or C++. `.m` files could be Objective-C or MATLAB. Check project context.
4. **Large repos** — scanning 100K+ files takes minutes. Use `--max-depth 3` or scan specific directories.
5. **Dependency ≠ unused** — a package might not be imported directly but used via CLI, build tool, or plugin system.
6. **Complexity scores** — high complexity doesn't mean bad code. Some algorithms ARE complex. Use as a flag for review, not a verdict.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Check tools available
for tool in pygount cloc radon pip-audit; do
    which $tool 2>/dev/null && echo "✅ $tool: available" || echo "⚠️ $tool: not installed"
done

# Quick self-test
cd /tmp && mkdir -p scan_test && cd scan_test
echo 'def hello(): print("hi")' > test.py
pygount . 2>/dev/null && echo "✅ pygount: working" || echo "⚠️ pygount: not installed"
cd /tmp && rm -rf scan_test
```


## Examples

```bash
# Trigger: skill_view(name='repo-scan')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- codebase-inspection — pygount-based line counting (complementary)
- code-wiki — generate documentation from scanned codebase
- security-audit — dependency vulnerability scanning

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

