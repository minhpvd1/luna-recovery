---
name: semantic-search-patterns
description: >
  Semantic search patterns — embedding models, hybrid search, RRF fusion,
  sqlite-vec, fastembed, reranking. For agent memory, RAG, knowledge bases.
  Use when: 'semantic search', 'embedding', 'vector search', 'hybrid search',
  'similarity search', 'tìm kiếm ngữ nghĩa', 'vector database'.
version: 1.0.0
tier: 3
priority: 50
lifecycle: active
author: Luna
tags: [semantic-search, embeddings, vector, sqlite-vec, fastembed, hybrid, rrf, rag]
pinned: false
---

# Semantic Search Patterns

Class-level patterns for adding semantic search to any system.

## The Ladder (when to add semantic search)

1. **< 100 docs**: FTS5/keyword + token overlap = SUFFICIENT. Skip neural.
2. **100-500 docs**: Add neural embeddings. Keyword starts missing paraphrases.
3. **500+ docs**: Add RRF fusion (BM25 + vector). Single signal insufficient.
4. **1000+ docs**: Add cross-encoder reranking on top 20-50 candidates.

Don't add neural search for < 100 docs — The Ladder says YAGNI.

## Embedding Model Comparison (2026, CPU, local)

| Model | MTEB | Dim | Size | Speed | Prefix | License |
|-------|------|-----|------|-------|--------|---------|
| bge-small-en-v1.5 | 62.17 | 384 | 130MB | ~5ms | ❌ | MIT |
| nomic-embed-v1.5 | 62.28 | 768 | 400MB | ~15ms | ✅ task | Apache 2.0 |
| gte-small | 61.36 | 384 | 70MB | ~5ms | ❌ | MIT |
| e5-small-v2 | 59.93 | 384 | 130MB | ~5ms | ✅ query: | MIT |
| all-MiniLM-L6-v2 | 50.17 | 384 | 90MB | ~2ms | ❌ | Apache 2.0 |

**Pick:** `bge-small-en-v1.5` for quality, `all-MiniLM-L6-v2` for speed.

**Multilingual:** `intfloat/multilingual-e5-small` for non-English (Vietnamese, etc.)

**Matryoshka:** `nomic-embed-text-v1.5` supports truncation (768→512→256→64) with minimal quality loss.

## fastembed vs sentence-transformers

```
                    sentence-transformers    fastembed
                    (PyTorch)               (ONNX Runtime)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Dependencies        torch (~2GB)             onnxruntime (~50MB)
RAM usage           ~500MB                   ~100MB
Speed (CPU)         ~5-10ms/sent             ~3-7ms/sent
Models              All HF models            Selected (BGE, MiniLM, nomic)
```

**Default choice:** fastembed (10x lighter). Use sentence-transformers only if model not in fastembed catalog.

```bash
pip install fastembed  # lightweight
pip install sentence-transformers  # full PyTorch
```

## sqlite-vec vs sqlite-vector vs alternatives

| Tool | Stars | License | API | Best For |
|------|-------|---------|-----|----------|
| asg017/sqlite-vec | 7,800 | Apache 2.0 | vec0 virtual table | SQLite-native, Hermes |
| sqliteai/sqlite-vector | 988 | Elastic 2.0 | BLOB + vector_init | SIMD perf, TurboQuant |
| lancedb/lancedb | 10,756 | Apache 2.0 | Columnar | Large-scale multimodal |
| qdrant | 22K | Apache 2.0 | Client-server | Production at scale |

**Default:** sqlite-vec (Apache 2.0, same vec0 API as old sqlite-vss).

## Hybrid Search Pipeline

Three-stage pipeline (from 120+ sources, DigitalApplied 2026):

```
Stage 1: Parallel retrieval
  ├── BM25/FTS5 ──── top 50 candidates
  └── Vector (ANN) ── top 50 candidates

Stage 2: Reciprocal Rank Fusion (RRF)
  score(d) = Σ(q) 1/(k + rank(result(q), d))
  k=60 (Elasticsearch default)
  → Operates on RANKS, not scores (solves score incompatibility)

Stage 3: Reranking (optional, for 500+ docs)
  └── Cross-encoder rerank top 20-50
```

**Benchmark (WANDS 2025):**
- BM25 alone: NDCG 0.698
- Vector alone: NDCG 0.695
- RRF hybrid: NDCG 0.707 (+1.3%)
- RRF + field boost: NDCG 0.750 (+7.4%)

## RRF Implementation

```python
def reciprocal_rank_fusion(results_lists, k=60):
    """Fuse multiple ranked result lists using RRF."""
    scores = {}
    for results in results_lists:
        for rank, doc_id in enumerate(results, 1):
            scores[doc_id] = scores.get(doc_id, 0) + 1 / (k + rank)
    return sorted(scores.items(), key=lambda x: x[1], reverse=True)
```

## Hermes Memory Integration

Current Hermes memory uses HRR (phase vectors), NOT neural embeddings.
To add neural search alongside HRR:

1. Install: `~/.hermes/hermes-agent/venv/bin/pip install fastembed`
2. Encode: `~/.hermes/hermes-agent/venv/bin/python3 ~/.hermes/scripts/encode-facts.py`
3. Query via sqlite-vec (standalone, not integrated into retrieval.py yet)

**Future:** Add neural score as 4th signal in retrieval.py alongside FTS5 + Jaccard + HRR.

## Pitfalls

1. **fastembed method is `.embed()` NOT `.encode()`** — TextEmbedding.embed()
2. **Distance < 0.8 = good**, 0.8-0.9 = marginal, > 0.9 = weak
3. **Re-encode after compact** — facts get renumbered, vectors must rebuild
4. **bge-small = English only** — swap to multilingual model for Vietnamese
5. **RRF k=60** is Elasticsearch default — don't tune unless benchmarking
6. **Cross-encoder reranking = second stage only** — retrieve first, rerank second
7. **Weaviate v1.24+** switched default from RRF to Relative Score Fusion — explicit `fusionType` needed
8. **BM25 scores are unbounded, cosine is [-1,1]** — can't naively weighted average, use RRF instead
9. **TurboQuant (sqlite-vector)** = overkill for < 10K vectors, brute force < 1ms
10. **sqlite-vector uses Elastic License 2.0** — not fully open source for production

## Top Repos (2026)

| Repo | Stars | What |
|------|-------|------|
| qdrant/fastembed | 3,061 | ONNX embeddings, lightweight |
| asg017/sqlite-vec | 7,800 | SQLite vector extension |
| huggingface/sentence-transformers | 16K | Embedding model hub |
| nmslib/hnswlib | 5,261 | HNSW ANN index |
| lancedb/lancedb | 10,756 | Embedded vector DB |
| infiniflow/infinity | 4,587 | BM25+vector hybrid DB |
| frankensearch | 63 | BM25+vector+RRF reference |
| cognis | 53 | Agent memory + hybrid search |

## References

- Hybrid Search 2026: digitalapplied.com/blog/hybrid-search-bm25-vector-reranking-reference-2026
- sqlite-vec docs: alexgarcia.xyz/sqlite-vec/
- MTEB leaderboard: huggingface.co/spaces/mteb/leaderboard
- RRF paper: Cormack et al. (2009), "Reciprocal Rank Fusion outperforms Condorcet and individual Rank Learning Methods"
