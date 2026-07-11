---

## When to Use

- version: 1.4.0
name: progressive-disclosure-memory
description: >
  Search memory theo 3 lớp — compact index → timeline → full detail.
  Tiết kiệm tokens bằng cách chỉ load detail khi cần. Triggers on
  'memory search', 'recall', 'what did we do about'.
version: 1.4.0
lifecycle: active
tags: [memory, search, progressive, context, tokens, plugmem, knowledge-graph, tiered-memory]
related_skills: [memory-freshness, context-compression-protocol, handoff, knowledge-ops]
tier: 3
priority: 50
pinned: false---

# Progressive Disclosure Memory

Search memory theo 3 lớp — tiết kiệm tokens bằng cách chỉ load detail khi cần.

## 3-Tier Memory Architecture (PlugMem, ICML 2026)

Luna memory = flat (all facts same level). PlugMem phân 3 tier = recall tốt hơn, ít tokens hơn.

```
┌─────────────────────────────────────────────┐
│  SEMANTIC (Facts & Concepts)                │
│  User preferences, tool quirks, conventions │
│  → Always available, compact                │
├─────────────────────────────────────────────┤
│  PROCEDURAL (Workflows & How-To)            │
│  Step-by-step processes, patterns, recipes  │
│  → Load when task matches                   │
├─────────────────────────────────────────────┤
│  EPISODIC (Interaction Sequences)           │
│  Full sessions, conversations, debug logs   │
│  → Spill to disk, load on demand            │
└─────────────────────────────────────────────┘
```

**Benchmark:** 90.2 Acc on LongMemEval, 79.1 F1 on HotpotQA (SOTA, ICML 2026)

**Implementation:**

```python
from pathlib import Path
import json

MEMORY_TIERS = {
    "semantic": {"path": "~/.hermes/memories/semantic/", "max_tokens": 500, "always_load": True},
    "procedural": {"path": "~/.hermes/memories/procedural/", "max_tokens": 1000, "load_on_match": True},
    "episodic": {"path": "~/.hermes/memories/episodic/", "max_tokens": 5000, "spill_to_disk": True},
}

def store_by_tier(content: str, tier: str, topic: str):
    """Store memory in appropriate tier."""
    tier_config = MEMORY_TIERS[tier]
    path = Path(tier_config["path"].replace("~", str(Path.home())))
    path.mkdir(parents=True, exist_ok=True)
    entry = {"content": content, "topic": topic, "tier": tier}
    filepath = path / f"{topic}.jsonl"
    with open(filepath, "a") as f:
        f.write(json.dumps(entry) + "\n")

def recall(query: str, max_tokens: int = 2000) -> str:
    """Recall from tiers — semantic always, procedural on match, episodic on demand."""
    results = []
    # Tier 1: Semantic (always load, compact)
    semantic = search_tier("semantic", query, max_tokens=500)
    results.extend(semantic)
    # Tier 2: Procedural (load if topic matches)
    if len(results) < max_tokens:
        procedural = search_tier("procedural", query, max_tokens=1000)
        results.extend(procedural)
    # Tier 3: Episodic (only if still need more)
    if len(results) < max_tokens:
        episodic = search_tier("episodic", query, max_tokens=max_tokens - len(results))
        results.extend(episodic)
    return "\n".join(results)
```

## Self-Wiring Knowledge Graph (GBrain, 23K⭐)

Luna memory = flat list. GBrain = auto entity extraction + typed relationships + gap analysis.

```
Traditional: "HM likes dark mode" → stored as flat text
GBrain:      "HM" --[prefers]--> "dark mode" → typed edge in graph
             "HM" --[works_at]--> "ĐH Tây Nguyên" → auto-extracted
             "HM" --[uses]--> "python-docx" → from session observation
```

**Zero-LLM entity extraction** (P@5 49.1%, R@5 97.9%):

