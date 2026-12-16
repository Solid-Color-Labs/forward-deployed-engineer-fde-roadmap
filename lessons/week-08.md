# Week 8: RAG, part 1 — embeddings, chunking, and pgvector

Tasks are in this week's [issue](../../../issues). Every session fits inside one hour: `📖 Study` sessions budget ≤ 45 minutes of curated reading/video plus 15–20 minutes running a guided example; `✏️ Design`, `✋ Hand`, `🤖 Agentic`, and `🔍 Trace` sessions keep required prep to ≤ 10 minutes.

## 1. 📖 Study: embeddings, chunking, and pgvector indexing

*Study budget: 43 min reading/video + 15–20 min guided example.*

- 📖 [Embeddings: what they are and why they matter](https://simonwillison.net/2023/Oct/23/embeddings/) (Simon Willison, 15 min): read "What are embeddings?", "Embeddings for search", and "RAG" — skip the CLI plugin walkthrough
- 🎬 [Vector Databases Explained for System Design Interviews](https://www.youtube.com/watch?v=Fq73E8DQprc) (Hello Interview, 18 min, watch `2:33–20:19`): embeddings, exact vs. ANN search, HNSW, IVFFlat, filtered search, hybrid search, and `pgvector`
- 📖 [pgvector](https://github.com/pgvector/pgvector) (pgvector docs, 10 min): read "Querying", "Indexing" (HNSW vs. IVFFlat), and "Filtering"

Guided example (15–20 min): pull `embeddinggemma` in Ollama if not already local, call `ollama.embed(model="embeddinggemma", ...)` from Python, and insert/query 5 sample complaint texts in local Postgres using `psycopg3` and `pgvector`.

If you have extra time:

- 📓 [Embeddings and retrieval](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/03-rag/01-embeddings-retrieval.ipynb) (AI Engineer Notebooks): worked end-to-end retrieval example (swap in local Ollama `embeddinggemma` / `qwen3.5:4b`)
- 📓 [Chunking](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/03-rag/03-chunking.ipynb) (AI Engineer Notebooks): fixed-size, recursive, and structure-aware chunking strategies compared
- 📖 [embeddinggemma](https://ollama.com/library/embeddinggemma) (Ollama model card): embedding dimensions, context window, and local memory footprint (~0.6 GB)

## 2. ✏️ Design: RAG, hybrid retrieval, and pgvector query plans

*Prep: 10 min. Then 45 min designing on paper with no AI, and 15 min writing a one-page summary (choices, trade-offs, what breaks first).*

Design the NHTSA complaint retrieval architecture: chunking boundaries for complaint narratives, exact scan vs. HNSW vs. IVFFlat, metadata filtering (`make`, `model_year`, `component`) without post-filtering starvation, hybrid keyword + vector retrieval, and how you verify index usage with `EXPLAIN (ANALYZE, BUFFERS)`.

- 📖 [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) (PostgreSQL docs, 5 min): focus on `EXPLAIN (ANALYZE, BUFFERS)`, Index Scan vs. Seq Scan, and `Rows Removed by Filter`
- 📖 [pgvector: Filtering](https://github.com/pgvector/pgvector#filtering) (pgvector docs, 5 min): `hnsw.ef_search`, `hnsw.iterative_scan`, and partial indexes

If you have extra time:

- 🎬 [Are Vector Databases Still Needed? RAG, AI Agents & Search](https://www.youtube.com/watch?v=rXFV1ivDe6c) (IBM Technology, 10 min, watch `0:00–9:50`): the Retrieval Pyramid — when keyword search or Postgres `pgvector` beats a dedicated vector database

## 3. ✋ Hand: chunk, embed, and query complaints in Python

*Prep: 9 min. Write the script from scratch with no AI generation or autocomplete.*

- 📖 [Embeddings](https://docs.ollama.com/capabilities/embeddings) (Ollama docs, 4 min): local `/api/embed` endpoint and Python `ollama.embed()` / `httpx` usage with `embeddinggemma`
- 📖 [pgvector-python: Psycopg 3](https://github.com/pgvector/pgvector-python#psycopg-3) (pgvector-python docs, 5 min): `register_vector(conn)`, inserting vectors, and `<=>` cosine distance queries

## 4. 🤖 Agentic: semantic search MCP tool

*Prep: 0 min (relies on Sessions 1–3). Use the full hour to write the spec, have the agent build the `pgvector` embedding pipeline and FastMCP search tool, verify `EXPLAIN (ANALYZE, BUFFERS)`, and review every line.*

If you have extra time:

- 📓 [Chunking](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/03-rag/03-chunking.ipynb) (AI Engineer Notebooks): revisit if long NHTSA narratives need overlap or section splitting

## 5. 🔍 Trace: classify retrieval failures

*Prep: 8 min. Trace five real NHTSA queries end to end (query → `embeddinggemma` → `pgvector` index scan → MCP tool output) and sort every failure into a bucket.*

- 📓 [Why RAG fails](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/03-rag/04-why-rag-fails.ipynb) (AI Engineer Notebooks, 8 min): skim the four failure modes before tracing your five results
