# Week 11: Break it on purpose: prompt injection & audit logging

Tasks are in this week's [issue](../../../issues). Session 1 is a dedicated code-first `Study session` (≤ 45 minutes of training plus 15–20 minutes running and extending local code with Ollama); all other sessions keep required prep ≤ 10 minutes, with official library docs and cheat sheets under **Reference (look up while coding)**.

## 1. 📖 Study — Prompt injection, trust boundaries & agent attack surfaces

**Training budget:** 31 min (16 min talk + 15 min local Ollama notebook code-along) + 29 min hands-on IDE coding (`= 60 min`)

### Training (code-along)

- 🎬 [Real AI Agent Attacks and What Would Have Stopped Them](https://www.youtube.com/watch?v=5O6jLtoeKrg) (Andrey Rybka, Bloomberg / AI Engineer, 16 min, Oct 2026): watch `00:00–15:44` (16 min; layered defense at `03:04`, Rule of Two at `06:09`) — real sandbox escapes, poisoned MCP packages, and deterministic tool brokers
- 📓 [Prompt injection and the trust boundary](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/07-security/01-prompt-injection-and-trust.ipynb) (AI Engineer Notebooks, 15 min code-along): clone and run locally against Ollama (`qwen3.5:4b`, see [README](README.md#running-the-notebooks-locally))

**Hands-on code check (29 min):** Modify two injection payloads in `01-prompt-injection-and-trust.ipynb` (one direct instruction override, one indirect tool-output injection), observe where the trust boundary fails on `qwen3.5:4b`, and write a programmatic Python guard that blocks the unauthorized action.

### Reference (look up while coding)

- 📖 [OWASP Top 10 for Agentic Applications (2026)](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) (OWASP): ASI01–ASI06 lookup (goal hijack, tool misuse, privilege abuse, MCP supply chain, context poisoning)
- 📖 [LLM01: Prompt Injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) (OWASP): attack taxonomy reference

### If you have extra time

- 📖 [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) (Simon Willison, 7 min): why private data + untrusted input + external actions breaks agent security

## 2. ✋ Hand — PII-safe structured audit logging in Python

**Prep:** `5 min` · **Build:** `55 min`

### Training (code-along)

- 🎬 [Modern Python logging](https://www.youtube.com/watch?v=9L77QExPmI0&t=770s) (mCoding / James Murphy, 22 min, Jan 2024): watch `12:50–17:10` (5 min) — live Python code subclassing `logging.Formatter` for JSON Lines (`.jsonl`) structured logs, passing `extra` context fields, and subclassing `logging.Filter` to censor private data

### Reference (look up while coding)

- 📖 [Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) (OWASP): "Which events to log" and "Data to exclude" lookup while implementing your PII redaction filter
- 📖 [Logging HOWTO](https://docs.python.org/3/howto/logging.html) (Python docs): `logging.Filter`, `logging.Formatter`, and `dictConfig` stdlib reference

### If you have extra time

- 🎬 [Modern Python logging](https://www.youtube.com/watch?v=9L77QExPmI0&t=1031s) (mCoding / James Murphy, 22 min): continue `17:11–21:30` (4 min) for non-blocking `QueueHandler` / `QueueListener` logging

## 3. 🤖 Agentic — Deliver the customer's scope change

**Prep:** `0 min` · **Build & review:** `60 min`

Nothing new to study. Use the full hour to ship the Week 10 scope change on the Python flagship with deterministic `pytest` evals and PII-safe structured audit logging wired in.

## 4. 🤖 Agentic — Red-team failure testing

**Prep:** `10 min` · **Build & review:** `50 min`

### Training (code-along)

- 📓 [Reliability and fallbacks](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/08-operations/02-reliability-and-fallbacks.ipynb) (AI Engineer Notebooks, 10 min code walkthrough): inspect the failure-handling harness locally against Ollama (`qwen3.5:4b`), then select 5–10 adversarial prompts (direct/indirect prompt injection, scope escalation, malformed tool arguments) from your Week 10 design and Week 11 Study notes to run as automated `pytest` failure tests against your local Ollama + FastMCP server

### Reference (look up while coding)

- 📖 [OWASP Top 10 for Agentic Applications (2026)](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) (OWASP): map each red-team `pytest` case to its ASI risk ID

## 5. 🔍 Trace — Blocked attack & PII-redacted audit record

**Prep:** `8 min` · **Trace & write-up:** `52 min`

### Training (code-along)

- 📖 [Security, compliance and customer data](https://www.theforwarddeployed.io/production/security-compliance) (The Forward Deployed, 8 min): enterprise audit checklist — use it while tracing one blocked attack and one PII-redacted `.jsonl` audit record end to end through your Python flagship, then write up the week's red-team failure notes
