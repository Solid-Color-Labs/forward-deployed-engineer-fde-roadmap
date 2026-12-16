# Week 3: Build a deterministic eval harness

Tasks are in this week's [issue](../../../issues). Every session fits strictly inside its 1-hour budget (`📖 Study`: ≤ 45 min training + 15–20 min hands-on code check; all other sessions: ≤ 10 min prep). Official library docs live under **Reference** for lookup while coding.

## 1. 📖 Study — Deterministic eval harnesses & Text-to-SQL

**Training budget:** 40 min (23 min live code-along videos + 17 min notebook code-along) + 20 min hands-on code check (`= 60 min`)

### Training (code-along)

- 🎬 [Build a Local Text-to-SQL Engine (Ollama, DuckDB, Streamlit)](https://www.youtube.com/watch?v=inlVFtbYKYg) (The Data and AI Guy, 12 min, May 2026 — full watch `0:00–12:18`, 12 min): live code walkthrough building a 100% local Text-to-SQL pipeline with Ollama, schema grounding, and read-only SQL safety validation
- 🎬 [Structured Outputs with Ollama from Local AI Models - Hands-on Tutorial](https://www.youtube.com/watch?v=jklzyaN514w) (Fahd Mirza, 11 min, Dec 2024 — full watch `0:00–11:17`, 11 min): live Python code-along constraining local Ollama responses to strict Pydantic JSON schemas for deterministic parsing
- 📓 [Measuring outputs](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/02-evals-basics/01-measuring-outputs.ipynb) (AI Engineer Notebooks, 17 min code-along): exact-match, numeric-tolerance, and execution-based scoring code

**Hands-on code check (20 min):** Run `01-measuring-outputs.ipynb` locally against Ollama (`qwen3.5:4b`), add a Pydantic structured-output schema for a generated SQL response, and tweak one grader to compare a parsed query result against a known numeric answer under [ADR-0002](../docs/adr/0002-local-models-and-exact-answers.md).

### Reference (look up while coding)

- 📖 [Generate a chat message](https://docs.ollama.com/api/chat) (Ollama docs): `/api/chat` request/response contract, `format` structured outputs, and deterministic sampling (`temperature: 0`)
- 📖 [Structured outputs](https://docs.ollama.com/capabilities/structured-outputs) (Ollama docs): JSON schema enforcement in `/api/chat`

### If you have extra time

- 🎬 [Chat with MySQL Database with Python | LangChain Tutorial](https://www.youtube.com/watch?v=9ccl1_Wu24Q&t=563s) (Alejandro AO, 37 min, Feb 2024 — watch `9:23–29:45`, 20 min): schema prompt construction and query execution walkthrough

## 2. ✏️ Design — Text-to-SQL & deterministic eval architecture

**Prep:** `0 min` (rely on Session 1; use the Reference links below while designing) · **Design:** `45 min` · **Write-up:** `15 min` (`= 60 min`)

Spend 45 minutes designing the Text-to-SQL and deterministic eval harness on paper with no AI — constrained strictly to local Ollama models and exact-answer grading ([ADR-0002](../docs/adr/0002-local-models-and-exact-answers.md)) — covering schema injection, read-only Postgres execution, statement timeouts, grading contracts, and saved run logs. Spend the final 15 minutes writing one page: the choices, the trade-offs, and what breaks first.

### Reference (look up while coding)

- 📖 [Privileges](https://www.postgresql.org/docs/current/ddl-priv.html) (PostgreSQL docs): least-privilege read-only database role for executing model-generated SQL safely
- 📖 [Generate a chat message](https://docs.ollama.com/api/chat) (Ollama docs): `/api/chat` options and deterministic sampling parameters

## 3. ✋ Hand — Minimal Ollama eval runner in Python

**Prep:** `0 min` (rely on Session 1 and your Session 2 design; use the Reference links below only while coding) · **Build:** `60 min`

Write a minimal Python eval runner from scratch (`httpx` + Ollama `/api/chat` + read-only `psycopg3` execution + exact-answer comparison) with no AI.

### Reference (look up while coding)

- 📖 [QuickStart](https://www.python-httpx.org/quickstart/) (HTTPX docs): synchronous `httpx.Client`, timeouts, and JSON POST requests
- 📖 [Generate a chat message](https://docs.ollama.com/api/chat) (Ollama docs): `/api/chat` payload and response fields
- 📖 [Basic module usage](https://www.psycopg.org/psycopg3/docs/basic/usage.html) (psycopg3 docs): read-only query execution

## 4. 🤖 Agentic — Full eval harness & saved run history

**Prep:** `0 min` (use the Reference links below while writing your spec and reviewing) · **Spec, build & review:** `60 min`

Spec the full harness (20-question runner, read-only Postgres role, JSON run artifacts with Ollama timing metrics, CLI summary table, and `pytest` tests), let Claude Code build, and review every line.

### Reference (look up while coding)

- 📖 [Usage metrics](https://docs.ollama.com/api/usage) (Ollama docs): prompt/eval token counts and timing fields worth persisting in every run log
- 📖 [Privileges](https://www.postgresql.org/docs/current/ddl-priv.html) (PostgreSQL docs): read-only role grants

## 5. 🔍 Trace — First local scores & error analysis

**Prep:** `10 min` · **Trace & write-up:** `50 min`

### Training (prep)

- 🎬 [How to Know If Your AI Agent Is Any Good](https://www.youtube.com/watch?v=SHMCGrNJJGc&t=2460s) (Laurie Voss, Arize AI, Oct 2026 — watch `41:00–50:30`, 10 min): inspecting individual failing runs, grouping errors from observed data instead of guessing categories up front, and prioritizing by frequency × severity

Use the remaining 50 minutes to trace one failing and one passing golden-set question end to end through the harness, bucket every failure mode from your first local run, and write up the week.
