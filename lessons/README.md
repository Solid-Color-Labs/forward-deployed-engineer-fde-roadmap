# Lessons

One study list per week. Each session fits strictly inside its 1-hour budget, with deep dives separated into "If you have extra time".

## Session time budgets & code-first rules

- **📖 Study session** (entering a brand-new domain): **≤ 45 minutes** of real training material plus **15–20 minutes** coding along or running/extending real code. No expectation to build from scratch yet. Cohesive hands-on build-along videos or workshops (60–90+ min) may span **2 consecutive `Study sessions`** by chapter timestamps.
- **✋ Hand, 🤖 Agentic, ✏️ Design, and 🔍 Trace sessions**: **≤ 10 minutes** of required prep (or zero when preceded by a `Study session`), leaving 50+ minutes to build, design, or trace.
- **Training vs. Reference separation** (every technical session):
  - **Training (inside the hour):** ONLY real hands-on training — live code-along videos by real human engineering presenters (transcript-verified with chapter timestamps; no faceless AI-voiced channels), runnable notebooks, or end-to-end working application tutorials. Zero-code walls-of-text (AI-generated recipes, vendor glossaries, generic blog summaries) are excluded from technical sessions.
  - **Reference (look up while coding):** Official library API docs (`docs.python.org`, `httpx`, `pydantic`, `pytest`, `psycopg3`, `pgvector`, etc.) and syntax lookup guides — kept strictly for lookup while writing code, never masquerading as primary training.

## Resource icons

| Icon | Meaning |
|---|---|
| 🎬 | Video (verified runtime and watch timestamps) |
| 📖 | Reading |
| 📓 | Notebook with exercises |
| ⌨️ | Coding exercise |

Reading times are estimates from the word count. Pages without a time are reference docs: read the named part, not the whole page.

## Optional tracks

Extra tracks live in [optional/](optional/) outside the 65 core hours:

- [optional/leetcode-python.md](optional/leetcode-python.md) — weekly 30-minute Python LeetCode-style drills
- [optional/spring-ai-mcp.md](optional/spring-ai-mcp.md) — Spring AI 2.1 MCP server comparison
- [optional/backend-system-design.md](optional/backend-system-design.md) — senior backend system design checklist

## How I picked

Every topic on [roadmap.sh's FDE roadmap](https://roadmap.sh/forward-deployed-engineer) has a verdict in [topics.md](topics.md). For the ones worth learning, I chose official docs, people known for the subject, and material with exercises over general introductions. Everything linked in the core lessons is free (optional tracks note any paid books like DDIA).

## Running the notebooks locally

The [AI Engineer Notebooks](https://github.com/calmrocks/ai-engineer-notebooks) can be read on GitHub. To run one without an API key, skip its setup cells, install `openai`, and use a local model:

```python
from openai import OpenAI

client = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
MODEL = "qwen3.5:4b"
```

Some notebooks use extra helpers or packages from their setup cells, so expect small fixes.
