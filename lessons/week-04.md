# Week 4: Hand-built Python agent loop, local inference & quantization

Tasks are in this week's [issue](../../../issues). Every session fits strictly inside its 1-hour budget (`📖 Study`: ≤ 45 min training + 15–20 min hands-on code check; all other sessions: ≤ 10 min prep). Official library docs live under **Reference** for lookup while coding.

## 1. 📖 Study — Agent loop from scratch & tool calling

**Training budget:** 40 min (25 min live code-along video + 15 min notebook code-along) + 20 min hands-on code check (`= 60 min`)

### Training (code-along)

- 🎬 [How AI Agents Actually Work (Explained in One Python File)](https://www.youtube.com/watch?v=Q3Gb7Rjre3U) (Dave Ebbelaar, 32 min, Sep 2025 — code along `0:00–24:56`, 25 min): building a tool-calling agent class, tool schemas, execution loop, and conversation state from scratch in pure Python with no framework
- 📓 [Agent loop from scratch](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/05-agents/01-agent-loop-from-scratch.ipynb) (AI Engineer Notebooks, 15 min code-along): walk through the tool-dispatch loop and stopping conditions in runnable cells

**Hands-on code check (20 min):** Run `01-agent-loop-from-scratch.ipynb` locally against Ollama (`qwen3.5:4b`), add a `max_steps` guard and structured tool-error return so a looping or failing model terminates cleanly.

### Reference (look up while coding)

- 📖 [Tool calling](https://docs.ollama.com/capabilities/tool-calling) (Ollama docs): native `/api/chat` `tools` schema and `tool_calls` response format
- 📖 [What are Tools?](https://huggingface.co/learn/agents-course/en/unit1/tools) (Hugging Face Agents Course): tool schemas and contract design reference

### If you have extra time

- 🎬 [Calling Functions from Ollama in Python with Pydantic!](https://www.youtube.com/watch?v=-fIv5efHvxU) (Make Data Useful, 13 min, Feb 2025): live Python walkthrough wiring Ollama tool calls with Pydantic validation
- 📖 [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (Anthropic, 12 min): workflows vs. agents, and when a plain script beats an agent loop
- 📖 [Memory for agents](https://www.langchain.com/blog/memory-for-agents) (LangChain, 5 min): short-term vs. long-term state patterns (context for keeping the flagship stateless)
- 📖 [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) (Anthropic, 10 min skim): coordination overhead and when multiple agents are worth the cost

## 2. ✋ Hand — Python tool-calling agent loop from scratch

**Prep:** `0 min` (rely on Session 1; use the Reference links below only while coding) · **Build:** `60 min`

Build a minimal Python tool-calling agent loop from scratch (no framework — `httpx`, read-only SQL tool, structured error return, and step cap) with no AI.

### Reference (look up while coding)

- 📖 [Tool calling](https://docs.ollama.com/capabilities/tool-calling) (Ollama docs): native `/api/chat` `tools` schema and `tool_calls` response format
- 📖 [QuickStart](https://www.python-httpx.org/quickstart/) (HTTPX docs): synchronous `httpx.Client` and timeouts

## 3. 📖 Study — Local inference, quantization & KV cache

**Training budget:** 40 min (26 min engineering videos + 14 min notebook code-along) + 20 min hands-on code check (`= 60 min`)

### Training (code-along)

- 🎬 [What Is LLM Inference?](https://www.youtube.com/watch?v=615-yWyS1n0) (IBM Technology, Oct 2026 — watch `0:00–7:46`, 8 min): compute-bound prefill vs. memory-bandwidth-bound decode, KV cache, TTFT, and inter-token latency
- 🎬 [Inference Engines explained in 10min..](https://www.youtube.com/watch?v=_xM8scs4_x4) (Caleb Writes Code, Sep 2026 — watch `0:00–4:12` and `5:05–9:09`, 8 min; skips sponsor): how `llama.cpp` (Ollama's engine), vLLM, and SGLang manage memory mapping, KV cache, and batching
- 🎬 [Optimize Your AI: Quantization Explained](https://www.youtube.com/watch?v=K75j8MkwgJ0&t=64s) (Matt Williams, Dec 2024 — watch `1:04–10:30`, 10 min; skips blooper reel): Q2/Q4/Q8/K-quants and Ollama KV cache quantization (`OLLAMA_FLASH_ATTENTION`, `OLLAMA_KV_CACHE_TYPE`)
- 📓 [Inference performance](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/09-serving-inference/02-inference-performance.ipynb) (AI Engineer Notebooks, 14 min code-along): batching, KV cache, and quantization trade-offs in runnable Python

**Hands-on code check (20 min):** Run `02-inference-performance.ipynb` and `ollama ps` locally to compare `qwen3.5:4b` RAM usage, TTFT, and tokens/sec at default context vs. `OLLAMA_KV_CACHE_TYPE=q8_0` on your 16 GB laptop.

### Reference (look up while coding)

- 📖 [Context length](https://docs.ollama.com/context-length) (Ollama docs): current default context length and memory impact
- 📖 [Usage metrics](https://docs.ollama.com/api/usage) (Ollama docs): `prompt_eval_duration`, `eval_duration`, and tokens/sec fields

### If you have extra time

- 📖 [Mastering LLM techniques: inference optimization](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/) (NVIDIA, 23 min): hardware-level deep dive on KV cache management and quantization

## 4. 🤖 Agentic — Local model benchmark & quantization trade-offs

**Prep:** `4 min` · **Spec, build & review:** `56 min`

### Training (prep)

- 🎬 [How to Use AI Benchmarks to Choose a Model](https://www.youtube.com/watch?v=U_lvjXwg19g&t=4800s) (Hamel Husain & Florian Brand, Nov 2026 — watch `1:20:00–1:23:30`, 4 min): why single-run averages without variance or standard error mislead when ranking models

Use the remaining 56 minutes to spec a multi-model local benchmark runner over your Week 3 golden set (comparing local Ollama models and quantizations on exact-answer accuracy, TTFT, tokens/sec, and RAM under [ADR-0002](../docs/adr/0002-local-models-and-exact-answers.md)), let Claude Code build, and review every line.

### Reference (look up while coding)

- 📖 [Usage metrics](https://docs.ollama.com/api/usage) (Ollama docs) · [Context length](https://docs.ollama.com/context-length) (Ollama docs)

## 5. 🔍 Trace — Agent loop trace & model choice ADR

**Prep:** `6 min` · **Trace & write-up:** `54 min`

### Training (prep)

- 📖 [Documenting architecture decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (Michael Nygard, 6 min)

Use the remaining 54 minutes to trace one multi-step tool-calling path through your agent loop end to end, record your local model choice backed by eval numbers in an ADR, and write up the week.
