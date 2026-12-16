# Week 1: Meet the customer, FDE discovery & load practice data

Tasks are in this week's [issue](../../../issues). Every session fits strictly inside its 1-hour budget (`📖 Study`: ≤ 35 min code-along training + 25+ min hands-on IDE coding; all other sessions: ≤ 10 min prep). Official library docs live under **Reference** for lookup while coding.

## 1. 📖 Study — FDE discovery & scoping

**Training budget:** 32 min (13 min FDE talk + 19 min notebook code-along) + 28 min hands-on code check (`= 60 min`)

### Training (code-along)

- 🎬 [Forward Deployed Engineering 101](https://www.youtube.com/watch?v=KwhgfwOSToQ) (Kevin Bai, Anthropic, Jul 2026 — watch `0:00–13:08`, 13 min): the FDE business model, why pure custom work is a trap, and reusable platform primitives
- 📓 [Scoping and discovery](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/11-customer-craft/01-scoping-and-discovery.ipynb) (AI Engineer Notebooks, 19 min code-along): walk through the scoping checklist, discovery rubric, and runnable prompt cells

**Hands-on code check (28 min):** Run `01-scoping-and-discovery.ipynb` locally against Ollama (`qwen3.5:4b`), adapt one scoping rubric cell to the Superstore retail domain, and draft five concrete discovery questions tailored to the customer call.

### If you have extra time

- 📖 [Notes on The Mom Test](https://mtlynch.io/book-reports/the-mom-test/) (Michael Lynch, 8 min): how to ask about concrete past behavior instead of pitching solutions

## 2. 💬 Customer — Discovery call

**Prep:** `4 min` · **Call & notes:** `56 min`

### Training (prep)

- 🎬 [If your interviews feel irrelevant, your prep was weak](https://www.youtube.com/watch?v=JWKHXzNrLo8) (Rob Fitzpatrick, author of *The Mom Test*, Jun 2026 — watch `0:00–3:28`, 4 min): lock in three learning goals before starting the customer call

Use the remaining 56 minutes to run the discovery call and capture structured call notes.

## 3. 📖 Study — Python + PostgreSQL (`psycopg3`) & CSV loading

**Training budget:** 26 min live code-along + 34 min IDE practice (`= 60 min`)

### Training (code-along)

- 🎬 [Connecting Python to PostgreSQL: A Beginner's Guide with Psycopg](https://www.youtube.com/watch?v=dqraxmxD514) (Learn Python With Dan, 11 min, Apr 2024 — full watch): live IDE code-along opening a Postgres connection, creating tables, running parameterized inserts, and querying rows from Python
- 📖 [Building Python Apps With PostgreSQL and Psycopg3](https://www.tigerdata.com/learn/building-python-apps-with-postgresql-and-psycopg3) (TigerData, 15 min code-along): step-by-step `psycopg3` (`uv add "psycopg[binary]"`) connection context managers, parameterized `%s` queries, and batch inserts

**Hands-on code check (34 min):** Inside `modules/superstore-loader/`, connect to your local Docker Postgres via `psycopg3`, create a scratch table, insert 5 sample CSV rows using `csv.DictReader` + parameterized `%s` queries, and verify with a `SELECT` query.

### Reference (look up while coding)

- 📖 [Basic module usage](https://www.psycopg.org/psycopg3/docs/basic/usage.html) (psycopg3 docs): connection/cursor context managers and transactions
- 📖 [INSERT … ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html#SQL-ON-CONFLICT) (PostgreSQL docs): making a data load safe to run twice
- 📖 [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html) (pandas docs): "Viewing data" and "Grouping" for quick CSV profiling

### If you have extra time

- 🎬 [Connect to PostgreSQL from Python (Using SQL in Python)](https://www.youtube.com/watch?v=UDWlmsGChBc) (Tech with Kumaresan, 12 min, Jan 2026): alternative live CRUD walkthrough

## 4. ✋ Hand — Superstore Python + `psycopg3` loader

**Prep:** `0 min` (builds directly on Session 3's `psycopg3` code-along; use Reference links only while coding) · **Build:** `60 min`

Profile the Superstore CSV and write a clean, idempotent Python + `psycopg3` loader (`INSERT ... ON CONFLICT`) from scratch with no AI.

### Reference (look up while coding)

- 📖 [Basic module usage](https://www.psycopg.org/psycopg3/docs/basic/usage.html) (psycopg3 docs) · [INSERT … ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html#SQL-ON-CONFLICT) (PostgreSQL docs)

## 5. 🤖 Agentic & 🔍 Trace — `pytest` verification, end-to-end trace & write-up

**Prep:** `3 min` · **Verify, trace & write-up:** `57 min`

### Training (prep)

- 📖 [A debugging manifesto](https://jvns.ca/blog/2022/12/08/a-debugging-manifesto/) (Julia Evans, 3 min)

Have Claude Code add `pytest` idempotency checks (running the loader twice produces identical row counts), review every line, trace one Superstore row end to end from CSV into Postgres, and write up `log/week-01.md`.

### Reference (look up while coding)

- 📖 [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (Claude Code docs): "Give Claude a check to run"
