# Week 9: RAG, part 2 — hybrid search, retrieval evals, and context engineering

Tasks are in this week's [issue](../../../issues). Every session fits inside one hour: `📖 Study` sessions pair ≤ 45 minutes of code-along training with 15–20 minutes running and extending real code; `✋ Hand`, `🤖 Agentic`, and `🔍 Trace` sessions keep required prep to ≤ 10 minutes. All models and evals stay 100% local via Ollama (`embeddinggemma` + `qwen3.5:4b`) and deterministic expected-ID scoring ([ADR-0002](../docs/adr/0002-local-models-and-exact-answers.md), [ADR-0004](../docs/adr/0004-all-python-flagship.md)).

## 1. 📖 Study — Hybrid search (RRF), reranking, and retrieval evals

**Training budget:** 44 min (18 min live code-along & RRF SQL + 26 min retrieval evals & context engineering) + 16 min hands-on code check (`= 60 min`)

### Training (code-along)

- 🎬 [Advanced RAG Crash Course — Hybrid Search, Reranking, Chunking](https://www.youtube.com/watch?v=UrqpEhTr8Ow&t=968s) (NeuralNine, 41 min, Dec 2026): code along `16:08–26:55` and `31:55–33:58` (13 min) — contextual chunk enrichment, cross-encoder reranking, and BM25 + vector hybrid search in Python
- ⌨️ [pgvector-python: Hybrid search with RRF](https://github.com/pgvector/pgvector-python/blob/master/examples/hybrid_search/rrf.py) (pgvector-python, 5 min): read and prep the runnable 50-line `psycopg3` + Postgres `to_tsvector` + `pgvector` Reciprocal Rank Fusion CTE
- 🎬 [How to Evaluate Agent Retrieval](https://www.youtube.com/watch?v=hzWv-apa4k4&t=185s) (Hamel Husain with Glean engineers, 50 min, Nov 2026): watch `3:05–15:53` and `22:22–25:14` (16 min) — building enterprise retrieval eval sets, context selection metrics, and Precision@K vs. Recall@K when an LLM is the reader
- 🎬 [Context Engineering for AI Agents: 4 Failure Modes to Avoid](https://www.youtube.com/watch?v=BwXremQ-i6I) (IBM Technology, 10 min, Oct 2026): watch `0:00–10:15` (10 min) — context poisoning, distraction, confusion from tool bloat, and clash

**Hands-on code check (16 min):** Adapt `rrf.py` to your local Postgres + `pgvector` complaints table (swapping `SentenceTransformer` for local Ollama `embeddinggemma`), run vector-only, keyword-only (`to_tsvector`), and RRF queries on three NHTSA complaint queries, and diff the top-5 returned complaint IDs.

### Reference (look up while coding)

- 📖 [Precision and recall at K](https://www.evidentlyai.com/ranking-metrics/precision-recall-at-k) (Evidently AI): exact formulas for Precision@K and Recall@K when writing your deterministic scorer
- 📖 [Full Text Search: Tables and Indexes](https://www.postgresql.org/docs/current/textsearch-tables.html) (PostgreSQL docs): `to_tsvector`, `plainto_tsquery` / `websearch_to_tsquery`, and GIN indexes
- 📖 [pgvector-python: Cross-encoder reranking](https://github.com/pgvector/pgvector-python/blob/master/examples/hybrid_search/cross_encoder.py) (pgvector-python): optional second-stage local reranker pattern in `psycopg3`

### If you have extra time

- 📓 [Hybrid search and reranking](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/03-rag/02-hybrid-and-reranking.ipynb) (AI Engineer Notebooks): runnable notebook comparing BM25 + vector fusion and reranking
- 📖 [Contextual retrieval](https://www.anthropic.com/engineering/contextual-retrieval) (Anthropic, 10 min): benchmark deep dive on contextual chunk prefixes, BM25 + embeddings, RRF, and reranking
- 📖 [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (Anthropic, 14 min): curating the smallest high-signal token set, avoiding context rot, and keeping tool outputs tight

## 2. ✋ Hand — Retrieval eval scorer in Python (Precision@K and Recall@K)

**Prep:** `0 min` (studied in Session 1; use the Reference link below only to check formulas) · **Build:** `60 min`

Write and `pytest`-verify a deterministic Precision@K and Recall@K scorer in Python against labeled NHTSA complaint IDs (no LLM judge, per [ADR-0002](../docs/adr/0002-local-models-and-exact-answers.md)) with no AI generation or autocomplete.

### Reference (look up while coding)

- 📖 [Precision and recall at K](https://www.evidentlyai.com/ranking-metrics/precision-recall-at-k) (Evidently AI): Precision@K and Recall@K definitions and edge cases (`k=0`, empty retrieval set)

### If you have extra time

- 📓 [Hybrid search and reranking](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/03-rag/02-hybrid-and-reranking.ipynb) (AI Engineer Notebooks): inspect how retrieval sets are compared across strategies

## 3. ✋ Hand — Postgres hybrid search in `psycopg3`

**Prep:** `0 min` (rely on Session 1's `rrf.py` code check; use Reference docs below while coding) · **Build:** `60 min`

Write the GIN full-text index and parameterized `psycopg3` Reciprocal Rank Fusion query (with `make` / `model_year` filters and `EXPLAIN (ANALYZE, BUFFERS)`) from scratch with no AI generation or autocomplete.

### Reference (look up while coding)

- 📖 [Full Text Search: Tables and Indexes](https://www.postgresql.org/docs/current/textsearch-tables.html) (PostgreSQL docs): `to_tsvector`, `plainto_tsquery` / `websearch_to_tsquery`, and GIN indexes
- 📖 [pgvector-python: Hybrid search with RRF](https://github.com/pgvector/pgvector-python/blob/master/examples/hybrid_search/rrf.py) (pgvector-python): RRF CTE SQL template
- 📖 [pgvector-python: Cross-encoder reranking](https://github.com/pgvector/pgvector-python/blob/master/examples/hybrid_search/cross_encoder.py) (pgvector-python): optional second-stage local reranker pattern in `psycopg3`

## 4. 🤖 Agentic — Measure baseline, wire hybrid search + context budgets, re-score

**Prep:** `0 min` (rely on Sessions 1–3) · **Build & Review:** `60 min`

Capture baseline vector-only Precision@K and Recall@K on your golden set, write the spec and have the agent integrate hybrid RRF + tight context formatting into the FastMCP tool, re-run the deterministic retrieval evals, and review every line.

### Reference (look up while coding)

- 📖 [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (Anthropic): compact tool output formatting and token budget guidelines

### If you have extra time

- 🎬 [Context engineering explained: What every AI developer should know](https://www.youtube.com/watch?v=BBPQYtR7oUk&t=256s) (Google Cloud Tech, 10 min, Jul 2026): watch `4:16–9:50` (6 min) — the seven-component context stack and the Write / Select / Compress / Isolate loop

## 5. 🔍 Trace — End-to-end hybrid retrieval and before/after eval diff

**Prep:** `0 min` · **Trace:** `60 min`

Trace two NHTSA queries where hybrid search and context budgets changed the result (one improved, one still failing) from FastMCP tool call → SQL `tsvector` + `pgvector` RRF → formatted context → deterministic eval score, and write up the week's before-and-after Precision@K / Recall@K numbers.

### Reference (look up while coding)

- 📖 [Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html) (PostgreSQL docs): confirm both the GIN full-text index and `pgvector` HNSW index are used inside the RRF CTE
