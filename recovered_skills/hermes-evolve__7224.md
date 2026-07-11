---
name: hermes-evolve
description: >
  Auto-evolve and auto-merge Hermes skills using DSPy + GEPA optimization pipeline — evolves skill content, runs constraint gates, and merges improvements into main. Use when the user wants to improve existing skills automatically, run the skill evolution pipeline, or optimize skill quality. Triggers on 'evolve skills', 'auto-improve', 'optimize skills', 'GEPA', 'DSPy evolution'.
version: 1.0.1
lifecycle: active
tier: 3
priority: 50
pinned: false---

# 🧬 hermes-evolve — Tự động tiến hóa Hermes Skills


## When to Use

- Task matches this skill's domain
- Need specialized approach for: hermes evolve


## Khi nào dùng

- Anh muốn cải thiện một skill cụ thể
- Chạy định kỳ để tự động nâng cấp skills theo session history
- Sau khi /do phát hiện skill nào đang yếu

## Setup (đã có sẵn)

```
Repo:  ~/hermes-agent-self-evolution
Venv:  ~/hermes-agent-self-evolution/.venv
HERMES_AGENT_REPO: ~/.hermes/hermes-agent
```

## Chạy evolution

### Cơ bản — evolve 1 skill, auto-merge nếu cải thiện

```bash
cd ~/hermes-agent-self-evolution
.venv/bin/python -m evolution.skills.evolve_skill \
  --skill <tên-skill> \
  --iterations 10 \
  --eval-source synthetic \
  --hermes-repo ~/.hermes/hermes-agent \
  --auto-merge
```

### Dùng session history thật (tốt hơn synthetic)

```bash
.venv/bin/python -m evolution.skills.evolve_skill \
  --skill <tên-skill> \
  --iterations 10 \
  --eval-source sessiondb \
  --hermes-repo ~/.hermes/hermes-agent \
  --auto-merge
```

### Dry-run — kiểm tra setup trước

```bash
.venv/bin/python -m evolution.skills.evolve_skill \
  --skill <tên-skill> \
  --dry-run \
  --hermes-repo ~/.hermes/hermes-agent
```

## Auto-merge pipeline

Khi --auto-merge và improvement > 0 + constraints pass:

```
evolve skill
  → git checkout -b evolve/<skill>-<timestamp>
  → copy evolved_skill.md → skills/<path>/SKILL.md
  → git commit (với metrics đầy đủ)
  → git push + gh pr create
  → gh pr merge --squash --auto
  → git checkout main
```

Nếu không có remote (local only) → squash merge thẳng vào main.

## Constraints gate (bắt buộc pass trước khi merge)

- ✅ Size ≤ 15KB
- ✅ Growth ≤ 20% so với baseline
- ✅ Non-empty
- ✅ Valid YAML frontmatter (name + description)
- ✅ improvement > 0 trên holdout set

## Skills nên evolve trước

Tier 1 — ROI cao nhất, risk thấp:
- github-code-review — dùng nhiều, có clear success metric
- systematic-debugging — dùng thường xuyên
- do — core research pipeline
- chom — core absorption pipeline

## Output

Mỗi run lưu vào ~/hermes-agent-self-evolution/output/<skill>/<timestamp>/:
- evolved_skill.md — skill đã evolve
- baseline_skill.md — bản gốc để so sánh
- metrics.json — scores, improvement, cost

## AgentShield — Security scan config Hermes

```bash
cd ~/.hermes && npx ecc-agentshield scan
```

Scan SOUL.md, AGENTS.md, hooks, MCP surfaces. Grade A = 100/100 = sạch.
Chạy sau mỗi lần thay đổi config lớn.

## Pitfalls

- **sessiondb eval source** — nếu không đủ data → retry với `--eval-source synthetic`
- **GEPA không available trong DSPy version** → tự fallback sang MIPROv2, bình thường
- **evolve_skill.py path có space** → dùng quotes khi gọi
- **Auto-merge cần git remote** → nếu không có remote, squash merge local thay thế (đã handle trong code)
- **OpenAI API key cần set** cho DSPy optimizer — dùng key trong `~/.hermes/.env`

