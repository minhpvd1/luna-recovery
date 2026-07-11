---
name: terminal-ops
description: >
  Evidence-first repo execution workflow — run commands, inspect git state,
  debug CI/builds, make narrow fixes, report what changed and what was verified.
  Triggers on 'terminal ops', 'repo execution', 'debug build', 'fix and verify'.
version: 1.2.0
lifecycle: active
tags: [terminal, execution, git, ci, debugging, repo]
related_skills: [systematic-debugging, git-workflow, requesting-code-review]
tier: 3
priority: 50
pinned: false---

# Terminal Ops — Evidence-First Execution

Use when the user wants real repo execution: run commands, inspect git state, debug CI or builds, make a narrow fix, and report exactly what changed and what was verified.


## When to Use

- Task matches this skill's domain
- Need specialized approach for: terminal ops


## Workflow

```
Inspect → Understand → Fix → Verify → Report
```

### Phase 1: Inspect

```bash
# Git state
git status
git log --oneline -10
git diff --stat

# Project structure
tree -L 2 -I 'node_modules|__pycache__|.git|dist|build' --dirsfirst

# Recent changes
git diff HEAD~3 --stat

# CI status
gh run list --limit 5 2>/dev/null
```

### Phase 2: Understand

```bash
# Find the issue
# Check build logs
gh run view <run-id> --log 2>/dev/null

# Check test failures
gh run view <run-id> --log-failed 2>/dev/null

# Check linting
ruff check . 2>/dev/null || eslint . 2>/dev/null

# Check types
mypy . 2>/dev/null || tsc --noEmit 2>/dev/null
```

### Phase 3: Fix

```bash
# Make narrow fix (minimal changes)
# Edit only what's needed

# Verify fix locally
pytest tests/test_failing.py -v 2>/dev/null
npm test 2>/dev/null
```

### Phase 4: Verify

```bash
# Run full test suite
pytest 2>/dev/null || npm test 2>/dev/null

# Run linting
ruff check . 2>/dev/null || eslint . 2>/dev/null

# Run type check
mypy . 2>/dev/null || tsc --noEmit 2>/dev/null

# Check git diff
git diff --stat
git diff
```

### Phase 5: Report

```
TERMINAL OPS REPORT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Problem: [what was broken]
Root cause: [why it was broken]
Fix: [what was changed]
Files changed: [list]
Tests: [pass/fail count]
Verification: [what was tested]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Evidence Rules

1. **Show, don't tell** — paste actual command output, not summaries
2. **Verify before reporting** — run tests BEFORE saying "fixed"
3. **Minimal changes** — fix only what's broken, don't refactor
4. **Git diff review** — always review `git diff` before committing

## Capability Assessment (125 scenarios, 5 loops)

When HM asks "khả năng terminal" or "kiểm tra terminal" — run 5-loop assessment:

| Loop | Category | Scenarios | Check |
|:-----|:---------|:----------|:------|
| 1 | Core Terminal | 25 | python, node, go, java, git, docker, gh, CLI tools |
| 2 | Web/Scraping | 25 | curl, wget, browsers, playwright, ddgr, requests, bs4 |
| 3 | Dev/System | 25 | git ops, compilation, venv, package managers, system tools |
| 4 | Edge Cases | 25 | Unicode, spaces, symlinks, pipes, signals, env vars, disk |
| 5 | Future/Integration | 25 | venvs, configs, MCP, cloud, backups, project structures |

**Scoring:** 95-100% = perfect, 85-94% = good, 70-84% = OK, <70% = weak.

**Quick check (10 commands):**
```bash
python3 --version && node --version && go version && git --version && \
docker --version && gh --version && which bat fd rg fzf jq yq && \
curl -s -o /dev/null -w '%{http_code}' https://google.com && echo "ALL OK"
```

**Free web tools stack (no API key):** ddgr (search), playwright (JS SPA), undetected-chromedriver (anti-bot, 12.7K⭐), botasaurus (scraper, 4.8K⭐), requests+bs4 (HTTP+parse).

**Pitfall:** PEP 668 blocks `pip install` to system on Ubuntu 26.04. Use `~/.hermes/venv/ml/` venv.

Detail: `references/capability-assessment.md`.

## Execution Report Template

```
TERMINAL OPS REPORT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Problem: [what was broken]
Root cause: [why it was broken]
Fix: [what was changed]
Files changed: [list]
Tests: [pass/fail count]
Verification: [what was tested]
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
```

## Evidence Rules

1. Show, don't tell — paste actual command output
2. Verify before reporting — run tests before saying "fixed"
3. Minimal changes — fix only what's broken
4. Git diff review — always review before committing

## Pitfalls

1. **Don't commit without tests** — always verify tests pass before `git commit`
2. **Don't refactor while fixing** — separate refactoring from bug fixes. Different commits.
3. **Check git status first** — uncommitted changes may interfere. `git stash` if needed.
4. **CI may differ from local** — local pass ≠ CI pass. Check CI environment (OS, Node version, Python version).
5. **Don't force push** — use `--force-with-lease` if absolutely necessary. Warn before force push.
6. **Timeout on long tests** — set timeout for test commands. Don't wait forever.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.
- **Terminal redacts API keys** — the terminal tool replaces strings matching token/key patterns with `***`. NEVER inline API keys in terminal commands. Workaround: read key from .env file inside a Python script, or use `source ~/.hermes/.env` then `$VAR_NAME` (but even `$VAR` values get redacted if they look like tokens). Best approach: write a Python script with `write_file` that reads the key internally, then execute the script.
- **Heredoc + f-strings = SyntaxError** — writing Python scripts via terminal heredoc (`cat > file.py << 'EOF'`) fails when the script contains f-strings with escaped quotes or embedded `$()` expressions. The shell interprets these BEFORE Python sees them. Workaround: use `write_file` tool to create .py files, or use simple string concatenation (`"text" + var`) instead of f-strings in heredoc scripts.
- **Cloudflare blocks urllib** — Python `urllib` gets 403/1010 from Cloudflare-protected APIs. Always use `curl` with `-H "User-Agent: Mozilla/5.0"` header, or `requests` library with proper User-Agent.
- **No shell-level background wrappers (`nohup`, `&`, `disown`)** — Hermes blocks these in foreground terminal commands with a hard error. For long-running servers/watchers/CI pollers, use `terminal(command=..., background=true)` so Hermes tracks lifecycle. Then `process(action="poll")` / `process(action="wait")` to monitor. Pair `background=true` with `notify_on_complete=true` for bounded tasks (tests, builds) so the system pings you on exit; leave it off for long-lived servers. NEVER combine `background=true` with `watch_patterns` (mutually exclusive; watch_patterns will be dropped).
- **Codex CLI `--skip-git-repo-check` placement** — flag must come AFTER the subcommand, not before. `codex --skip-git-repo-check exec "..."` fails with "unexpected argument"; correct form is `codex exec --skip-git-repo-check "..."`. Same pattern for many Codex/Claude CLI subcommands.

## Verification

```bash
# Check git available
git --version && echo "✅ git: OK"

# Check gh CLI
gh --version && echo "✅ gh: OK"

# Check current repo
git rev-parse --show-toplevel 2>/dev/null && echo "✅ in git repo" || echo "⚠️ not in git repo"
```


## Examples

```bash
# Trigger: skill_view(name='terminal-ops')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- systematic-debugging — structured debugging workflow
- git-workflow — git branching and commit conventions
- requesting-code-review — pre-commit verification

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

