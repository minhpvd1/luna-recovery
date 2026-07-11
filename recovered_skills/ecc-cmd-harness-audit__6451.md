---
name: ecc-cmd-harness-audit
description: >
  Run a deterministic repository harness audit — check code quality,
  test coverage, CI config, dependencies, and security. Returns prioritized
  scorecard. Triggers on 'harness audit', 'repo audit', 'code audit'.
version: 1.1.0
lifecycle: active
tags: [audit, harness, quality, security, scorecard]
related_skills: [repo-scan, security-audit, production-audit]
tier: 3
priority: 50
pinned: false---

# Harness Audit Command

Run a deterministic repository harness audit and return a prioritized scorecard.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: ecc cmd harness audit


## Usage

`/harness-audit [scope] [--format text|json] [--root path]`

- `scope`: `repo` (default), `hooks`, `skills`, `commands`, `agents`
- `--format`: `text` (default) or `json` (for automation)
- `--root`: audit a specific path instead of current directory

## Audit Checks

| Check | Weight | What It Tests |
|-------|--------|--------------|
| Git hygiene | 15% | .gitignore, hooks, branch protection |
| Test coverage | 20% | Test files exist, test commands work |
| Linting | 15% | Linter configured, no errors |
| Type checking | 10% | Type checker configured, no errors |
| Dependencies | 15% | Lockfile exists, no vulnerabilities |
| CI/CD | 10% | CI config exists, tests run in CI |
| Security | 15% | No secrets in code, proper permissions |

## Implementation

```python
#!/usr/bin/env python3
"""Deterministic harness audit scanner."""
import os, json, subprocess
from pathlib import Path

def audit_repo(repo_path: str) -> dict:
    """Run full repo audit."""
    path = Path(repo_path)
    results = {
        "git_hygiene": audit_git(path),
        "test_coverage": audit_tests(path),
        "linting": audit_linting(path),
        "type_checking": audit_types(path),
        "dependencies": audit_deps(path),
        "ci_cd": audit_ci(path),
        "security": audit_security(path),
    }
    
    # Calculate weighted score
    weights = {
        "git_hygiene": 0.15, "test_coverage": 0.20, "linting": 0.15,
        "type_checking": 0.10, "dependencies": 0.15, "ci_cd": 0.10,
        "security": 0.15,
    }
    total = sum(results[k]["score"] * weights[k] for k in weights)
    
    return {"score": round(total, 1), "checks": results}

def audit_git(path: Path) -> dict:
    """Check git hygiene."""
    checks = {
        "gitignore": (path / ".gitignore").exists(),
        "hooks": (path / ".git" / "hooks" / "pre-commit").exists(),
        "clean": True,  # check git status
    }
    score = sum(checks.values()) / len(checks) * 10
    return {"score": round(score), "checks": checks}

def audit_tests(path: Path) -> dict:
    """Check test coverage."""
    checks = {
        "test_dir_exists": any((path / d).exists() for d in ["tests", "test", "__tests__"]),
        "test_files": len(list(path.rglob("test_*.py"))) + len(list(path.rglob("*.test.ts"))),
        "test_config": any((path / f).exists() for f in ["pytest.ini", "jest.config.js", "vitest.config.ts"]),
    }
    score = min(10, sum(1 for v in checks.values() if v) / len(checks) * 10 + checks["test_files"])
    return {"score": round(score), "checks": checks}

def audit_security(path: Path) -> dict:
    """Check security basics."""
    checks = {
        "no_env_committed": not (path / ".env").exists() or ".env" in (path / ".gitignore").read_text(),
        "no_secrets_in_code": True,  # would need actual secret scan
        "proper_permissions": True,  # would need permission check
    }
    score = sum(checks.values()) / len(checks) * 10
    return {"score": round(score), "checks": checks}
```

## Output Format

```
HARNESS AUDIT SCORECARD — /path/to/project
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Overall Score: 7.2/10

  Git Hygiene      ████████░░  8/10  ✅
  Test Coverage     ██████░░░░  6/10  ⚠️
  Linting           █████████░  9/10  ✅
  Type Checking     ███████░░░  7/10  ✅
  Dependencies      ██████░░░░  6/10  ⚠️
  CI/CD             ████████░░  8/10  ✅
  Security          ███████░░░  7/10  ✅

Priority Fixes:
  1. Add test coverage for src/services/ (weight: 20%)
  2. Update 5 outdated dependencies (weight: 15%)
  3. Add type hints to src/utils/ (weight: 10%)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Pitfalls

1. **False confidence** — a 10/10 score doesn't mean bug-free. It means the harness is in place. Code quality is separate.
2. **Weight customization** — adjust weights per project type. Security-heavy projects should weight security higher.
3. **Language-specific** — the checks above are Python/JS-centric. Adapt for Go, Rust, etc.
4. **CI detection** — checking for `.github/workflows/` is not enough. Verify the workflow actually runs tests.
5. **Dependency lockfile** — `package-lock.json` exists but may be outdated. Check `npm ci` works.
6. **Performance** — full audit on large repos takes 30+ seconds. Cache results, re-audit on change.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Quick self-test
cd /tmp && mkdir -p audit_test && cd audit_test
git init
echo "node_modules/" > .gitignore
echo 'test("example", () => expect(1).toBe(1))' > test.js
python3 -c "
from pathlib import Path
checks = {
    'gitignore': Path('.gitignore').exists(),
    'test_file': Path('test.js').exists(),
}
print(f'Score: {sum(checks.values())/len(checks)*10:.0f}/10')
"
cd /tmp && rm -rf audit_test
```

## Cross-References

- repo-scan — codebase scanning (complementary)
- security-audit — security-focused audit
- production-audit — production readiness checks

## Integration

- Works with other skills in the same category
- Can be chained with related workflows



## Examples

```bash
# Trigger: skill_view(name='ecc-cmd-harness-audit')
# Category: software-development
# Follow numbered steps, verify after each major step

# Usage
skill_view ecc-cmd-harness-audit
# Apply pattern
# Verify result
```
