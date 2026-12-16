# Week 4: Hand-built Python agent loop, local inference & quantization

Tasks are in this week's [issue](../../../issues). Every session fits strictly inside its 1-hour budget (`📖 Study`: ≤ 45 min reading/video + 15–20 min guided example; all other sessions: ≤ 10 min prep).

## 1. 📖 Study: Agent architectures, tool calling & state

**Study (43 min):**

- 📖 [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (Anthropic, 12 min): workflows vs. agents, and when a plain script beats an agent loop
- 📖 [What are Tools?](https://huggingface.co/learn/agents-course/en/unit1/tools) (Hugging Face Agents Course, 8 min): tool schemas, descriptions, and why tool contracts decide agent reliability
- 📖 [Memory for agents](https://www.langchain.com/blog/memory-for-agents) (LangChain, 5 min): short-term vs. long-term state patterns (context for keeping the flagship stateless)
- 📖 [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) (Anthropic, 10 min skim): focus on coordination overhead and when multiple agents are worth the cost
- 📓 [Agent loop from scratch](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/05-agents/01-agent-loop-from-scratch.ipynb) (AI Engineer Notebooks, 8 min reading): read up to "The loop"

**Guided example (15–20 min):**

Run `01-agent-loop-from-scratch.ipynb` locally against Ollama (`qwen3.5:4b`) and add a max-steps guard so a looping model terminates cleanly.

**If you have extra time:**

- 📖 [Design memory for a sales copilot](https://github.com/priyankavergadia/fde-cookbook/blob/main/02-engineering/recipes/2-agents/10-agent-memory/README.md) (The FDE Cookbook, 21 min)

## 2. ✋ Hand: Python tool-calling agent loop from scratch

**Prep (6 min):**

- 📖 [Tool calling](https://docs.ollama.com/capabilities/tool-calling) (Ollama docs, 6 min): native `/api/chat` `tools` schema and `tool_calls` response format

Use the remaining 54 minutes to build a minimal Python tool-calling agent loop from scratch (no framework — `httpx`, read-only SQL tool, structured error return, and step cap) with no AI.

## 3. 📖 Study: Local inference, quantization & KV cache

**Study (41 min):**

- 🎬 [What Is LLM Inference?](https://www.youtube.com/watch?v=615-yWyS1n0) (IBM Technology, Oct 2026 — watch `0:00–7:46`, 8 min): compute-bound prefill vs. memory-bandwidth-bound decode, KV cache, TTFT, and inter-token latency
- 🎬 [Inference Engines explained in 10min..](https://www.youtube.com/watch?v=_xM8scs4_x4) (Caleb Writes Code, Sep 2026 — watch `0:00–4:12` and `5:05–9:09`, 8 min; skips sponsor): how `llama.cpp` (Ollama's engine), vLLM, and SGLang manage memory mapping, KV cache, and batching
- 🎬 [Optimize Your AI: Quantization Explained](https://www.youtube.com/watch?v=K75j8MkwgJ0) (Matt Williams, Dec 2024 — watch `1:04–10:30`, 10 min; skips blooper reel): Q2/Q4/Q8/K-quants and Ollama KV cache quantization (`OLLAMA_FLASH_ATTENTION`, `OLLAMA_KV_CACHE_TYPE`)
- 📖 [Context length](https://docs.ollama.com/context-length) (Ollama docs, 5 min): current default context length and memory impact
- 📓 [Inference performance](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/09-serving-inference/02-inference-performance.ipynb) (AI Engineer Notebooks, 10 min reading): batching, KV cache, and quantization trade-offs

**Guided example (15–20 min):**

Run `ollama ps` and compare `qwen3.5:4b` RAM usage, TTFT, and tokens/sec at default context vs. `OLLAMA_KV_CACHE_TYPE=q8_0` on your 16 GB laptop.

**If you have extra time:**

- 📖 [Mastering LLM techniques: inference optimization](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/) (NVIDIA, 23 min): hardware-level deep dive on KV cache management and quantization

## 4. 🤖 Agentic: Local model benchmark & quantization trade-offs

**Prep (4 min):**

- 🎬 [How to Use AI Benchmarks to Choose a Model](https://www.youtube.com/watch?v=U_lvjXwg19g) (Hamel Husain & Florian Brand, Nov 2026 — watch `1:20:00–1:23:30`, 4 min): why single-run averages without variance or standard error mislead when ranking models

Use the remaining 56 minutes to spec a multi-model local benchmark runner over your Week 3 golden set (comparing local Ollama models and quantizations on exact-answer accuracy, TTFT, tokens/sec, and RAM under [ADR-0002](../docs/adr/0002-local-models-and-exact-answers.md)), let Claude Code build, and review every line.

## 5. 🔍 Trace: Agent loop trace & model choice ADR

**Prep (6 min):**

- 📖 [Documenting architecture decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (Michael Nygard, 6 min)

Use the remaining 54 minutes to trace one multi-step tool-calling path through your agent loop end to end, record your local model choice backed by eval numbers in an ADR, and write up the week.
