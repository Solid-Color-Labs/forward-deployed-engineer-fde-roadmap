# Week 3: Build a deterministic eval harness

Tasks are in this week's [issue](../../../issues). Every session fits strictly inside its 1-hour budget (`📖 Study`: ≤ 45 min reading/video + 15–20 min guided example; all other sessions: ≤ 10 min prep).

## 1. 📖 Study: Deterministic eval harnesses & Text-to-SQL

**Study (40 min):**

- 📖 [Design text-to-SQL for a retailer's sales data](https://github.com/priyankavergadia/fde-cookbook/blob/main/02-engineering/recipes/1-knowledge-systems/05-text-to-sql/README.md) (The FDE Cookbook, 20 min): schema grounding, read-only execution, and failure modes on retail sales data — almost exactly this week's problem
- 📖 [Generate a chat message](https://docs.ollama.com/api/chat) (Ollama docs, 8 min): `/api/chat` request/response contract, `format` structured outputs, and deterministic sampling
- 📓 [Measuring outputs](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/02-evals-basics/01-measuring-outputs.ipynb) (AI Engineer Notebooks, 12 min reading): exact-match, numeric-tolerance, and execution-based scoring

**Guided example (15–20 min):**

Run `01-measuring-outputs.ipynb` locally against Ollama (`qwen3.5:4b`) and tweak one grader to compare a parsed query result against a known numeric answer under [ADR-0002](../docs/adr/0002-local-models-and-exact-answers.md).

## 2. ✏️ Design: Text-to-SQL & deterministic eval architecture

**Prep (5 min):**

- 📖 [Privileges](https://www.postgresql.org/docs/current/ddl-priv.html) (PostgreSQL docs, 5 min): least-privilege read-only database role for executing model-generated SQL safely

Spend 40 minutes designing the Text-to-SQL and deterministic eval harness on paper with no AI — constrained strictly to local Ollama models and exact-answer grading ([ADR-0002](../docs/adr/0002-local-models-and-exact-answers.md)) — covering schema injection, read-only Postgres execution, statement timeouts, grading contracts, and saved run logs. Spend the final 15 minutes writing one page: the choices, the trade-offs, and what breaks first.

## 3. ✋ Hand: Minimal Ollama eval runner in Python

**Prep (6 min):**

- 📖 [QuickStart](https://www.python-httpx.org/quickstart/) (httpx docs, 6 min): synchronous `httpx.Client`, timeouts, and JSON POST requests

Use the remaining 54 minutes to write a minimal Python eval runner from scratch (`httpx` + Ollama `/api/chat` + read-only `psycopg3` execution + exact-answer comparison) with no AI.

## 4. 🤖 Agentic: Full eval harness & saved run history

**Prep (5 min):**

- 📖 [Usage metrics](https://docs.ollama.com/api/usage) (Ollama docs, 5 min): prompt/eval token counts and timing fields worth persisting in every run log

Use the remaining 55 minutes to spec the full harness (20-question runner, read-only Postgres role, JSON run artifacts with Ollama timing metrics, CLI summary table, and `pytest` tests), let Claude Code build, and review every line.

## 5. 🔍 Trace: First local scores & error analysis

**Prep (10 min):**

- 🎬 [How to Know If Your AI Agent Is Any Good](https://www.youtube.com/watch?v=SHMCGrNJJGc) (Laurie Voss, Arize AI, Oct 2026 — watch `41:00–50:30`, 10 min): inspecting individual failing runs, grouping errors from observed data instead of guessing categories up front, and prioritizing by frequency × severity

Use the remaining 50 minutes to trace one failing and one passing golden-set question end to end through the harness, bucket every failure mode from your first local run, and write up the week.
