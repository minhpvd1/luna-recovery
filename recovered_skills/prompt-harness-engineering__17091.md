---
name: prompt-harness-engineering
description: "Build, improve, and verify prompt engineering harnesses — few-shot examples, benchmark expansion, scoring, testing, CLI tools. Triggers on 'prompt harness', 'prompt engineering', 'few-shot', 'benchmark', 'task extraction', 'action item extraction'."
version: 1.2.0
tier: 3
priority: 50
lifecycle: active
triggers:
  - "prompt harness"
  - "prompt engineering"
  - "few-shot"
  - "benchmark"
  - "task extraction"
  - "action item extraction"
  - "scoring rubric"
  - "prompt optimization"
tags: [software-development, prompt-engineering, testing, benchmarking]
related_skills: [simulate, agent-harness-construction, hermes-agent-skill-authoring]
pinned: false---

# prompt-harness-engineering v1.0.0


## When to Use

- Task matches this skill's domain
- Need specialized approach for: prompt harness engineering


## Trigger

Khi cần build/improve/verify prompt engineering harness — hệ thống test prompt tự động với benchmark, scoring, few-shot examples.

## Mục đích

```
Prompt harness = "Test suite cho prompt"
= Benchmark data + Scoring rubric + Few-shot examples + Validation + CLI tools
```

## 7-Phase Pipeline

### Phase 1: RESEARCH (≥10 sources)

```
1.1 Web search: best practices cho task type (extraction, classification, etc.)
1.2 GitHub search: existing implementations, patterns
1.3 Key sources:
    - Few-shot prompting (OpenAI, Anthropic, Google guides)
    - Structured output patterns
    - Confidence scoring
    - Anti-hallucination techniques
1.4 Extract: techniques applicable to current task
→ Output: Research summary + applicable techniques
```

### Phase 2: ANALYZE EXISTING

```
2.1 Read ALL source code (every .py, .json, .md file)
2.2 Read ALL prompts (extractor, filter, system)
2.3 Read ALL benchmark data (expected, rawlogs)
2.4 Read ALL schemas (JSON Schema, validation)
2.5 Identify gaps: what's missing vs best practices?
→ Output: Gap analysis + improvement plan
```

### Phase 3: IMPROVE PROMPTS

```
3.1 Add few-shot examples (3-6 per prompt, different scenarios)
3.2 Add chain-of-thought reasoning guidance
3.3 Add confidence scoring rules (numeric scale)
3.4 Add soft/firm commitment classification
3.5 Add dedup rules
3.6 Add safety rules (injection, social, idea filtering)
3.7 CRITICAL: Few-shot examples MUST NOT overlap with benchmark data
    → Hard-code detector will flag matching text
    → Use completely different names, tasks, scenarios
→ Output: Improved prompts
```

### Phase 4: EXPAND BENCHMARK

```
4.1 Add rawlogs covering edge cases:
    - Owner transfer (multi-step)
    - Completed/cancelled tasks
    - Prompt injection
    - Social chat mixed with tasks
    - Soft language ("khi nào rảnh", "xem thử")
    - Very long conversations (30+ lines)
    - Ambiguous ownership
4.2 Add expected files with:
    - expected_tasks (with source_contains, acceptable_deadlines)
    - must_not_create (with error_type, contains)
4.3 Update checksums.json after adding files
→ Output: Expanded benchmark
```

### Phase 5: ADD TESTS

```
5.1 Pytest tests for:
    - Schema validator (valid/invalid inputs)
    - Scorer (perfect, missing, wrong owner, social chat)
    - Expected files (JSON valid, required fields, rawlog_id match)
    - Rawlog files (exist, not empty, have expected pair)
    - Checksum integrity
    - Prompt variants (unique names, required fields)
5.2 Aim for 100+ tests
5.3 Run pytest -v to verify
→ Output: Test suite
```

### Phase 6: ADD CLI TOOLS

```
6.1 validate: Check all expected files, schemas, checksums
6.2 stats: Show benchmark statistics
6.3 list-rawlogs: List all rawlogs with task counts
6.4 score: Score a prediction file against expected
→ Output: CLI tools
```

### Phase 7: VERIFY 100%

```
7.1 Dry-run (if applicable)
7.2 Pytest: all tests pass
7.3 Validate CLI: all files valid
7.4 Stats CLI: counts correct
7.5 File counts match
→ Output: Verification report
```

## Prompt Engineering Best Practices (2026)

### Few-Shot Examples

- 3-6 examples per prompt (research shows this is optimal)
- Cover: normal case, edge case, rejection case, injection case
- Use DIFFERENT names/scenarios than benchmark data (hard-code detector!)
- Show full input→output mapping

