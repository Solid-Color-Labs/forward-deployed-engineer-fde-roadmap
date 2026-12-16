# Week 1: Meet the customer, FDE discovery & load practice data

Tasks are in this week's [issue](../../../issues). Every session fits strictly inside its 1-hour budget (`📖 Study`: ≤ 45 min reading/video + 15–20 min guided example; all other sessions: ≤ 10 min prep).

## 1. 📖 Study: FDE discovery & scoping

**Study (36 min):**

- 🎬 [Forward Deployed Engineering 101](https://www.youtube.com/watch?v=KwhgfwOSToQ) (Kevin Bai, Anthropic, Jul 2026 — watch `0:00–13:08`, 13 min; Q&A follows): the FDE business model, why pure custom work is a trap, and reusable platform primitives
- 📖 [Notes on The Mom Test](https://mtlynch.io/book-reports/the-mom-test/) (Michael Lynch, 8 min): how to ask about concrete past behavior instead of pitching solutions
- 📓 [Scoping and discovery](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/11-customer-craft/01-scoping-and-discovery.ipynb) (AI Engineer Notebooks, 15 min reading): read through the scoping checklist and discovery rubric

**Guided example (15–20 min):**

Run `01-scoping-and-discovery.ipynb` locally against Ollama (`qwen3.5:4b`) and draft five concrete discovery questions tailored to the Superstore customer call.

**If you have extra time:**

- 🎬 [This Is How Forward Deployed Engineering Is Actually Done](https://www.youtube.com/watch?v=AD-EmZ3v6-g) (AI LABS, Aug 2026 — watch `0:00–8:00` and `9:00–15:00`, 14 min; skips sponsor): five-step FDE workflow audit and surfacing undocumented business rules
- 📖 [Forward Deployed Engineer (FDE): What Is It, Skills and Scope](https://fde.academy/blog/forward-deployed-engineer) (FDE Academy, 8 min): how the FDE role differs from internal engineering

## 2. 💬 Customer: Discovery call

**Prep (4 min):**

- 🎬 [If your interviews feel irrelevant, your prep was weak](https://www.youtube.com/watch?v=JWKHXzNrLo8) (Rob Fitzpatrick, author of *The Mom Test*, Jun 2026 — watch `0:00–3:28`, 4 min): lock in three learning goals before starting the customer call

Use the remaining 55 minutes to run the discovery call and capture structured call notes.

## 3. ✋ Hand: Python data profiling & Superstore loader

**Prep (10 min):**

- 📖 [Basic module usage](https://www.psycopg.org/psycopg3/docs/basic/usage.html) (psycopg3 docs, 6 min): parameterized queries, transactions, and connection context managers in Python
- 📖 [10 minutes to pandas](https://pandas.pydata.org/docs/user_guide/10min.html) (pandas docs, 4 min): read only "Viewing data" and "Grouping" for quick CSV profiling

Use the remaining 50 minutes to profile the Superstore CSV and write a minimal Python + `psycopg3` loader from scratch with no AI.

## 4. 🤖 Agentic: Idempotent Postgres load & verification

**Prep (8 min):**

- 📖 [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) (Claude Code docs, 4 min): read "Give Claude a check to run"
- 📖 [INSERT … ON CONFLICT](https://www.postgresql.org/docs/current/sql-insert.html#SQL-ON-CONFLICT) (PostgreSQL docs, 4 min): reference for making a data load safe to run twice

Use the remaining 52 minutes to write the spec, let Claude Code build the idempotent loader with `pytest` verification checks, and review every line.

## 5. 🔍 Trace: Data pipeline & week write-up

**Prep (3 min):**

- 📖 [A debugging manifesto](https://jvns.ca/blog/2022/12/08/a-debugging-manifesto/) (Julia Evans, 3 min)

Use the remaining 57 minutes to trace one Superstore row end to end through the agent-written loader into Postgres, then write up the week.
