# Week 2: Define the problem and what "correct" means

Tasks are in this week's [issue](../../../issues). Every session fits strictly inside its 1-hour budget (`📖 Study`: ≤ 45 min training + 15–20 min hands-on code check; all other sessions: ≤ 10 min prep). Official library docs live under **Reference** for lookup while coding.

## 1. 📖 Study — Golden sets & deterministic evals

**Training budget:** 40 min (14 min video + 11 min targeted reading + 15 min notebook code-along) + 20 min hands-on code check (`= 60 min`)

### Training (code-along)

- 🎬 [AI Eval Concepts Explained in 15 Minutes](https://www.youtube.com/watch?v=3rlYBCDK0K4) (Hamel Husain, Nov 2026 — watch `0:00–14:24`, 14 min): product-specific evals vs. foundation benchmarks, trace annotation, code-based assertions, and binary pass/fail discipline
- 📖 [Your AI Product Needs Evals](https://hamel.dev/blog/posts/evals/) (Hamel Husain, 11 min targeted skim): focus on Level 1 unit tests and domain-specific deterministic assertions before building features
- 📓 [Golden sets](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/04-evals/01-golden-sets.ipynb) (AI Engineer Notebooks, 15 min code-along): walk through golden-set structure, schema, and exact-answer grading code

**Hands-on code check (20 min):** Run `01-golden-sets.ipynb` locally against Ollama (`qwen3.5:4b`) and rewrite two test cases in Python so they grade strictly via exact-answer assertions under [ADR-0002](../docs/adr/0002-local-models-and-exact-answers.md) (no LLM-as-a-judge).

### Reference (look up while coding)

- 📖 [AI evals: everything you need to know](https://hamel.dev/blog/posts/evals-faq/) (Hamel Husain): reference FAQ; look up specific topics as needed
- 📖 [Pydantic v2 Models](https://docs.pydantic.dev/latest/concepts/models/) (Pydantic docs): `BaseModel` schemas for typed golden-set records

### If you have extra time

- 📖 [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) (Anthropic, 26 min): deep dive into deterministic vs. model-based graders and agent eval suites

## 2. ✋ Hand — Problem brief & business scoping

**Prep:** `10 min` · **Write:** `50 min`

### Training (prep)

- 📖 [Follow the money](https://fdetimes.net/en/guides/fde-business-acumen-follow-the-money/) (FDE Times, 7 min): turning "time saved" into a number finance accepts
- 📖 [Problem statement template](https://github.com/priyankavergadia/fde-cookbook/blob/main/03-soft-skills/templates/problem-statement.md) & [One-page scope template](https://github.com/priyankavergadia/fde-cookbook/blob/main/03-soft-skills/templates/one-page-scope.md) (The FDE Cookbook, 3 min skim — customer scoping templates)

Use the remaining 50 minutes to write the one-page problem brief, baseline ROI metric, and tight v1 scope by hand with no AI.

## 3. ✋ Hand — Seed golden set & ground-truth answers

**Prep:** `0 min` (builds directly on Session 1; use the Reference links below only while coding) · **Build:** `60 min`

Author the first 8–10 Superstore golden-set questions and compute their verified exact ground-truth answers in Python/`psycopg3` under [ADR-0002](../docs/adr/0002-local-models-and-exact-answers.md).

### Reference (look up while coding)

- 📖 [Basic module usage](https://www.psycopg.org/psycopg3/docs/basic/usage.html) (psycopg3 docs) · [json](https://docs.python.org/3/library/json.html) (Python docs)

## 4. 🤖 Agentic — Full 20-question golden set & eval spec

**Prep:** `8 min` · **Spec, build & review:** `52 min`

### Training (prep)

- 📖 [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) (Anthropic, 8 min): read only the grading and task-design sections to tighten your deterministic spec

Use the remaining 52 minutes to spec the 20-question golden set (`pydantic` schema, float/date tolerances, and edge cases), let Claude Code build the schema validator and `pytest` checks, and review every line.

### Reference (look up while coding)

- 📖 [Get started with pytest](https://docs.pytest.org/en/stable/getting-started.html) (pytest docs) · [Pydantic v2 Models](https://docs.pydantic.dev/latest/concepts/models/) (Pydantic docs)

## 5. 🔍 Trace — Golden set audit & week write-up

**Prep:** `8 min` · **Trace & write-up:** `52 min`

### Training (prep)

- 📖 [Set boundaries](https://basecamp.com/shapeup/1.2-chapter-03) (Shape Up, chapter 3, 8 min): sanity-checking that your scope and golden set have hard edges

Use the remaining 52 minutes to trace the agent-written golden-set validator end to end, manually verify five ground-truth answers against Postgres, and write up the week.
