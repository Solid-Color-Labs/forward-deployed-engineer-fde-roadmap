# Week 7: Eval pipeline and local tracing (Arize Phoenix)

Tasks are in this week's [issue](../../../issues). Session 3 is a dedicated code-first `Study session` (≤ 45 minutes of live code-along video + runnable Python tracing code plus 15–20+ minutes running/extending code). All other sessions keep required prep to ≤ 10 minutes. Everything runs locally on Ollama (`qwen3.5:4b`) and single-process Arize Phoenix ([ADR-0002](../docs/adr/0002-local-models-and-exact-answers.md), [ADR-0004](../docs/adr/0004-all-python-flagship.md)).

## 1. ✋ Hand — NHTSA golden set & actionable tool errors

**Prep:** `8 min` (≤ 10 min) · **Build:** `52 min`

Write the NHTSA golden set (checkable exact answers per `ADR-0002`) and tighten tool error messages by hand with no AI generation or autocomplete.

### Training (code-along)

- 📓 [Tool design](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/05-agents/02-tool-design.ipynb) (AI Engineer Notebooks, 8 min): inspect and run the "Errors that teach" code cells

### Reference (look up while coding)

- 📖 [ADR-0002: Local models, scored against known answers](../docs/adr/0002-local-models-and-exact-answers.md): exact-answer golden set rules for local Ollama (`qwen3.5:4b`)

### If you have extra time

