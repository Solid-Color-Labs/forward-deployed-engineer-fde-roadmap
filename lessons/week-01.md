# Week 1: Meet the customer, FDE discovery & load practice data

Tasks are in this week's [issue](../../../issues). Every session fits strictly inside its 1-hour budget (`📖 Study`: ≤ 45 min training + 15–20 min hands-on code check; all other sessions: ≤ 10 min prep). Official library docs live under **Reference** for lookup while coding.

## 1. 📖 Study — FDE discovery & scoping

**Training budget:** 40 min (21 min discovery fundamentals + 19 min notebook code-along) + 20 min hands-on code check (`= 60 min`)

### Training (code-along)

- 🎬 [Forward Deployed Engineering 101](https://www.youtube.com/watch?v=KwhgfwOSToQ) (Kevin Bai, Anthropic, Jul 2026 — watch `0:00–13:08`, 13 min; Q&A follows): the FDE business model, why pure custom work is a trap, and reusable platform primitives
- 📖 [Notes on The Mom Test](https://mtlynch.io/book-reports/the-mom-test/) (Michael Lynch, 8 min): how to ask about concrete past behavior instead of pitching solutions
- 📓 [Scoping and discovery](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/11-customer-craft/01-scoping-and-discovery.ipynb) (AI Engineer Notebooks, 19 min code-along): walk through the scoping checklist, discovery rubric, and runnable prompt cells

**Hands-on code check (20 min):** Run `01-scoping-and-discovery.ipynb` locally against Ollama (`qwen3.5:4b`), adapt one scoping rubric cell to the Superstore retail domain, and draft five concrete discovery questions tailored to the customer call.

## 2. 💬 Customer — Discovery call

**Prep:** `4 min` · **Call & notes:** `56 min`

### Training (prep)

- 🎬 [If your interviews feel irrelevant, your prep was weak](https://www.youtube.com/watch?v=JWKHXzNrLo8) (Rob Fitzpatrick, author of *The Mom Test*, Jun 2026 — watch `0:00–3:28`, 4 min): lock in three learning goals before starting the customer call

Use the remaining 56 minutes to run the discovery call and capture structured call notes.

## 3. ✋ Hand — Python data profiling & Superstore loader

**Prep:** `0 min` (rely on Week 0 Python workflow; use the Reference links below only while coding) · **Build:** `60 min`

Profile the Superstore CSV and write a minimal Python + `psycopg3` loader from scratch with no AI.

### Reference (look up while coding)

- 📖 [Basic module usage](https://www.psycopg.org/psycopg3/docs/basic/usage.html) (psycopg3 docs): parameterized queries, transactions, and connection context managers
- 📖 [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html) (pandas docs): "Viewing data" and "Grouping" for quick CSV profiling

## 4. 🤖 Agentic — Idempotent Postgres load & verification

**Prep:** `0 min` (use the Reference links below while writing your spec and reviewing) · **Spec, build & review:** `60 min`

Write the spec, let Claude Code build the idempotent loader with `pytest` verification checks, and review every line.

### Reference (look up while coding)

- 📖 [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (Claude Code docs): "Give Claude a check to run"
- 📖 [INSERT … ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html#SQL-ON-CONFLICT) (PostgreSQL docs): making a data load safe to run twice

## 5. 🔍 Trace — Data pipeline & week write-up

**Prep:** `3 min` · **Trace & write-up:** `57 min`

### Training (prep)

- 📖 [A debugging manifesto](https://jvns.ca/blog/2022/12/08/a-debugging-manifesto/) (Julia Evans, 3 min)

Use the remaining 57 minutes to trace one Superstore row end to end through the agent-written loader into Postgres, then write up the week.
