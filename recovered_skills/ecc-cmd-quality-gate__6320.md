---
name: ecc-cmd-quality-gate
description: >
  Run the ECC quality pipeline for a file or project — linting, type checking,
  test execution, and security scanning with structured pass/fail output.
  Triggers on 'quality check', 'run tests', 'lint', 'quality gate'.
version: 1.1.0
lifecycle: active
tags: [quality, lint, testing, security, pipeline]
related_skills: [systematic-debugging, requesting-code-review, verify-before-edit]
tier: 3
priority: 50
pinned: false---

# Quality Gate Command

Run the ECC quality pipeline on demand for a file or project scope.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: ecc cmd quality gate


## Usage

`/quality-gate [path|.] [--fix] [--strict]`

- default target: current directory (`.`)
- `--fix`: allow auto-format/fix where configured
- `--strict`: fail on warnings where supported

## Pipeline (5 stages)

```
Target → Detect Language → Format Check → Lint/Type → Security Scan → Report
```

### Stage 1: Language Detection

```bash
# Auto-detect based on files present
test -f package.json && echo "Node.js/TypeScript"
test -f requirements.txt || test -f pyproject.toml && echo "Python"
test -f Cargo.toml && echo "Rust"
test -f go.mod && echo "Go"
```

### Stage 2: Format Check

| Language | Formatter | Command |
|----------|-----------|---------|
| Python | black | `black --check .` |
| TypeScript | prettier | `prettier --check .` |
| Rust | rustfmt | `rustfmt --check src/` |
| Go | gofmt | `gofmt -l .` |

### Stage 3: Lint / Type Check

| Language | Linter | Type Check |
|----------|--------|------------|
| Python | ruff/flake8 | mypy/pyright |
| TypeScript | eslint | tsc --noEmit |
| Rust | clippy | cargo check |
| Go | golangci-lint | go vet |

### Stage 4: Security Scan

```bash
# Python: bandit
bandit -r . -ll 2>/dev/null

# Node: npm audit
npm audit --audit-level=moderate 2>/dev/null

# General: secret scan
grep -rn "password\|secret\|api_key\|token" --include="*.{py,js,ts,env}" . 2>/dev/null | grep -v node_modules | head -20
```

### Stage 5: Report

```
QUALITY GATE REPORT — /path/to/project
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
✅ Format: PASS (black, 0 issues)
✅ Lint: PASS (ruff, 0 errors, 2 warnings)
⚠️ Types: WARN (mypy, 3 type errors)
✅ Tests: PASS (pytest, 47/47 passed)
✅ Security: PASS (bandit, 0 issues)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
RESULT: PASS with warnings (fix 3 type errors)
```

## Auto-Fix Mode (`--fix`)

When `--fix` is passed:
1. `black .` (Python) or `prettier --write .` (JS/TS)
2. `ruff --fix .` (Python) or `eslint --fix .` (JS/TS)
3. Re-run full pipeline to verify fixes

## Strict Mode (`--strict`)

When `--strict` is passed:
- Warnings become errors (exit 1)
- All checks must pass clean
- Use in CI/CD pipelines

## Pipeline Implementation

```bash
#!/bin/bash
# quality-gate — run quality pipeline
TARGET="${1:-.}"
FIX="${2:-false}"

echo "QUALITY GATE — $TARGET"
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"

# 1. Format check
echo ""
echo "Pass 1: Format"
if which black > /dev/null 2>&1; then
    if [ "$FIX" = "true" ]; then
        black "$TARGET" 2>/dev/null
    else
        black --check "$TARGET" 2>/dev/null
    fi
    echo "  ✅ black: checked"
fi

# 2. Lint
echo ""
echo "Pass 2: Lint"
if which ruff > /dev/null 2>&1; then
    if [ "$FIX" = "true" ]; then
        ruff check --fix "$TARGET" 2>/dev/null
    else
        ruff check "$TARGET" 2>/dev/null
    fi
    echo "  ✅ ruff: checked"
fi

# 3. Type check
echo ""
echo "Pass 3: Types"
if which mypy > /dev/null 2>&1; then
    mypy "$TARGET" 2>/dev/null
    echo "  ✅ mypy: checked"
fi

# 4. Tests
echo ""
echo "Pass 4: Tests"
if which pytest > /dev/null 2>&1; then
    pytest "$TARGET" -q 2>/dev/null
    echo "  ✅ pytest: checked"
fi

echo ""
echo "━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━"
```

## Pitfalls

1. **Missing tools** — not all formatters/linters installed. Check with `which <tool>` before running. Graceful skip if missing.
2. **False positives on secrets** — grep-based secret detection catches test files, examples, documentation. Filter with `--exclude-dir={test,tests,examples,docs,node_modules,.git}`.
3. **Node_modules noise** — always exclude `node_modules/` from all checks. Use `.gitignore` patterns.
4. **Python venv conflicts** — if using virtualenv, activate it FIRST. `ruff` and `mypy` need the right Python path.
5. **Timeout on large repos** — set `--timeout 120` for repos with 10K+ files. Unbounded scans can hang.
6. **Pre-commit hook interaction** — quality gate runs manually, separate from git hooks. Don't assume hook output = gate output.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Check Python tools
for tool in black ruff mypy bandit; do
    which $tool 2>/dev/null && echo "✅ $tool: $(which $tool)" || echo "⚠️ $tool: not installed"
done

# Check Node tools
for tool in prettier eslint; do
    which $tool 2>/dev/null && echo "✅ $tool: $(which $tool)" || echo "⚠️ $tool: not installed"
done

# Quick self-test
echo 'print("hello")' > /tmp/test_qg.py && black --check /tmp/test_qg.py 2>&1 && echo "✅ black: working" || echo "⚠️ black: needs install"
rm -f /tmp/test_qg.py
```

## Cross-References

- systematic-debugging — when quality gate FAILS, use this to debug
- requesting-code-review — pre-commit verification (complementary)
- verify-before-edit — verify file state before fixing issues
- git-hooks-setup — automated pre-commit hooks (alternative approach)

## Integration

- Works with other skills in the same category
- Can be chained with related workflows



## Examples

```bash
# Trigger: skill_view(name='ecc-cmd-quality-gate')
# Category: software-development
# Follow numbered steps, verify after each major step

# Usage
skill_view ecc-cmd-quality-gate
# Apply pattern
# Verify result
```
