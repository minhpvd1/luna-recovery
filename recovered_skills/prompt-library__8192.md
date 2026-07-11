---
name: prompt-library
version: "1.0.0"
description: "Build and maintain a comprehensive prompt library — research-backed taxonomy, production patterns, versioning, evaluation. Class-level skill for organizing prompts at scale."
triggers:
  - "prompt library"
  - "organize prompts"
  - "prompt taxonomy"
  - "prompt collection"
  - "prompt management"
---

# Prompt Library — Architecture & Management

> Build a top-tier prompt library. Research-backed, production-ready, scalable.

## When to Use

- User wants to organize prompts at scale (50+)
- Setting up a prompt collection for a team/project
- Need taxonomy/structure for prompts
- Migrating from scattered prompts to organized library

## Architecture (9 Sections)

```
00-foundation/      ← Templates + Techniques (22, +meta-chaining) + Anti-patterns (nền tảng)
01-by-model/        ← Prompts tối ưu theo từng AI model
02-by-task/         ← Prompts theo task (core library)
03-by-industry/     ← Prompts theo ngành
04-advanced/        ← Prompt chains + Structured outputs + Meta-prompts
05-evaluation/      ← Test framework + Metrics + Benchmarks
06-security/        ← Anti-hallucination + Anti-injection
07-production/      ← Versioning + Deployment + Monitoring
08-persona/         ← Persona optimization per platform
```

### Why This Order

1. **00-foundation** FIRST — templates/techniques are building blocks
2. **02-by-task** is CORE — most prompts live here
3. **01-by-model** for model-specific optimization
4. **04-advanced** for complex multi-step patterns
5. **05-07** for quality/security/production (add when needed)
6. **08-persona** for AI persona customization

## Taxonomy (Springer 2025 — 4 Dimensions)

Academic gold standard for categorizing prompts:

| Dimension | Covers | Example |
|-----------|--------|---------|
| Profile & Instruction | Role assignment, constraints | "You are a senior engineer" |
| Knowledge | RAG, grounding, context | "Cite sources, use these docs" |
| Reasoning & Planning | CoT, ToT, ReAct, planning | "Think step by step" |
| Reliability | Self-correction, factuality | "If unsure, say I don't know" |

Every prompt can be classified along these 4 dimensions.

## Production Patterns

### Naming Convention
`[category]-[action]-[specificity].md`
Example: `marketing-create-product-launch-email.md`

### YAML Frontmatter (BẮT BUỘC)
```yaml
---
name: "Prompt Name"
version: "1.0.0"
category: "task"
domain: "coding"
variables: ["var1", "var2"]
---
```

### Semantic Versioning
- **Major (X.0.0)**: Output format changes
- **Minor (X.Y.0)**: New variable, added section
- **Patch (X.Y.Z)**: Typo, clarification

### Per-Prompt Test Template
Each prompt needs ≥3 test cases:
```yaml
tests:
  - name: "Happy path"
    input: "..."
    expected: "..."
    criteria: ["check 1", "check 2"]
  - name: "Edge case"
    input: "..."
    expected: "..."
```

## Quality Scoring

```
Score = (Clarity + Specificity + Completeness + Efficiency + Actionability) / 5

A+ (90-100): Production ready
A  (80-89):  Minor polish
B  (70-79):  Needs improvement
C  (60-69):  Significant rewrite
D  (<60):    Start over
```

## 5-Layer Anti-Hallucination

1. Grounding anchors ("If unsure, say I don't know")
2. Source citation requirements
3. Confidence scoring (HIGH/MEDIUM/LOW)
4. Self-check before output
5. Output sanitization

## File Organization Rules

1. **1 prompt = 1 file .md** — findable, versionable, testable
2. **Flat > nested** — max 2 levels deep per section
3. **YAML frontmatter** — metadata bắt buộc
4. **≥3 test cases** per prompt
5. **Anti-patterns** — always document "what NOT to do"

## Related References

- `references/research-2026.md` — Springer taxonomy, DSPy 3.0, production patterns, 2026 comparison
- `references/meta-prompting-research.md` — Meta-Prompting (2 variants), Prompt Report (58 techniques), Context Engineering, GoT/AoT
- `references/case-study-luna-prompt-library.md` — Luna's 106-file library audit
- `templates/prompt-library-scaffold.md` — Starter template for new libraries

