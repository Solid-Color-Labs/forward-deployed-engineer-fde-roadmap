# Week 9: RAG, part 2 — hybrid search, retrieval evals, and context engineering

Tasks are in this week's [issue](../../../issues). Every session fits inside one hour: `📖 Study` sessions budget ≤ 45 minutes of curated reading/video plus 15–20 minutes running a guided example; `✋ Hand`, `🤖 Agentic`, and `🔍 Trace` sessions keep required prep to ≤ 10 minutes. All models and evals stay 100% local via Ollama and deterministic expected-ID scoring ([ADR-0002](../docs/adr/0002-local-models-and-exact-answers.md)).

## 1. 📖 Study: retrieval metrics, hybrid search, reranking, and context engineering

*Study budget: 40 min reading + 15–20 min guided example.*

- 📖 [Precision and recall at K](https://www.evidentlyai.com/ranking-metrics/precision-recall-at-k) (Evidently AI, 11 min): Precision@K, Recall@K, and why retrieval must be scored separately from generation
- 📖 [Contextual retrieval](https://www.anthropic.com/engineering/contextual-retrieval) (Anthropic, 10 min): combining embeddings with BM25, Reciprocal Rank Fusion (RRF), contextual chunk prefixes, and reranking
- 📖 [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) (Anthropic, 14 min): curating the smallest high-signal token set, avoiding context rot, and keeping tool outputs tight
- 📖 [pgvector-python: Hybrid search with RRF](https://github.com/pgvector/pgvector-python/blob/master/examples/hybrid_search/rrf.py) (pgvector-python, 5 min): 50-line `psycopg3` + Postgres `to_tsvector` + `pgvector` Reciprocal Rank Fusion CTE

Guided example (15–20 min): adapt `rrf.py` to your local Postgres + `pgvector` table (using Ollama `embeddinggemma` instead of `SentenceTransformer`) and compare vector-only, keyword-only, and RRF results on three NHTSA complaint queries.

If you have extra time:

- 🎬 [How to Evaluate Agent Retrieval](https://www.youtube.com/watch?v=hzWv-apa4k4) (Hamel Husain with Glean engineers, 16 min, watch `3:05–15:53` and `22:22–25:14`): building enterprise retrieval eval sets, context selection metrics, and precision vs. recall when an LLM is the reader
- 🎬 [Advanced RAG Crash Course](https://www.youtube.com/watch?v=UrqpEhTr8Ow) (NeuralNine, 11 min, watch `16:00–27:00`): contextual chunk enrichment and cross-encoder reranking in Python
- 🎬 [Context Engineering for AI Agents: 4 Failure Modes to Avoid](https://www.youtube.com/watch?v=BwXremQ-i6I) (IBM Technology, 10 min, watch `0:00–10:15`): context poisoning, distraction, confusion from tool bloat, and clash

## 2. ✋ Hand: retrieval eval scorer in Python (Precision@K and Recall@K)

*Prep: 0 min (studied in Session 1). Use the full hour to write and `pytest`-verify a deterministic Precision@K / Recall@K scorer against labeled NHTSA complaint IDs with no AI generation.*

If you have extra time:

- 📓 [Hybrid search and reranking](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/03-rag/02-hybrid-and-reranking.ipynb) (AI Engineer Notebooks): worked reference for BM25 + vector fusion and reranking

## 3. ✋ Hand: Postgres hybrid search in psycopg3

*Prep: 9 min. Write the GIN full-text index and parameterized `psycopg3` Reciprocal Rank Fusion query (with `make`/`model_year` filters and `EXPLAIN (ANALYZE, BUFFERS)`) from scratch with no AI generation.*

- 📖 [Full Text Search: Tables and Indexes](https://www.postgresql.org/docs/current/textsearch-tables.html) (PostgreSQL docs, 5 min): `to_tsvector`, `plainto_tsquery` / `websearch_to_tsquery`, and GIN indexes
- 📖 [pgvector-python: Cross-encoder reranking](https://github.com/pgvector/pgvector-python/blob/master/examples/hybrid_search/cross_encoder.py) (pgvector-python, 4 min): optional second-stage local reranker pattern in `psycopg3`

## 4. 🤖 Agentic: measure baseline, wire hybrid search + context budgets, re-score

*Prep: 0 min. Use the full hour to capture baseline vector-only Precision@K / Recall@K, spec and integrate hybrid RRF + tight context formatting in the FastMCP tool, re-run the retrieval evals, and review every line.*

If you have extra time:

- 🎬 [Context engineering explained: What every AI developer should know](https://www.youtube.com/watch?v=BBPQYtR7oUk) (Google Cloud Tech, 6 min, watch `4:16–9:50`): the seven-component context stack and the Write / Select / Compress / Isolate loop

## 5. 🔍 Trace: end-to-end hybrid retrieval and before/after eval diff

*Prep: 0 min. Trace two queries where hybrid search and context budgets changed the result (one improved, one still failing) from MCP call → SQL `tsvector` + `pgvector` RRF → formatted context → eval score, and write up the week's before-and-after numbers.*