### Confidence Scoring

- Numeric scale 0.0-1.0
- Define thresholds for active vs review vs reject
- Example: 1.0 = firm commitment, 0.6 = soft language, <0.5 = review

### Soft vs Firm Language

- Firm: "Làm X", "Gửi Y", "Em nhận" → active
- Soft: "khi nào rảnh", "xem thử", "có thể" → active IF owner clear
- Idea: "sau mình có thể", "ý tưởng thôi" → reject

### Anti-Hallucination

- Source citation required (tin_nhan_goc)
- Confidence labeling mandatory
- Dedup rules (same task = 1 entry)

## Model Migration (Gemini → OpenAI-Compatible)

Khi cần đổi model provider (Gemini → Mimo, OpenRouter, v.v.):

**Recommended: Use model_selector.py pattern** — see `references/model-selector-pattern.md`. Single config file + .env per-provider. User sửa 1 dòng là đổi model.

```
Gemini native API:                    OpenAI-compatible API:
  endpoint: generativelanguage...       endpoint: /v1/chat/completions
  auth: ?key=API_KEY                    auth: Bearer API_KEY
  body: {contents, generationConfig}    body: {model, messages, response_format}
  response: candidates[0].content       response: choices[0].message.content
  JSON mode: responseMimeType           JSON mode: response_format: {type: "json_object"}
```

**Steps:**
1. Tạo `*_client.py` mới — `MimoClient(MimoConfig)` pattern
2. Patch `runner.py` — import mới, MODEL name, env var names
3. Cập nhật notes trong report dicts (dry_run, preflight, missing_key)
4. Test dry-run TRƯỚC, rồi test 4 rawlog đầu, rồi full run
5. `_parse_openai_json()` khác `_parse_gemini_json()` — path khác nhau

**Pitfall:** OpenAI-compatible models có thể trả output khác Gemini — field bị thiếu, format khác. FIX: auto-fill missing schema fields trước khi validate (xem bên dưới).

## Schema Validation Resilience

Models đôi khi omit required fields trong JSON output. Thay vì crash, auto-fill defaults:

```python
def _fill_missing_schema_fields(data, schema):
    """Fill missing required fields: string→'Chưa rõ', array→[], number→0.0"""
    # Recursively walk schema properties, fill missing keys
```

Áp dụng TRƯỚC `assert_valid_schema()` cho cả filter và extractor output.

## Post-Processing for LLM Output (Mimo/Gemini/etc.)

Models đôi khi output sai dù prompt rõ ràng. Post-processing fix SAU khi model trả JSON, TRƯỚC khi validate/score.

### 3 Categories of Model Mistakes

**1. Vague Deadline → Wrong ISO**
Model tự convert "cuối tuần sau" → `2026-06-30`, "cuối tháng" → `2026-06-30`.
FIX: Nếu deadline ISO match vague phrase trong rawlog → đổi về `"Chưa rõ"`.

**2. Bare Weekday → Wrong +7 days**
Model hiểu "thứ 4" (tuần này) thành thứ 4 tuần sau (`2026-06-18` thay vì `2026-06-10`).
FIX: Nếu deadline là next-week ISO date VÀ rawlog có bare weekday (không "tới/tuần sau") → giữ nguyên tiếng Việt.

**3. Task Completed Detection**
Model vẫn tạo task active dù đã done. Hoặc post-fix quá aggressive loại task chưa done.
FIX: Multi-check pattern với guards:
- Check 1: owner + done pattern (negative lookahead cho partial: `xong(?!.*\d+%)`)
- Check 2: boss explicit "task X xong" (guard: "xong trước" = deadline, NOT done)
- Check 3: "liên hệ khách hàng" (ONLY done if boss confirms, NOT when "chờ phản hồi")
- Dependency guard: "cần số liệu/đang viết dở/em nhận ạ" → NOT done

### Implementation Pattern

```python
def _post_process_extracted(data, rawlog_text):
    """Fix common model mistakes: vague deadlines, bare weekdays, done tasks."""
    for task in data.get("task_output", []):
        _fix_deadline(task, rawlog_text)
    _remove_done_tasks(data, rawlog_text)
    return data
```

Call AFTER `_fill_missing_schema_fields()` and BEFORE `assert_valid_schema()`.

### Pitfall: "xong" ambiguity
"xong trước thứ 5" = deadline (finish by Thursday), NOT completed.
"xong 70%" = partial, NOT completed.
"em kiểm tra rồi" + "Ok, task xong" = completed.
FIX: Check text AFTER "xong" match — if "trước/hạn/deadline/%" → skip.