```python
import re

def extract_entities(text: str) -> list:
    """Extract entities without LLM calls."""
    entities = []
    names = re.findall(r'\b[A-Z][a-z]+(?:\s[A-Z][a-z]+)+\b', text)
    entities.extend({"type": "person", "name": n} for n in names)
    tools = re.findall(r'\b(python-docx|node|npm|docker|git|hermes)\b', text, re.I)
    entities.extend({"type": "tool", "name": t} for t in set(tools))
    paths = re.findall(r'[/~][\w/.-]+', text)
    entities.extend({"type": "path", "name": p} for p in paths)
    return entities

def add_edge(source: str, relation: str, target: str):
    """Add typed edge to knowledge graph."""
    edge = {"source": source, "relation": relation, "target": target}
    with open("~/.hermes/memories/knowledge-graph.jsonl", "a") as f:
        f.write(json.dumps(edge) + "\n")
```

**Gap Analysis:** Find what the brain DOESN'T know — "Nothing known about X" or "Thin knowledge on Y".

## Session Continuity Kit — Multi-Turn Management (reaatech, 2026)

Luna: sessions are ephemeral. Continuity Kit: persistent sessions with token budgets.

```
Session lifecycle:
  create → messages → token_budget_check → compress_if_needed → persist

Token budget management:
  ├─ reserveTokens: keep space for LLM response
  ├─ Overflow strategies: truncate / compress / error
  ├─ Running token count per session
  └─ Per-image cost for multi-modal
```

**3 compression strategies:**
1. Sliding Window — keep last N messages
2. Summarization — LLM-powered, summary cached
3. Hybrid — recent + summarized

**Storage adapters (swap without code change):**
- In-Memory (dev/testing)
- Firestore (Google Cloud, TTL support)
- DynamoDB (AWS, single-table)
- Redis (sorted sets, native TTL)

**Optimistic concurrency:**
```python
# Version-checked writes, auto-retry on conflict
session = store.get("session-123")
session.messages.append(new_message)
try:
    store.save(session, expected_version=session.version)
except ConcurrencyError:
    # Auto-retry with fresh version
    session = store.get("session-123")
    session.messages.append(new_message)
    store.save(session, expected_version=session.version)
```

## Sleep Cycle Memory Consolidation (MemForge, 2026)

Luna memory = passive (store and forget). MemForge = active improvement during idle.

```
Agent active → store observations normally
Agent idle (sleep cycle) →
  ├─ Phase 1: CONSOLIDATE — merge duplicate memories, resolve contradictions
  ├─ Phase 2: STRENGTHEN — reinforce frequently accessed memories
  ├─ Phase 3: DECAY — weaken unused memories (Hebbian: use it or lose it)
  ├─ Phase 4: REWRITE — low-confidence memories get rewritten with new context
  └─ Phase 5: INDEX — rebuild search index for faster retrieval

Result: memories get BETTER over time, not just older
```

**3-Tier Temperature:**
```
HOT (in-memory)   → current session, instant access
WARM (indexed)    → recent sessions, fast search
COLD (archived)   → old sessions, on-demand retrieval
```

**Self-measured quality:**
- Revision stability: how often memories change (low = stable)
- Retrieval correlation: do retrieved memories help? (high = good)
- Contradiction rate: how many memories conflict? (low = clean)

```python
class MemoryConsolidation:
    def sleep_cycle(self):
        """Run during agent idle time."""
        # 1. Consolidate duplicates
        duplicates = self.find_similar_memories(threshold=0.95)
        for group in duplicates:
            self.merge(group)
        
        # 2. Strengthen frequently accessed
        for memory in self.memories:
            if memory.access_count > 5:
                memory.strength *= 1.2
        
        # 3. Decay unused
        for memory in self.memories:
            if memory.days_since_access > 30:
                memory.strength *= 0.9
        
        # 4. Rewrite low-confidence
        low_conf = [m for m in self.memories if m.confidence < 0.5]
        for memory in low_conf:
            memory.content = self.llm_rewrite(memory)
        
        # 5. Rebuild index
        self.rebuild_search_index()
```

## Multi-Signal Retrieval (mem0, 25K⭐, 94.8 LongMemEval)