- 📖 [A field guide to rapidly improving AI products](https://hamel.dev/blog/posts/field-guide/) (Hamel Husain, 28 min)

## 2. 🤖 Agentic — Deterministic eval pipeline & versioned prompts

**Prep:** `10 min` (≤ 10 min) · **Build:** `50 min`

Wire the local Ollama (`qwen3.5:4b`) eval runner against the FastMCP tools, version prompts in git alongside eval runs, and record the baseline score.

### Training (code-along)

- 📓 [Regression evals](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/04-evals/03-regression-evals.ipynb) (AI Engineer Notebooks, 10 min): evals as CI with deterministic thresholds (run against local Ollama `qwen3.5:4b`; skip hosted LLM-as-a-judge cells per `ADR-0002`)

### Reference (look up while coding)

- 📖 [Get started with pytest](https://docs.pytest.org/en/stable/getting-started.html) (pytest docs): running deterministic eval assertions in CI

### If you have extra time

- 🎬 [How to Build the Right Evals for AI Agents](https://www.youtube.com/watch?v=jCE3tDDcuKE&t=240s) (Elizabeth Hutton, Arize AI, 17 min, Jul 2026): watch `4:00–12:00` (8 min) — narrow CI regression evals and turning real traces into eval cases
- 🎬 [Evals for High-Stakes AI Agents](https://www.youtube.com/watch?v=obfPzbapMIM&t=1200s) (Doneyli De Jesus & Annabell Schäfer, AI Engineer, 54 min, Oct 2026): watch `20:00–39:00` (19 min) — from a golden set to a check that runs on every change

## 3. 📖 Study — LLM/RAG/MCP observability with Arize Phoenix

**Training budget:** 36 min (26 min live video walkthroughs + 10 min runnable Python code) + 24 min hands-on code check (`= 60 min`)

### Training (code-along)

- 🎬 [OpenTelemetry Concepts for AI: Span, Trace, Session](https://www.youtube.com/watch?v=7XgNHzHXeaM) (Mikyo King, Arize AI, 9 min, Jun 2025): full watch (9 min) — spans, parent-child trace trees, `trace_id`, and sessions in Arize Phoenix
- 🎬 [How to See Inside Your AI Agent: Tracing, Latency & Cost with Arize Phoenix](https://www.youtube.com/watch?v=Z6c2Xtruywc&t=374s) (TechyTacos, 13 min, Oct 2026): watch `6:14–12:58` (7 min) — live setup of `phoenix.otel.register`, local Phoenix UI, and reading latency, token counts, and `LLM`/`TOOL`/`AGENT` spans
- 🎬 [Tracing MCP Clients & Servers: How-To](https://www.youtube.com/watch?v=dhK2pWQdGjk) (John, Arize AI, 10 min, Apr 2025): full watch (10 min) — live Python walkthrough propagating OpenInference trace context across an MCP client and server into one unified trace
- ⌨️ [OpenInference MCP Tracing Examples](https://github.com/Arize-ai/openinference/tree/main/python/instrumentation/openinference-instrumentation-mcp/examples) (Arize OpenInference GitHub, 10 min code walkthrough): inspect the runnable Python client/server instrumentation code (`phoenix.otel.register` + `MCPInstrumentor`)

**Hands-on code check (24 min):** Start local Phoenix (`uvx --from arize-phoenix phoenix serve`), run a minimal `OllamaInstrumentor` script against local `qwen3.5:4b` (using the Reference Ollama tracing snippet below), and inspect the captured `LLM` span, token counts, and latency at `http://localhost:6006`.

### Reference (look up while coding)

- 📖 [Setup tracing (Arize Phoenix)](https://arize.com/docs/phoenix/tracing/how-to-tracing/setup-tracing) (Arize Phoenix docs): single-process local Phoenix (`http://localhost:6006`) and `phoenix.otel.register` — lightweight for 16 GB RAM
- 📖 [Ollama tracing with OpenInference](https://arize.com/docs/phoenix/integrations/llm-providers/ollama/ollama-tracing) (Arize Phoenix docs): `openinference-instrumentation-ollama` for local chat, tool calls, and token counts
- 📖 [OpenInference MCP instrumentation](https://github.com/Arize-ai/openinference/tree/main/python/instrumentation/openinference-instrumentation-mcp) (Arize OpenInference GitHub): context-propagation setup for both client and server processes

### If you have extra time

- 📓 [Arize Phoenix Tracing Tutorials](https://github.com/Arize-ai/phoenix/tree/main/tutorials/tracing) (Arize AI GitHub): official runnable Python tracing notebooks
- 📓 [Observability and LLMOps](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/08-operations/01-observability-and-llmops.ipynb) (AI Engineer Notebooks)

## 4. 🤖 Agentic — Instrument flagship with Arize Phoenix

**Prep:** `0 min` (rely on Session 3's `Study session`) · **Build:** `60 min`

Wire `arize-phoenix-otel`, `openinference-instrumentation-ollama`, and `openinference-instrumentation-mcp` into the flagship eval runner and FastMCP server so every golden-set run emits unified OpenInference traces to local Phoenix (`uvx --from arize-phoenix phoenix serve`).

### Reference (look up while coding)

- 📖 [Setup tracing (Arize Phoenix)](https://arize.com/docs/phoenix/tracing/how-to-tracing/setup-tracing) (Arize Phoenix docs) · [Ollama tracing](https://arize.com/docs/phoenix/integrations/llm-providers/ollama/ollama-tracing) (Arize Phoenix docs) · [OpenInference MCP instrumentation](https://github.com/Arize-ai/openinference/tree/main/python/instrumentation/openinference-instrumentation-mcp) (Arize OpenInference GitHub)

## 5. 🔍 Trace — Debug agent logic in Arize Phoenix & halfway review

**Prep:** `0 min` (no new reading; inspect live traces in Phoenix UI) · **Trace:** `60 min`

Open one failing golden-set trace in local Arize Phoenix (`http://localhost:6006`) and walk the span tree top-down (`AGENT` → `LLM` → `TOOL` → MCP server span) to pinpoint the **first wrong step** (bad tool choice, malformed SQL parameter, or missing record — not the final answer), then write the halfway review.

### Reference (look up while coding)

- 📖 [Arize Phoenix Tracing Tutorials](https://github.com/Arize-ai/phoenix/tree/main/tutorials/tracing) (Arize AI GitHub): span attributes and trace-tree inspection reference