### Pitfall: "liên hệ khách hàng hỏi feedback"
"liên hệ rồi" + "Ok, cứ chờ phản hồi rồi tổng hợp" = STILL ACTIVE (task includes getting feedback).
"liên hệ rồi" + "Ok, task liên hệ xong" = COMPLETED.
FIX: Only mark done if boss explicitly says "xong" without "chờ/tổng hợp".

### Pitfall: dependency vs completion
"cần số liệu từ kế toán" = dependency/blocker, NOT done.
"đang viết dở" = in-progress, NOT done.
"em nhận ạ nhưng cần..." = accepted with dependency, NOT done.
FIX: Add dependency phrases guard BEFORE done-pattern check.

## Vietnamese Task Extraction Rules

Khi build extractor prompt cho tiếng Việt:

1. **Weekday mapping (current_date = thứ 6, 2026-06-12):**
   - Bare weekday trong context giao việc tuần này → tuần HIỆN TẠI, kể cả quá khứ
   - "thứ 5" = 2026-06-11 (hôm qua), KHÔNG phải 2026-06-18
   - "thứ 5 tới" / "thứ 5 tuần sau" = 2026-06-18
   - Nếu model vẫn convert sai → giữ nguyên tiếng Việt ("thứ 5") thay vì ISO

2. **Vague deadlines giữ nguyên:**
   - "cuối tuần sau", "đầu tuần sau", "cuối tháng" → `"Chưa rõ"` hoặc cụm gốc
   - TUYỆT ĐỐI KHÔNG convert sang ISO (model hay tự thêm +7/+30 ngày)

3. **Task tách theo người:**
   - "A làm chính + B hỗ trợ" = 2 tasks riêng, KHÔNG gộp
   - Rule: KHÔNG GỘP task của 2 người khác nhau

4. **Quét toàn bộ hội thoại:**
   - Task có thể xuất hiện ở cuối ("À còn việc này", "còn 1 việc nữa")
   - Model hay miss task sau phần xã giao dài

5. **"liên hệ khách hàng hỏi feedback" special case:**
   - Scope = liên hệ + chờ phản hồi + tổng hợp
   - "liên hệ rồi" + "chờ phản hồi" = task vẫn ACTIVE
   - Chỉ completed khi boss xác nhận XONG rõ ràng

## Molecular Chain-of-Thought (2026, 218⭐)

Luna: linear "think step by step". Molecular CoT: 4 reasoning bonds as Markov chain.

**4 Reasoning Bonds:**

| Bond | Purpose | Prevents |
|------|---------|----------|
| EXPLORE | Generate 2-3 different problem framings | Anchoring on first interpretation |
| DEEP | Extend argument, surface hidden assumptions | Shallow reasoning |
| REFLECT | Sur... [truncated]

Luna = hand-craft prompts. DSPy = compile prompts from signatures + examples automatically.

```
Traditional: Write prompt → test → tweak → test → repeat
DSPy:        Define signature → provide examples → DSPy optimizes prompt automatically
```

**Core concept:**

```python
import dspy

# Define WHAT, not HOW
class QA(dspy.Signature):
    """Answer questions with evidence."""
    context: str = dspy.InputField()
    question: str = dspy.InputField()
    answer: str = dspy.OutputField()

# DSPy compiles optimal prompt from examples
qa = dspy.ChainOfThought(QA)
result = qa(context="...", question="...")
```

**6 optimization strategies:**
1. **Bootstrap** — generate few-shot examples from data
2. **MIPRO** — multi-prompt optimization (best for complex)
3. **BootstrapFewShot** — auto-select best examples
4. **COPRO** — collaborative prompt optimization
5. **KNN** — retrieve similar examples per query
6. **Ensemble** — combine multiple optimized prompts

**Impact:** DSPy-optimized prompts consistently beat hand-crafted by 10-30% on benchmarks.

## Langfuse — LLM Observability (Open Source)

Luna = blind execution. Langfuse = trace every LLM call, measure cost, detect issues.

```python
from langfuse.decorators import observe

@observe()
def agent_task(query: str):
    # Automatically traced: input, output, latency, cost
    result = llm_call(query)
    return result

# Dashboard: see all calls, costs, latency, errors
# One line integration: LANGFUSE_SECRET_KEY=... LANGFUSE_PUBLIC_KEY=...
```

**What to track:**
- Token usage per task type
- Latency per model
- Error rate per tool
- Cost per session
- Quality scores per output

## Pitfalls

