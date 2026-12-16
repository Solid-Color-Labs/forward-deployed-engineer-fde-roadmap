# Week 7: Eval pipeline and local tracing (Arize Phoenix)

Tasks are in this week's [issue](../../../issues). Session 3 is a dedicated `Study session` (≤ 45 minutes reading/watching plus 15–20 minutes running a guided example). All other sessions keep required prep to ≤ 10 minutes. Everything runs locally on Ollama (`qwen3.5:4b`) and single-process Arize Phoenix ([ADR-0002](../docs/adr/0002-local-models-and-exact-answers.md), [ADR-0004](../docs/adr/0004-all-python-flagship.md)).

## 1. ✋ Hand: NHTSA golden set & actionable tool errors

_Prep: 8 min (≤ 10 min). Write the NHTSA golden set (checkable exact answers per `ADR-0002`) and tighten tool error messages by hand._

- 📓 [Tool design](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/05-agents/02-tool-design.ipynb) (AI Engineer Notebooks, 8 min): read the "Errors that teach" section

If you have extra time:

- 📖 [A field guide to rapidly improving AI products](https://hamel.dev/blog/posts/field-guide/) (Hamel Husain, 28 min)

## 2. 🤖 Agentic: deterministic eval pipeline & versioned prompts

_Prep: 10 min (≤ 10 min). Wire the local Ollama eval runner against the FastMCP tools, version prompts in git, and record the baseline score._

- 📓 [Regression evals](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/04-evals/03-regression-evals.ipynb) (AI Engineer Notebooks, 10 min): evals as CI with deterministic thresholds (run against local Ollama `qwen3.5:4b`; skip hosted LLM-as-a-judge cells per `ADR-0002`)

If you have extra time:

- 📖 [What is prompt management?](https://www.braintrust.dev/articles/what-is-prompt-management) (Braintrust, 8 min): versioning prompts in git alongside eval runs
- 📖 [Automated regression testing](https://roadmap.sh/ai-engineer/automated-regression-testing) (roadmap.sh, 19 min)
- 🎬 [How to Build the Right Evals for AI Agents](https://www.youtube.com/watch?v=jCE3tDDcuKE) (Elizabeth Hutton, Arize AI, watch `4:00 to 12:00`, 8 min): narrow CI regression evals and turning real traces into eval cases
- 🎬 [Evals for High-Stakes AI Agents](https://www.youtube.com/watch?v=obfPzbapMIM) (Langfuse, AI Engineer, watch `20:00 to 39:00`, 19 min): from a golden set to a check that runs on every change

## 3. 📖 Study: LLM/RAG/MCP observability with Arize Phoenix

_Study: 36 min (≤ 45 min) + 20–24 min guided example. Learn local OpenInference tracing before instrumenting the flagship._

- 📖 [Setup tracing (Arize Phoenix)](https://arize.com/docs/phoenix/tracing/how-to-tracing/setup-tracing) (Arize Phoenix docs, 10 min): single-process local Phoenix (`http://localhost:6006`) and `phoenix.otel.register` — lightweight for 16 GB RAM
- 🎬 [How to See Inside Your AI Agent: Tracing, Latency & Cost with Arize Phoenix](https://www.youtube.com/watch?v=Z6c2Xtruywc) (TechyTacos, watch `5:30 to 12:58`, 8 min): OpenTelemetry vs OpenInference semantic conventions (`LLM`, `TOOL`, `AGENT` spans) and reading latency/tool spans in the local Phoenix UI
- 📖 [Ollama tracing with OpenInference](https://arize.com/docs/phoenix/integrations/llm-providers/ollama/ollama-tracing) (Arize Phoenix docs, 8 min): `openinference-instrumentation-ollama` for local chat, tool calls, and token counts
- 🎬 [Tracing MCP Clients & Servers: How-To](https://www.youtube.com/watch?v=dhK2pWQdGjk) (Arize AI, 10 min): propagating OpenInference trace context across MCP client and server boundaries into one unified trace

Guided example (20–24 min): start local Phoenix (`uvx --from arize-phoenix phoenix serve`), run the minimal `OllamaInstrumentor` snippet against local `qwen3.5:4b`, and inspect the captured spans at `http://localhost:6006`.

If you have extra time:

- 📖 [OpenInference MCP instrumentation](https://github.com/Arize-ai/openinference/tree/main/python/instrumentation/openinference-instrumentation-mcp) (Arize OpenInference GitHub): context-propagation setup for both client and server processes
- 📓 [Observability and LLMOps](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/08-operations/01-observability-and-llmops.ipynb) (AI Engineer Notebooks)

## 4. 🤖 Agentic: instrument flagship with Arize Phoenix

_Prep: 0 min. Relies on Session 3's `Study session`; use the full hour to wire `arize-phoenix-otel`, `openinference-instrumentation-ollama`, and `openinference-instrumentation-mcp` into the flagship._

Nothing new to study. Instrument the eval runner and FastMCP server so every golden-set run emits unified OpenInference traces to local Phoenix.

If you have extra time:

- 📖 [What is an evaluation pipeline?](https://arize.com/glossary/evaluation-pipeline/) (Arize, 6 min)

## 5. 🔍 Trace: debug agent logic in Arize Phoenix & halfway review

_Prep: 6 min (≤ 10 min). Inspect one failing golden-set trace in Phoenix to find the first wrong step, then write the halfway review._

- 📖 [What is agent debugging?](https://arize.com/glossary/debugging-agents/) (Arize, 6 min): find the first wrong step in the trace tree, not the last