## Existing Infrastructure Check (The Ladder)

Before building new, check:
- `~/.hermes/skills/prompt-master/` — 12 templates, 37 anti-patterns
- `~/.hermes/prompt-hub/` — DSPy optimizer + prompt tester
- `~/1.prompt_library/` — full library (102 files, 544K)

Reuse before rebuilding.

## Scaling Guide

| Prompts | Organization |
|---------|-------------|
| <20 | Single folder, flat |
| 20-50 | Group by domain (02-by-task/) |
| 50-200 | Add model + industry sections |
| 200-500 | Full 9-section architecture |
| 500+ | Add search index + metadata DB |

## Pitfalls

⚠️ P1: Building library before having prompts — write prompts FIRST, organize LATER
⚠️ P2: Too many categories — start with 3-5, expand as needed
⚠️ P3: No versioning — every change needs semver tag
⚠️ P4: No test cases — prompts without tests are guesses
⚠️ P5: Copying prompts without adapting — always customize for context
⚠️ P6: Ignoring model differences — Claude likes XML, GPT likes JSON
⚠️ P7: No anti-patterns — always document what NOT to do
⚠️ P8: Advanced files missing frontmatter — prompt chains, structured outputs, meta-prompts often created as "reference docs" without YAML frontmatter. ALL .md files in the library MUST have frontmatter. Verify: `find . -name "*.md" -exec sh -c 'head -1 "$1" | grep -q "^---" || echo "$1"' _ {} \;`
⚠️ P9: Building all sections at once — build 00-foundation FIRST, then 02-by-task, then expand. Don't parallelize sections.
⚠️ P10: Thin files (< 80 words) — techniques and industry prompts often created as skeletons. Enrich with: code examples, real-world use case, pitfalls. Target: 100-250 words per technique. Batch-enrich with execute_code.
⚠️ P11: Copying from prompt-master without adaptation — prompt-master templates are reference-only. Library prompts need variables, examples, tests, anti-patterns. Don't just copy; enrich.
⚠️ P12: No code examples in techniques — techniques without `python` code blocks are incomplete. Every technique needs: description + how + example + code + when + pitfall.
⚠️ P13: Meta-Prompting ambiguity — "meta-prompting" has 2 completely different meanings in literature. (A) Structural (Zhang et al., arXiv:2311.11482): functor/category theory, template structure > content. (B) Conductor-Expert (Suzgun & Kalai, arXiv:2401.12954): 1 LLM orchestrates N expert instances with fresh eyes. When writing/reading meta-prompting content, ALWAYS clarify which variant. See references/meta-prompting-research.md.
⚠️ P14: Missing techniques from Prompt Report taxonomy — The Prompt Report (arXiv:2406.06608, 32 researchers, 1500+ papers) cataloged 58 text-based techniques in 6 categories: Few-Shot, Thought Generation, Zero-Shot, Ensembling, Self-Criticism, Decomposition. Many libraries only cover ~20/58. When upgrading, check against this taxonomy. Key missing: Graph of Thoughts, Algorithm of Thoughts, Thread of Thought, Emotion Prompting, Prompt Decomposition (Least-to-Most, DECOMP, Plan-and-Solve).
⚠️ P15: Context Engineering is NOT prompt engineering — 2026 paradigm shift (Anthropic official). Context engineering = designing the entire information environment (system prompt + tools + memory + retrieved docs + history + pruning). Prompt engineering is ONE layer of context engineering. Advanced section should have both, not conflate them.

## Gap Analysis Methodology

1. **Scenario simulation**: List 50+ real-world tasks → check each has a prompt
2. **Quality audit**: Sample 5-10 prompts → score with rubric
3. **Frontmatter check**: ALL .md files MUST have YAML frontmatter
4. **Ladder filter**: Apply The Ladder to each gap — only fill if useful + not duplicate

```
15 gaps found → Ladder:
- DeepSeek/Mistral specific → SKIP (local covers all)
- Retail/manufacturing → SKIP (YAGNI)
- Customer support → ADD (useful, missing)
- Self-consistency template → ADD (technique exists, template missing)
→ 3/15 worth filling
```
# Verify: skill loaded successfully if this section appears.

## Example

```bash
# Load this skill
s