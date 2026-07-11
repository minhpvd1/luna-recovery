---
name: ai-concepts-explained
description: "Explain AI/ML concepts to non-technical users. Vietnamese-first, ASCII diagrams, 3-layer depth (what/why/how), real-world analogies."
version: 1.0.0
triggers:
  - "X là gì"
  - "giải thích X"
  - "trình bày X"
  - "vẽ sơ đồ X"
  - any AI/ML concept request
---

# AI Concepts Explained

Explain AI/ML concepts to Hoàng Minh (non-technical, Business Admin student).

## Golden Rules

1. **Vietnamese-first.** English technical terms kept as-is (embedding, RAG, agent...)
2. **ASCII diagram FIRST.** Visual before text. Every concept needs at least 1 diagram.
3. **3-layer depth:** LÀ GÌ (what) → LÀM GÌ (why) → HOẠT ĐỘNG THẾ NÀO (how)
4. **Analogy required.** Every abstract concept → 1 concrete analogy.
5. **Comparison table.** Related concepts → table so sánh (2-4 rows max).
6. **"Nói nôm na"** sentence at the end. 1-line summary in everyday language.
7. **No code unless asked.** Diagrams + tables + bullets. Code only when HM explicitly asks.

## Format Template

```
[TÊN CONCEPT] = [1 câu định nghĩa]

[ASCII DIAGRAM]

[VÍ DỤ THỰC TẾ - 2-3 câu]

BẢNG SO SÁNH (nếu có concept liên quan)

"Nói nôm na: [analogy]"
```

## Depth Control

- "X là gì" → shallow (1 diagram + 1 analogy + done)
- "Trình bày X" → medium (diagram + comparison + use cases)
- "X hoạt động thế nào" → deep (full pipeline + code example + pitfalls)
- "vẽ sơ đồ X" → diagram only, minimal text

## Covered Concepts (20)

Embedding, Vector DB, RAG, Semantic Search, Keyword Search,
Autonomous Agent, Function Calling, MCP, Multi-agent,
Orchestrator, Specialization, Communication, AI Evaluation,
Benchmark, Evaluation Metrics, Human Evaluation, LLM-as-judge,
AI Infrastructure, AI System Design, Prompt

## Diagram Style

- Box: `┌──────┐`
- Arrow: `───▶` (flow), `│` (down)
- Label inside box, not outside
- Max 15 boxes per diagram (keep readable)
- Use `├──` for tree/list structures
