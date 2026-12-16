# Week 4: Compare, speed up and choose

Tasks are in this week's [issue](../../../issues). Study is part of the hour, so start with the first list and stop when you know enough to begin.

## 1. Redis operations

- 🎬 [Understanding Redis Persistence: AOF and RDB with Docker](https://www.youtube.com/watch?v=1pfvz24BAUs) (Raphael De Lio, 19 min): from 2022; since Redis 7 the AOF is a folder of files, not one file
- 📖 [Key eviction](https://redis.io/docs/latest/develop/reference/eviction/) (Redis docs)

If you want more:

- 📖 [Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/) (Redis docs)
- 📖 [Redis image](https://hub.docker.com/_/redis) (Docker Hub)

## 2. Python: an agent loop

- 📖 [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) (Anthropic, 12 min)
- 📓 [Agent loop from scratch](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/05-agents/01-agent-loop-from-scratch.ipynb) (AI Engineer Notebooks): read up to "The loop", build yours, then compare

If you want more:

- 📖 [Memory for agents](https://www.langchain.com/blog/memory-for-agents) (LangChain, 5 min): memory and state in one short read
- 📖 [Design memory for a sales copilot](https://github.com/priyankavergadia/fde-cookbook/blob/main/02-engineering/recipes/2-agents/10-agent-memory/README.md) (The FDE Cookbook, 21 min)
- 📖 [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) (Anthropic, 16 min): when several agents are worth the cost

## 3. Agentic: compare models

Nothing new to study. Use the full hour.

If you want more:

- 🎬 [How to Use AI Benchmarks to Choose a Model](https://www.youtube.com/watch?v=U_lvjXwg19g) (Hamel Husain and Florian Brand): watch 1:20:00 to 1:23:30, why one run isn't enough to rank models

## 4. Agentic: inference optimization

- 📓 [Inference performance](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/09-serving-inference/02-inference-performance.ipynb) (AI Engineer Notebooks): batching, KV cache, quantization
- 🎬 [What Is LLM Inference?](https://www.youtube.com/watch?v=615-yWyS1n0) (IBM Technology, 7 min): what happens before and after the first token
- 🎬 [Optimize Your AI: Quantization Explained](https://www.youtube.com/watch?v=K75j8MkwgJ0) (Matt Williams, 12 min): uses Ollama; from 2024, so check the default context length in the docs

If you want more:

- 📖 [Context length](https://docs.ollama.com/context-length) (Ollama docs)
- 📖 [Mastering LLM techniques: inference optimization](https://developer.nvidia.com/blog/mastering-llm-techniques-inference-optimization/) (NVIDIA, 23 min): from 2023; the ideas still apply

## 5. Trace

- 📖 [Documenting architecture decisions](https://www.cognitect.com/blog/2011/11/15/documenting-architecture-decisions) (Michael Nygard, 6 min)
