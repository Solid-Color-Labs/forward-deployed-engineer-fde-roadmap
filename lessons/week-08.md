# Week 8: RAG, part 1 — embeddings, chunking, and pgvector

Tasks are in this week's [issue](../../../issues). Every session fits inside one hour: `📖 Study` sessions pair ≤ 45 minutes of code-along training with 15–20 minutes running and extending real code; `✏️ Design`, `✋ Hand`, `🤖 Agentic`, and `🔍 Trace` sessions keep required prep to ≤ 10 minutes. All embeddings and models run 100% locally via Ollama (`embeddinggemma` + `qwen3.5:4b`) in our All-Python flagship ([ADR-0002](../docs/adr/0002-local-models-and-exact-answers.md), [ADR-0004](../docs/adr/0004-all-python-flagship.md)).

## 1. 📖 Study — Embeddings, chunking, and pgvector indexing

**Training budget:** 44 min (26 min live code-along + 18 min vector DB internals) + 16 min hands-on code check (`= 60 min`)

### Training (code-along)

- 🎬 [PGVector: Turn PostgreSQL into Vector Database (Python Tutorial)](https://www.youtube.com/watch?v=erNoI9COOn0&t=54s) (Sunny Solanki — CoderzColumn, 17 min, Nov 2025): code along `0:54–16:49` (16 min) — enabling `pgvector`, generating local embeddings from a CSV in Python, storing vectors in Postgres, cosine similarity queries, and creating IVFFlat / HNSW indexes ([companion code](https://github.com/sunny2309/postgresql_embeddings/tree/main/AI%20Embeddings%20in%20PostgreSQL%2BPGVector))
- 🎬 [Advanced RAG Crash Course — Hybrid Search, Reranking, Chunking](https://www.youtube.com/watch?v=UrqpEhTr8Ow&t=253s) (NeuralNine, 41 min, Dec 2026): code along `4:13–14:13` (10 min) — fixed-size, recursive, and structure-aware chunking strategies in Python
- 🎬 [Vector Databases Explained for System Design Interviews](https://www.youtube.com/watch?v=Fq73E8DQprc&t=153s) (Hello Interview, 25 min, Oct 2026): watch `2:33–20:19` (18 min) — exact vs. ANN search, HNSW, IVFFlat, filtered search, hybrid search, and when Postgres `pgvector` beats a dedicated vector DB

**Hands-on code check (16 min):** Pull `embeddinggemma` in Ollama if not already local (`ollama pull embeddinggemma`), call `ollama.embed(model="embeddinggemma", ...)` from Python on 5 sample NHTSA complaint narratives, insert them into local Postgres using `psycopg3` and `pgvector`, and run one `<=>` cosine distance query.

### Reference (look up while coding)

- 📖 [pgvector README](https://github.com/pgvector/pgvector) (pgvector docs): Querying (`<=>`, `<->`, `<#>`), Indexing (`HNSW` vs. `IVFFlat`), and Filtering
- 📖 [pgvector-python: Psycopg 3](https://github.com/pgvector/pgvector-python#psycopg-3) (pgvector-python docs): `register_vector(conn)` and vector parameter binding
- 📖 [Ollama Embeddings](https://docs.ollama.com/capabilities/embeddings) (Ollama docs): `/api/embed` endpoint and Python `ollama.embed()` usage
- 📖 [embeddinggemma](https://ollama.com/library/embeddinggemma) (Ollama model card): embedding dimensions, context window, and ~0.6 GB local memory footprint

### If you have extra time

- 📓 [Embeddings and retrieval](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/03-rag/01-embeddings-retrieval.ipynb) (AI Engineer Notebooks): runnable end-to-end retrieval notebook (swap in local Ollama `embeddinggemma` / `qwen3.5:4b`)
- 📓 [Chunking](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/03-rag/03-chunking.ipynb) (AI Engineer Notebooks): runnable comparison of fixed-size, recursive, and structure-aware chunking
- 📖 [Embeddings: what they are and why they matter](https://simonwillison.net/2023/Oct/23/embeddings/) (Simon Willison, 15 min): clear conceptual essay ("What are embeddings?", "Embeddings for search", "RAG")

## 2. ✏️ Design — RAG, hybrid retrieval, and pgvector query plans

**Prep:** `0 min` (rely on Session 1; use Reference docs below to check exact flags) · **Design:** `45 min` on paper with no AI · **Write-up:** `15 min` (`= 60 min`)

Design the NHTSA complaint retrieval architecture on paper with no AI, then spend the last 15 minutes writing a one-page summary (choices, trade-offs, and what breaks first):

1. Chunking boundaries for complaint narratives (single-complaint vs. overlapping chunks and metadata attachment).
2. Exact scan vs. HNSW vs. IVFFlat for our NHTSA row count, plus metadata filtering (`make`, `model_year`, `component`) without post-filtering starvation.
3. Hybrid keyword + vector retrieval shape and how you will verify index usage with `EXPLAIN (ANALYZE, BUFFERS)`.

### Reference (look up while coding)

- 📖 [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) (PostgreSQL docs): `EXPLAIN (ANALYZE, BUFFERS)`, Index Scan vs. Seq Scan, and `Rows Removed by Filter`
- 📖 [pgvector: Filtering](https://github.com/pgvector/pgvector#filtering) (pgvector docs): `hnsw.ef_search`, `hnsw.iterative_scan`, and partial indexes

### If you have extra time

- 🎬 [Are Vector Databases Still Needed? RAG, AI Agents & Search](https://www.youtube.com/watch?v=rXFV1ivDe6c) (IBM Technology, 10 min, Nov 2026): watch `0:00–9:50` (10 min) — the Retrieval Pyramid and when keyword search or Postgres `pgvector` beats a dedicated vector database

## 3. ✋ Hand — Chunk, embed, and query complaints in Python

**Prep:** `0 min` (rely on Session 1; use the Reference links below only while coding) · **Build:** `60 min`

Write a standalone Python script from scratch with no AI generation or autocomplete that chunks NHTSA complaint narratives, embeds them locally with `embeddinggemma` via Ollama, inserts them into Postgres with `psycopg3` + `pgvector`, and runs a `<=>` cosine distance query with a metadata filter.

### Reference (look up while coding)

- 📖 [Ollama Embeddings](https://docs.ollama.com/capabilities/embeddings) (Ollama docs): `/api/embed` endpoint and Python `ollama.embed()` / `httpx` usage with `embeddinggemma`
- 📖 [pgvector-python: Psycopg 3](https://github.com/pgvector/pgvector-python#psycopg-3) (pgvector-python docs): `register_vector(conn)`, inserting vectors, and `<=>` cosine distance queries

## 4. 🤖 Agentic — Semantic search MCP tool

**Prep:** `0 min` (rely on Sessions 1–3) · **Build & Review:** `60 min`

Write the spec, have the agent build the `pgvector` embedding pipeline and FastMCP semantic search tool in Python, verify index usage with `EXPLAIN (ANALYZE, BUFFERS)`, and review every line.

### Reference (look up while coding)

- 📖 [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) (PostgreSQL docs) · [pgvector: Indexing](https://github.com/pgvector/pgvector#indexing) (pgvector docs)

### If you have extra time

- 📓 [Chunking](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/03-rag/03-chunking.ipynb) (AI Engineer Notebooks): revisit if long NHTSA narratives need overlap or section splitting

## 5. 🔍 Trace — Classify retrieval failures

**Prep:** `8 min` · **Trace:** `52 min` (`= 60 min`)

### Training (code-along)

- 📓 [Why RAG fails](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/03-rag/04-why-rag-fails.ipynb) (AI Engineer Notebooks, 8 min): skim the runnable failure-mode examples before tracing your own pipeline

Trace five real NHTSA queries end to end (query → `embeddinggemma` → `pgvector` index scan → FastMCP tool output) and sort every failure into a concrete bucket (missing recall, chunk boundary split, metadata filter starvation, or noisy context).

### Reference (look up while coding)

- 📖 [pgvector: Filtering](https://github.com/pgvector/pgvector#filtering) (pgvector docs): check `hnsw.iterative_scan` and `hnsw.ef_search` when filtered queries return fewer than `k` rows
