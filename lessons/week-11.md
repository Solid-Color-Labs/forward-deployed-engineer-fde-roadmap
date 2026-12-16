# Week 11: Break it on purpose: prompt injection & audit logging

Tasks are in this week's [issue](../../../issues). Session 1 is a dedicated `Study session` (≤ 45 minutes of reading/watching plus ~20 minutes running a guided local example); all other sessions keep required prep ≤ 10 minutes.

## 1. 📖 Study: prompt injection, trust boundaries & agent attack surfaces

Total study: **33 min** reading/watching + **20 min** running and tweaking the notebook locally with Ollama (`qwen3.5:4b`, see [README](README.md#running-the-notebooks-locally)).

- 📖 [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/) (Simon Willison, 7 min): why private data + untrusted input + external actions breaks agent security
- 🎬 [Real AI Agent Attacks and What Would Have Stopped Them](https://www.youtube.com/watch?v=5O6jLtoeKrg) (Andrey Rybka, Bloomberg / AI Engineer, 16 min — watch `00:00–15:44`; layered defense starts at `03:04`, Rule of Two at `06:09`): real sandbox escapes, poisoned MCP packages, and deterministic tool brokers
- 📖 [OWASP Top 10 for Agentic Applications (2026)](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) (OWASP, 10 min): skim ASI01–ASI06 (goal hijack, tool misuse, privilege abuse, MCP supply chain, context poisoning)
- 📓 [Prompt injection and the trust boundary](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/07-security/01-prompt-injection-and-trust.ipynb) (AI Engineer Notebooks, 20 min hands-on): run locally against Ollama and tweak one injection payload to observe where the trust boundary fails

If you have extra time:

- 📖 [LLM01: prompt injection](https://genai.owasp.org/llmrisk/llm01-prompt-injection/) (OWASP, 7 min)

## 2. ✋ Hand: PII-safe structured audit logging in Python

- 📖 [Logging cheat sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html) (OWASP, 8 min): read "Which events to log" and "Data to exclude" before writing your Python audit logger and PII redaction filter from scratch

If you have extra time:

- 📖 [Logging HOWTO](https://docs.python.org/3/howto/logging.html) (Python docs): custom `Filter` and structured `Formatter` patterns in stdlib `logging`

## 3. 🤖 Agentic: deliver the customer's scope change

Nothing new to study (0 min). Use the full hour to ship the Week 10 scope change on the Python flagship with deterministic evals and PII-safe audit logging wired in.

## 4. 🤖 Agentic: red-team failure testing

- 📖 Revisit your Week 10 security design and Week 11 Study notes (5 min) to select 5–10 adversarial prompts (direct/indirect prompt injection, scope escalation, malformed tool arguments) to run as automated `pytest` failure tests against your local Ollama + FastMCP server

If you have extra time:

- 📓 [Reliability and fallbacks](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/08-operations/02-reliability-and-fallbacks.ipynb) (AI Engineer Notebooks): run locally with Ollama (`qwen3.5:4b`) to test graceful degradation patterns

## 5. 🔍 Trace: blocked attack & PII-redacted audit record

- 📖 [Security, compliance and customer data](https://www.theforwarddeployed.io/production/security-compliance) (The Forward Deployed, 8 min): what enterprise customers audit before approving an AI deployment

Trace one blocked attack and one PII-redacted audit log entry end to end, then write up the week's red-team failure notes.
