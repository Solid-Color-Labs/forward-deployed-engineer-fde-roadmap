# Forward Deployed Engineer (FDE) Roadmap

My personal 90-day roadmap for growing from enterprise Java into forward deployed engineering: sitting with a customer, finding the real problem, and shipping AI that works inside messy systems.

It runs from January 4 to April 3, 2027, at five one-hour sessions a week (65 hours total), with an All-Python flagship and local models throughout.

- **[ROADMAP.md](ROADMAP.md)**: the 13 weeks, two-speed pacing, and rules
- **[Issues](../../issues)**: one per week, with that week's five tasks
- **[lessons/](lessons/README.md)**: what to read and watch for each session, plus optional tracks
- **[log/](log/README.md)**: three lines per session
- **[GLOSSARY.md](GLOSSARY.md)**: what the terms here mean
- **[docs/adr/](docs/adr)**: why things are set up this way
- **[docs/research/](docs/research)**: the reading behind the plan

New domains start with a dedicated `Study session`, followed by `Hand sessions` written from scratch with no AI at all. I use agents for much of my work, and I want to keep the skills I need to judge what they produce.

## Getting started

Written for a Mac with Apple silicon and 16 GB of memory. You need [Homebrew](https://brew.sh) and [Docker Desktop](https://www.docker.com/products/docker-desktop/).

1. Clone this repo and go into it. Run every later step from this folder.

   ```bash
   git clone https://github.com/Solid-Color-Labs/forward-deployed-engineer-fde-roadmap.git ~/code/forward-deployed-engineer-fde-roadmap
   ```

   ```bash
   cd ~/code/forward-deployed-engineer-fde-roadmap
   ```

2. Install [uv](https://docs.astral.sh/uv/) for Python and [Ollama](https://ollama.com) for local models.

   ```bash
   brew install uv ollama
   ```

3. Start Ollama.

   ```bash
   brew services start ollama
   ```

4. Download the chat model (about 4 GB) and the embedding model (about 0.6 GB).

   ```bash
   ollama pull qwen3.5:4b
   ```

   ```bash
   ollama pull embeddinggemma
   ```

5. Start Docker Desktop, then the database (Postgres with `pgvector`).

   ```bash
   docker compose up -d
   ```

6. Verify [Arize Phoenix](https://phoenix.arize.com/) can launch via `uvx` (used in Week 7 for local LLM/RAG/MCP tracing; runs as a single lightweight Python process alongside Ollama and Postgres).

   ```bash
   uvx --from arize-phoenix phoenix --help
   ```

### Check it works

This should print your `uv` version:

```bash
uv --version
```

This should answer in a sentence:

```bash
ollama run qwen3.5:4b "Say hello in one sentence."
```

This should print `CREATE EXTENSION`:

```bash
docker compose exec db psql -U fde -c "CREATE EXTENSION IF NOT EXISTS vector"
```

If the model is slow, close your browser first. Memory is the limit on 16 GB.

## Optional setup: Spring AI extra lesson

Java is not required for the 65-hour core roadmap or the All-Python flagship ([ADR-0004](docs/adr/0004-all-python-flagship.md)). Only follow these steps if you take the optional [Spring AI 2.1 MCP comparison lesson](lessons/optional/spring-ai-mcp.md).

1. Install [SDKMAN](https://sdkman.io/install). It needs Bash 4 or newer and macOS ships 3.2, so install a current Bash first. Your own shell stays the same.

   ```bash
   brew install bash
   ```

   Run the installer with the new Bash by its full path. Plain `bash` can still start the old one.

   ```bash
   curl -s "https://get.sdkman.io" | "$(brew --prefix)/bin/bash"
   ```

2. Open a new terminal, check `sdk version`, then install the Java version listed in `.sdkmanrc`:

   ```bash
   sdk env install
   java -version
   ```

## Layout

Each training module gets its own folder under `modules/`, with its own build and README. Core modules are Python (`uv`), and optional Java/Spring AI modules can sit alongside them when explored. Module folders appear when the work starts.

The flagship project gets its own repo in week 5.