## Rollback

```bash
cd ~/.hermes/hermes-agent
git log --oneline skills/<path>/SKILL.md
git checkout <commit-hash> -- skills/<path>/SKILL.md
git commit -m "revert: <skill> về bản trước evolution"
```

## Pitfalls

- `--auto-merge` flag đã được patch vào `evolution/skills/evolve_skill.py` — không có sẵn trong upstream
- Nếu không có git remote, pipeline tự động squash merge vào local main thay vì tạo PR
- Subagents bị rate limit (HTTP 429) khi chạy song song nhiều tasks — dùng `execute_code` thay vì `delegate_task` cho batch fetch
- venv riêng tại `~/hermes-agent-self-evolution/.venv` — không dùng system pip
- HERMES_AGENT_REPO phải trỏ đúng: `~/.hermes/hermes-agent`

## Pitfalls

- **delegate_task bị max_iterations + rate limit** — 3 subagents song song bị 403/429 và truncate khi content lớn. Dùng execute_code với hermes_tools loop thay thế — nhanh hơn 50x, không bị truncate.
- **Skills quá dài (>15KB)** — autonomous-loops (23KB) làm subagent hit max output tokens. Nếu skill > 15KB, chạy riêng không batch.
- **HERMES_AGENT_REPO path** — phải set đúng `~/.hermes/hermes-agent` — skills nằm ở đây, không phải `~/.hermes/skills/`.
- **ECC skills format** — viết cho Claude Code (`~/.claude` paths, hooks). Extract & Transform: thay `~/.claude/` → `~/.hermes/`, strip `origin: ECC` từ frontmatter.
- **AgentShield scan** — không pass file argument. `npx ecc-agentshield scan ./SOUL.md` gây lỗi "too many arguments". Chạy từ `~/.hermes/` không có argument.
- **YAML description có dấu `:`** — wrap trong quotes. Lỗi này làm skill_manage(action='create') fail với YAML parse error.
- **hermes config set** — verify sau khi set bằng `grep <key> ~/.hermes/config.yaml`. Một số keys bị ghi vào section sai.
- **GEPA API key phải sạch whitespace** — OPENROUTER_API_KEY trong .env có thể có newline ở cuối. Dùng `tr -d '\n'` khi extract. Verified 2026-06-08: "Illegal header value b'Bearer \\nsk-...'" error.
- **GEPA chỉ chạy được với skills trong hermes-agent repo** — `--hermes-repo ~/.hermes/hermes-agent` tìm skills trong `skills/` subdirectory. Skills ở `~/.hermes/skills/` (user-local) KHÔNG được GEPA xử lý.
- **Curator chạy tự động mỗi 7 ngày** — không cần trigger manual. Check status: `hermes curator status`. Last run report: `~/.hermes/logs/curator/`.
- **Auto-learn (background review fork)** — chạy mỗi ~10 turns (config: `nudge_interval`). Không cần config thêm. Verify: check `nudge_interval` trong config.yaml.

## References

- `references/session-2026-05-31-chom-log.md` — Full log session CHÔM 2026-05-31: nguồn, files tạo, config tuned
- `references/setup-notes.md` — Setup notes cho hermes-agent-self-evolution
- `references/hermes-system-audit.md` — Self-audit checklist: skills, config, MCP, cron, doctor, memory, AgentShield

## Verification

```bash
# Check GitHub CLI
which gh 2>/dev/null && gh auth status 2>&1 | head -3 && echo "✅ GitHub CLI: OK" || echo "❌ GitHub CLI: need setup"
```

## GEPA + Curator + Auto-Learn Verification

Chi tiết cách verify cả 3 hệ thống: `references/gepa-curator-verification.md`


## Examples

```bash
# Trigger: skill_view(name='hermes-evolve')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- agentic-engineering
- orchestration
- systematic-debugging

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