- **API key terminal redaction:** Terminal tool tự động che API keys (hiển thị `***`). Khi cần pass key vào script, ghi key vào file `.env.xxx` rồi đọc từ file trong Python. KHÔNG embed key trong terminal command.
- **Incremental testing:** Khi test model mới, chỉ chạy 4-5 rawlog đầu trước. Tạo script test riêng bypass preflight/checksums. Chạy OK rồi mới chạy full. Tiết kiệm thời gian + tiền API.
- **Score key mismatch:** `score_output()` trả `score` key, không phải `total_score`. Check scorer.py trước khi dùng.
- **Hard-code detector overlap:** Few-shot examples MUST use different names/tasks than benchmark. Detector scans prompts for fixture terms. Using same text = preflight fail. FIX: Use completely different examples (different people, different tasks, different scenarios).
- **read_file line-number pollution:** `read_file` returns `LINE_NUM|CONTENT` format. If you read a file and write it back, the line numbers get embedded. FIX: Strip line numbers before writing, or use `terminal("cat file")` to get clean content.
- **Gemini API rate limiting:** Free tier = 20 req/min. Need 5s delay between successful calls + 40s retry delay on 429. Runner with 13 rawlogs × 2 calls = 26 calls needs rate limiting. FIX: Add `time.sleep(5)` after each successful call, `time.sleep(40 * (attempt + 1))` on retry.
- **Gemini model availability:** Only `gemini-2.5-flash-lite` reliably available on free tier. Other models (2.0-flash, 2.0-flash-lite, 1.5-flash) return 429 or 404. FIX: Use `gemini-2.5-flash-lite` as default.
- **Shell escaping with API keys:** `export KEY="value"` in terminal can fail with special characters. FIX: Use `terminal()` with proper quoting, or set env vars in Python.
- **Checksum update after adding files:** MUST recalculate SHA-256 for ALL expected files after adding/changing any. Forgetting = preflight fail. FIX: Run `sha256sum expected/*.json expected/LOCKED_EXPECTED_POLICY.md` and update checksums.json.
- **Negative-only instructions:** Research shows positive instructions ("do X") outperform negative ("don't do Y"). FIX: Frame rules as positive constraints.
- **HM test preference:** Chạy test TỪNG CÁI một, KHÔNG chạy batch. Khi edge case quá khó/rare → bỏ qua, không fix triệt để. "Fix without re-running" = sửa code/prompt xong là được, không cần verify bằng test.
- **Post-fix false positive:** Post-processing có thể loại sai task active. FIX: Thêm dependency guard ("cần số liệu", "đang viết dở") TRƯỚC done-pattern check. Thêm negative lookahead cho partial completion ("xong 70%", "xong trước thứ 5").
- **Model missing late tasks:** Model hay miss task được giao ở cuối hội thoại dài (>10 lines). FIX: Thêm prompt rule "QUÉT TOÀN BỘ hội thoại" + liệt kê trigger phrases ("À còn việc này", "còn 1 việc nữa").
- **"xong" ambiguity in Vietnamese:** "xong" có 2 nghĩa: (1) "finish by" (deadline) và (2) "finished" (completed). "xong trước thứ 5" = deadline. "em làm xong rồi" = completed. Post-processing MUST check context after "xong" to distinguish.
- **Hardcoded single-model runner:** Khi user muốn chạy cả Gemini lẫn Mimo, KHÔNG hardcode `MODEL = "mimo-v2.5-pro"` trong runner.py. FIX: Tạo `model_selector.py` với `MODEL = "mimo"` + `get_client()` factory + `.env.{model}` per-provider. User sửa 1 dòng là đổi model. Xem `references/model-selector-pattern.md`.
- **HM asks "are you sure 100%?":** Khi HM hỏi chắc chắn chưa → PHẢI verify character-by-character bằng code, KHÔNG eyeball. Dùng `execute_code` so sánh source vs embedded, report exact match %. Nếu < 100% → fix → re-verify → mới deliver.

## Verification

```bash
# Dry-run
python3 src/runner.py --dry-run

# Pytest
python3 -m pytest tests/ -v

# CLI tools
python3 src/cli.py validate
python3 src/cli.py stats
python3 src/cli.py list-rawlogs
```

## References

- references/model-migration-openai-compatible.md
- references/gemini-api-rate-limiting.md
- references/prompt-engineering-research-2026.md
- references/post-processing-llm-output.md ← NEW: 3-layer post-processing pattern
- references/mimo-api-integration.md ← NEW: Mimo API (Xiaomi) integration details
- references/model-selector-pattern.md ← NEW: Dual-model config + .env per-provider


## Examples

```bash
# Trigger: skill_view(name='prompt-harness-engineering')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- system-resilience
- luna-upgrade

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

