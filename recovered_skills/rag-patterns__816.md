---
name: rag-patterns
description: Retrieval-Augmented Generation patterns. Use for building RAG systems. Triggers on RAG, retrieval, vector database, embedding, knowledge base, semantic search.
---

# RAG Patterns

## Architecture
1. Document ingestion → chunks → embeddings → vector DB
2. Query → embedding → similarity search → context → LLM

## Vector Databases
- Pinecone (managed)
- Chroma (local, lightweight)
- Weaviate (self-hosted)
- pgvector (PostgreSQL extension)

## Chunking Strategy
- Fixed size (512 tokens) with overlap
- Semantic splitting (by paragraph/section)
- Recursive splitting (headers → paragraphs → sentences)

## Rules
- Test retrieval quality before LLM generation
- Use hybrid search (semantic + keyword)
- Include metadata for filtering
- Monitor retrieval accuracy