Luna search = keyword only. mem0 combines 3 signals in parallel = better recall.

```python
def multi_signal_search(query: str, candidates: list) -> list:
    """Combine 3 retrieval signals for better recall."""
    
    # Signal 1: Semantic (embedding similarity)
    semantic_scores = embedding_similarity(query, candidates)
    
    # Signal 2: BM25 (keyword matching)
    bm25_scores = bm25_rank(query, candidates)
    
    # Signal 3: Entity matching (extracted entities overlap)
    query_entities = extract_entities(query)
    entity_scores = [len(query_entities & c.entities) / max(len(query_entities), 1) 
                     for c in candidates]
    
    # Combine (weighted)
    final = []
    for i, c in enumerate(candidates):
        score = 0.5 * semantic_scores[i] + 0.3 * bm25_scores[i] + 0.2 * entity_scores[i]
        final.append((c, score))
    
    return sorted(final, key=lambda x: -x[1])
```

## Temporal Reasoning (mem0, April 2026)

Luna search = atemporal. mem0 = time-aware retrieval.

```python
from datetime import datetime, timedelta

def temporal_rank(query: str, memories: list) -> list:
    """Rank memories by temporal relevance."""
    now = datetime.now()
    
    for m in memories:
        age = now - m.timestamp
        
        # Current state queries → prefer recent
        if any(k in query.lower() for k in ["hiện tại", "now", "current", "lần cuối"]):
            m.score *= max(0.1, 1.0 - age.days / 30)  # Decay over 30 days
        
        # Historical queries → prefer old
        elif any(k in query.lower() for k in ["trước đây", "history", "first", "lần đầu"]):
            m.score *= min(2.0, 1.0 + age.days / 30)  # Boost older
        
        # Plan/future queries → prefer recent + high confidence
        elif any(k in query.lower() for k in ["kế hoạch", "plan", "next", "sẽ"]):
            m.score *= (1.0 if age.days < 7 else 0.5)
    
    return sorted(memories, key=lambda m: -m.score)
```

## Single-Pass Memory Extraction (mem0, 1 LLM call)

Luna memory = multiple LLM calls to store. mem0 = 1 call ADD-only, memories accumulate.

```python
def single_pass_store(content: str, source: str = "user"):
    """Extract and store memories in 1 LLM call."""
    # Extract facts, entities, and relationships in ONE call
    extraction_prompt = f"""
    Extract from this content:
    1. Key facts (preferences, decisions, states)
    2. Entities (people, tools, projects)  
    3. Relationships (who uses what, who works where)
    
    Content: {content}
    Source: {source}
    
    Return as JSON: {{"facts": [...], "entities": [...], "relations": [...]}}
    """
    # 1 LLM call → structured extraction
    result = llm_call(extraction_prompt)
    
    # Store each extracted item
    for fact in result["facts"]:
        store_by_tier(fact, "semantic", source)
    for entity in result["entities"]:
        add_entity(entity)
    for rel in result["relations"]:
        add_edge(rel["source"], rel["relation"], rel["target"])
```

## 3 Layers
```
Layer 1: Compact Index (~100 tokens)
  → topic, date, session_id, 1-line summary
  → FAST scan, covers 90% of queries

Layer 2: Timeline (~500 tokens)
  → chronological events, key decisions, outcomes
  → MEDIUM detail, for "what happened" queries

Layer 3: Full Detail (~2000+ tokens)
  → complete conversation, code, errors, fixes
  → HEAVY, only when specifically needed
```

## Search Strategy

```
User query
  → Layer 1: scan compact index
  → If match found with high confidence → return summary
  → If match found with medium confidence → load Layer 2
  → If no match or user requests detail → load Layer 3
```

## Implementation

