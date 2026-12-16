# Roadmap

Five one-hour sessions a week, for 65 hours in total (January 4 – April 3, 2027). The tasks for each week are in its [issue](../../issues), and the study material is in [lessons/](lessons/README.md). Studying happens inside the hour.

| Week | Dates (2027) | Focus | Result |
|---|---|---|---|
| 0 | Before Jan 4 | Python crash course (3–4 hours for Java/Scala devs) | Small tested Python script (`uv`, `pydantic`, `httpx`, `pytest`) |
| 1 | Jan 4–8 | Meet the customer, FDE discovery & load practice data | Superstore data in Postgres, call notes |
| 2 | Jan 11–15 | Define the problem and what "correct" means | One-page problem brief, 20-question golden set |
| 3 | Jan 18–22 | Build a deterministic eval harness | First scores from a local model, Text-to-SQL design |
| 4 | Jan 25–29 | Hand-built Python agent loop, local inference & quantization | Working agent loop, model choice backed by numbers |
| 5 | Feb 1–5 | Start the flagship | Flagship repo, NHTSA vehicle complaints loaded (`psycopg3`) |
| 6 | Feb 8–12 | Python MCP server with FastMCP | Tested, read-only NHTSA data tools |
| 7 | Feb 15–19 | Eval pipeline and local tracing (Arize Phoenix) | Baseline score, OpenInference traces, halfway review |
| 8 | Feb 22–26 | RAG: embeddings, chunking & `pgvector` indexing | Search by meaning, RAG/indexing design |
| 9 | Mar 1–5 | RAG: hybrid search & retrieval evaluation | Precision/recall@K, before-and-after scores |
| 10 | Mar 8–12 | The customer changes their mind, add auth & tool boundaries | New scope, secured MCP server, security design |
| 11 | Mar 15–19 | Break it on purpose: prompt injection & audit logging | Audit log, red-team failure notes |
| 12 | Mar 22–26 | Governance, production FDE design & handover | Runbook, AI risk record, customer sign-off |
| 13 | Mar 29–Apr 3 | Catch up and review | Retrospective and next steps |

## The flagship

An All-Python MCP server that answers questions about vehicle safety complaints and recalls, using public data from the US National Highway Traffic Safety Administration (NHTSA). Built with the official Python MCP SDK (FastMCP), `psycopg3`, `pgvector`, `httpx`, `pytest`, and Arize Phoenix for local tracing, with local Ollama models throughout ([ADR-0002](docs/adr/0002-local-models-and-exact-answers.md), [ADR-0003](docs/adr/0003-vehicle-complaints-for-the-flagship.md), [ADR-0004](docs/adr/0004-all-python-flagship.md)).

## Two-speed pacing

The 65 core hours are spent strictly on genuine FDE gaps rather than repeating 10-YOE enterprise baseline skills:

- **Cut from core**: basic SQL, Git/Docker basics, basic REST APIs, generic Spring Boot CRUD, and undergrad Python drills.
- **Crash-course pace**: high-transfer skills get fast delta sessions — Week 0 compresses Java/Scala → Python into 3–4 hours (`uv`, collections/comprehensions, `dataclasses`/`pydantic`, `pytest`, `httpx`), and OAuth/API security mechanics, HTTP retries/backoff, and Postgres `EXPLAIN` plans stay concise.
- **Study-first pace (`📖 Study` → `✋ Hand` → `🤖 Agentic` → `🔍 Trace`)**: true 0-YOE domains — FDE customer discovery, deterministic eval harnesses, hand-built Python agent loops & quantization, authoring a FastMCP server, Arize Phoenix LLM/RAG/MCP observability, RAG + hybrid search, and AI security/governance — always open with a dedicated `Study session` before building from scratch.

## How a week works

| | Role | What it means |
|---|---|---|
| 📖 Study | 1 when entering a new domain | ≤ 45 minutes of curated reading/video plus 15–20 minutes running or tweaking a guided example. No pressure to build from scratch yet. |
| ✋ Hand | 1–2 | Written from scratch with no agent, chat or AI autocomplete (≤ 10 minutes prep). Docs are fine, and AI may review afterwards. |
| ✏️ Design | in place of one hand session | Up to 10 minutes of prep, 35–45 minutes designing an FDE/AI system on paper with no AI, then 15 minutes writing one page: the choices, the trade-offs, what breaks first. |
| 🤖 Agentic | 1–2 | I write the spec, the agent builds, and I review every line. |
| 🔍 Trace | 1 | I follow one piece of agent-written code end to end, then write up the week. |

In three of the weeks, a 💬 customer conversation replaces one agentic session.

## FDE & AI system design practice

| Week | Topic |
|---|---|
| 3 | Text-to-SQL & deterministic eval architecture |
| 8 | RAG, hybrid retrieval & `pgvector` indexing/query plans |
| 10 | Agent tool boundaries, auth & prompt-injection defense |
| 12 | End-to-end production FDE system design: load, failure modes, observability, cost, and handover |

## Optional tracks (outside the 65 hours)

These sit cleanly outside the 65 core hours so interview prep and enterprise Java optionality never crowd out core FDE shipping work:

- **[Python LeetCode-style drills](lessons/optional/leetcode-python.md)**: one 30-minute problem a week using idiomatic Python stdlib (`heapq`, `Counter`, two pointers, sliding window, graphs, DP). In a bad week, skip it.
- **[Spring AI 2.1 MCP server comparison](lessons/optional/spring-ai-mcp.md)**: rebuild or compare the MCP server in Java/Spring AI 2.1 for enterprise Java FDE optionality.
- **[Senior backend system design checklist](lessons/optional/backend-system-design.md)**: scaling, databases/storage, communication/APIs, and reliability/observability brush-up for interviews.

## Rules

- **Evals come before features.** If I can't measure a change, I don't make it.
- **A bad day is 15 minutes.** It still counts, and it still gets a log entry.
- **Never miss two weekdays in a row.**
- **A missed week is dropped, not stacked.** Week 13 is for catching up.

## Reading and courses

Each session's material is in [lessons/](lessons/README.md). These run through the whole plan:

- [FDE roadmap on roadmap.sh](https://roadmap.sh/forward-deployed-engineer): every topic has a verdict in [lessons/topics.md](lessons/topics.md)
- [The FDE Cookbook](https://github.com/priyankavergadia/fde-cookbook): system design recipes and customer skills
- [AI Engineer Notebooks](https://github.com/calmrocks/ai-engineer-notebooks): RAG and evals without a framework
- [Claude Certified Architect course](https://www.udemy.com/course/certified-claude-architect-masterclass-2026/): taken alongside this plan, outside the 65 hours
