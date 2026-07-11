---
name: codex-monitoring
description: Monitor and observe Codex subagent execution. Use when running multiple Codex tasks or need visibility into what Codex is doing. Triggers on monitor, observe, track, status, progress.
---

# Codex Monitoring

## Check Codex Health
```bash
codex doctor --summary
```

## Check Active Sessions
```bash
codex sessions list
```

## Monitor codex exec (JSON output)
```bash
codex exec --json "task" | jq '.type'
```
→ Event types: turn.started, item.*, turn.completed, error

## Track Subagent Progress
- Each subagent returns status
- Check completion/failure
- Collect results

## Logging
```bash
codex exec "task" 2> codex.log
```
→ stderr has progress info
→ stdout has final result

## Rules
- Always capture output
- Check exit codes
- Log errors for debugging
- Report status to user