```python
def progressive_search(query: str, layers: dict) -> dict:
    """Search with progressive disclosure."""
    
    # Layer 1: Compact index
    index_results = search_index(query, layers["index"])
    
    if not index_results:
        # No match in index, try timeline
        timeline_results = search_timeline(query, layers["timeline"])
        if not timeline_results:
            # Full search
            return search_full(query, layers["full"])
        return {"layer": 2, "results": timeline_results}
    
    # High confidence match in index
    if index_results[0]["confidence"] > 0.8:
        return {"layer": 1, "results": index_results}
    
    # Medium confidence, load timeline
    timeline_results = search_timeline(
        index_results[0]["session_id"],
        layers["timeline"]
    )
    return {"layer": 2, "results": timeline_results}
```

## Token Budget

| Layer | Tokens | When to Use |
|-------|--------|-------------|
| Index | ~100 | Default first pass |
| Timeline | ~500 | Need context/sequence |
| Full | ~2000+ | Need code/errors/details |

## Memory Categories

```python
MEMORY_CATEGORIES = {
    "user_pref": "User preferences and habits",
    "project": "Project state and decisions",
    "tool": "Tool configurations and quirks",
    "lesson": "Lessons learned from failures",
    "convention": "Coding/work conventions",
}
```

## Layer Implementation

```python
def search_layered(query: str, layers: dict) -> dict:
    """Search with progressive disclosure."""
    
    # Layer 1: Compact index (fast, cheap)
    index_hits = search_index(query, layers["index"])
    
    if index_hits and index_hits[0]["score"] > 0.8:
        return {"layer": 1, "results": index_hits, "tokens": 100}
    
    # Layer 2: Timeline (medium detail)
    timeline_hits = search_timeline(query, layers["timeline"])
    
    if timeline_hits and timeline_hits[0]["score"] > 0.6:
        return {"layer": 2, "results": timeline_hits, "tokens": 500}
    
    # Layer 3: Full detail (expensive)
    full_hits = search_full(query, layers["full"])
    return {"layer": 3, "results": full_hits, "tokens": 2000}
```

## Token Budget

| Layer | Tokens | When |
|-------|--------|------|
| Index | ~100 | Default first pass |
| Timeline | ~500 | Need context |
| Full | ~2000+ | Need details |

## Compression Rules

- Drop stale tool output (>5 min)
- Summarize old messages
- Keep user goals always
- Keep file paths always
- Keep errors (root cause only)

## Agentmemory Patterns (23.6K⭐, 2026)

Karpathy's LLM Wiki + confidence scoring + lifecycle + knowledge graph + hybrid search.

**Key insight:** "Silently captures what agent does, compresses into searchable memory, injects right context next session."

**What we already have (aligned with agentmemory):**
- ✅ Persistent memory (memory tool) + Confidence scoring (fact_store trust scores)
- ✅ Hybrid search (session_search FTS5) + Knowledge graph (fact_store entities)

**Enhancement ideas:** Lifecycle management (auto-prune stale), confidence decay (old = less trust), cross-agent sharing.

## Pitfalls

1. **Index staleness** — compact index must be updated when memories change. Stale index = missed searches.
2. **Over-compression** — too aggressive compression loses context. Keep key details in Layer 2.
3. **Category mismatch** — if a memory is miscategorized, it won't be found. Review categories periodically.
4. **Token counting** — estimate tokens BEFORE loading. Don't accidentally load 10K tokens when you need 100.
5. **Search quality** — keyword search misses semantic matches. Use both keyword and semantic search.
- **Dependency conflicts** — check compatibility before adding deps. Use virtual environments.
- **Test environment drift** — production != test. Mirror production config in staging.

## Verification

```bash
# Check memory files exist
ls ~/.hermes/memories/ 2>/dev/null && echo "✅ memories: found" || echo "⚠️ memories: missing"

# Count memories
echo "Memory entries: $(grep -c '^- ' ~/.hermes/memories/*.md 2>/dev/null || echo 0)"
```


## Examples

```bash
# Trigger: skill_view(name='progressive-disclosure-memory')
# Category: software-development
# Follow numbered steps, verify after each major step
```

## Cross-References

- memory-freshness — verify memory accuracy before using
- context-compression-protocol — compress context for long sessions
- handoff — session compression for transfer

## Integration

- Works with other skills in the same category
- Can be chained with related workflows

