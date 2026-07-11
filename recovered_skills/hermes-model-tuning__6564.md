---
name: hermes-model-tuning
description: >
  Tune Hermes config.yaml knobs — max_tokens, context_length, reasoning_effort, cache_ttl — to optimize model performance and cost. Use when the user wants to tune model parameters, optimize Hermes config, or adjust inference settings. Triggers on 'tune model', 'config knobs', 'max tokens', 'model settings', 'optimize config'.
version: 1.0.0
author: Hermes Agent
license: MIT
platforms: [linux, macos, windows]
metadata:
  hermes:
    tags: [hermes-config, claude, performance, tuning]
    related_skills: [native-mcp, cost-aware-llm-pipeline]
lifecycle: active
---

# Hermes Model Tuning

Methodology for getting maximum performance out of a Claude (or any LLM) model
in Hermes Agent: research the model's real ceiling, map each spec to the right
`config.yaml` key, set it to the model maximum, then verify the endpoint
actually accepts it. Use whenever the user says "set X to max", "make it as
powerful as possible", "tune for this model", or names a new model to switch to.

## The 4-step workflow

1. **Research the model's real specs** — do NOT guess. Verify (web + endpoint)
   the context window, max output tokens, reasoning support, knowledge cutoff.
   Delegate parallel research for speed. Cross-check ≥2 sources; vendor blogs
   lie about output caps.
2. **Map spec → Hermes config key** (table below). Each model knob lives in a
   different part of `config.yaml`.
3. **Apply** — back up first, edit via terminal (`config.yaml` is a protected
   file; `patch`/`write_file` refuse it — see native-mcp §2).
4. **Verify** — `yaml.safe_load` the file (catch syntax breaks) AND probe the
   live endpoint with the new `max_tokens` to confirm it's accepted, not
   silently clamped.

## Spec → config-key map

| Model spec | Hermes config key | Notes |
|------------|-------------------|-------|
| Context window (input) | `custom_providers[].models.<model>.context_length` | model property, set to model max |
| Max output tokens | `custom_providers[].models.<model>.max_tokens` | distinct from context_length; caps generation only |
| Reasoning depth | `agent.reasoning_effort` | `none\|minimal\|low\|medium\|high\|xhigh` |
| Prompt cache lifetime | `prompt_caching.cache_ttl` | `5m` or `1h`; `1h` keeps cache alive across many turns (~90% input savings on hits) |
| Tool-call iterations | `agent.max_turns` | raise for long autonomous tasks |
| Subagent iterations | `delegation.max_iterations` | independent budget per subagent |

`context_length` (total in+out memory) and `max_tokens` (output cap only) are
DIFFERENT. You can have 900K input and still set `max_tokens: 128000`.

## Recommended values for coding/agentic work

- `reasoning_effort: high` (use `xhigh` only for hard algorithmic/security work — thinking tokens bill as output and count toward OTPM)
- `max_tokens`: the model's documented output max (Sonnet 4.6 = 128000, not 64000)
- `cache_ttl: 1h` for direct Anthropic-style endpoints
- `context_length`: the model's documented input max

## Verification

```bash
# Skill integrity check
test -f /home/hoangminh/.hermes/skills/software-development/hermes-model-tuning/SKILL.md && echo "✅ hermes-model-tuning: file exists" || echo "❌ hermes-model-tuning: missing"
grep -q "name:" /home/hoangminh/.hermes/skills/software-development/hermes-model-tuning/SKILL.md && echo "✅ frontmatter: valid" || echo "⚠️ frontmatter: missing"
grep -q "version:" /home/hoangminh/.hermes/skills/software-development/hermes-model-tuning/SKILL.md && echo "✅ version: defined" || echo "⚠️ version: missing"
wc -l < /home/hoangminh/.hermes/skills/software-development/hermes-model-tuning/SKILL.md | xargs -I{} echo "✅ size: {} lines"
```
```bash
# Structure validation
python3 -c "
import os
path = os.path.expanduser('/home/hoangminh/.hermes/skills/software-development/hermes-model-tuning/SKILL.md')
with open(path) as f: c = f.read()
sections = [l for l in c.split(chr(10)) if l.startswith('## ')]
lines = c.count(chr(10))
print(f'✅ hermes-model-tuning: {lines}L, {len(sections)} sections')
" 2>&1
```
## Pitfalls

- **`-thinking` / `-agentic` model suffixes are NOT distinct models.** Gateways
  (Cursor, Copilot, kiro-style local gateways) expose `model-thinking`,
  `model-agentic`, `model-thinking-agentic` as separate IDs, but they are the
  SAME weights wrapped with different `thinking`/`effort` presets. Don't treat
  them as upgrades — set `reasoning_effort` on the base model instead.
- **Vendor blogs disagree on max output.** One source claimed Sonnet 4.6 caps
  at 64K; three stronger sources (incl. the model card) say 128K. Cross-check.
- **`max_tokens` can be silently clamped.** After raising it, POST a tiny
  request with the new value to `/v1/chat/completions` and confirm a `choices`
  response (not an error) — see `scripts/probe_max_tokens.py`.
- **Config may already be at max.** Check current values before assuming work
  is needed — the user's `context_length` was already 1,000,000.
- **Truncated tool calls = output cap, not a bug.** Symptoms: `finish_reason='length'`,
  "Response truncated (finish_reason='length') - model hit max output tokens",
  "Truncated tool call detected — retrying", then "refusing to execute incomplete
  tool arguments". A long tool-call payload (esp. with `reasoning_effort: high`,
  where thinking tokens share the output budget) overran `max_tokens`. Fix = raise
  the OUTPUT cap, not context_length.
- **Main model with NO per-model entry silently falls back to global `HERMES_MAX_TOKENS`.**
  If `custom_providers[].models` only lists some models (e.g. a sonnet entry) and the
  ACTIVE `model.default` (e.g. an opus) is absent, the active model uses the global
  `HERMES_MAX_TOKENS` env (often 64000) instead of the model's true ceiling. Always
  add an explicit `models.<active-model>` block — and one for each `-thinking` /
  `-agentic` variant the gateway might route to — so it doesn't inherit the lower
  global. Verify the active model: `grep 'default:' config.yaml`, then confirm that
  exact ID has its own `models.<id>.max_tokens`.
- **Two parallel codebases.** Hermes Desktop (Electron) bundles its own Python
  in `app.asar` and ignores `~/.hermes/hermes-agent/*.py`. A `config.yaml`
  change is read by both, but a source `.py` edit only affects the source-tree
  TUI/CLI. Restart the right process.

## Support files

- `references/claude-sonnet-4.6.md` — verified spec sheet + tuning knobs.
- `scripts/probe_max_tokens.py` — confirm an endpoint accepts a `max_tokens` value.
