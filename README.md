# Forward Deployed Engineer (FDE) Roadmap

My personal 90-day roadmap for growing from enterprise Java into forward deployed engineering: sitting with a customer, finding the real problem, and shipping AI that works inside messy systems.

It runs from January 4 to April 3, 2027, at five one-hour sessions a week.

- **[ROADMAP.md](ROADMAP.md)**: the 13 weeks and the rules
- **[Issues](../../issues)**: one per week, with that week's five tasks
- **[lessons/](lessons/README.md)**: what to read and watch for each session
- **[log/](log/README.md)**: three lines per session
- **[GLOSSARY.md](GLOSSARY.md)**: what the terms here mean
- **[docs/adr/](docs/adr)**: why things are set up this way
- **[docs/research/](docs/research)**: the reading behind the plan

Two sessions a week are written by hand, with no AI at all. I use agents for much of my work, and I want to keep the skills I need to judge what they produce.

## Getting started

Written for a Mac with Apple silicon and 16 GB of memory. You need [Homebrew](https://brew.sh) and [Docker Desktop](https://www.docker.com/products/docker-desktop/).

1. Install [SDKMAN](https://sdkman.io/install). It needs Bash 4 or newer and macOS ships 3.2, so install a current Bash first. Your own shell stays the same.

   ```bash
   brew install bash
   ```

   Run the installer with the new Bash by its full path. Plain `bash` can still start the old one.

   ```bash
   curl -s "https://get.sdkman.io" | "$(brew --prefix)/bin/bash"
   ```

   Open a new terminal, then check that this prints a version:

   ```bash
   sdk version
   ```

2. Clone this repo and go into it. Run every later step from this folder.

   ```bash
   git clone https://github.com/Solid-Color-Labs/forward-deployed-engineer-fde-roadmap.git ~/code/forward-deployed-engineer-fde-roadmap
   ```

   ```bash
   cd ~/code/forward-deployed-engineer-fde-roadmap
   ```

   Then install the Java version listed in `.sdkmanrc`.

   ```bash
   sdk env install
   ```

3. Install [uv](https://docs.astral.sh/uv/) for Python and [Ollama](https://ollama.com) for local models.

   ```bash
   brew install uv ollama
   ```

4. Start Ollama.

   ```bash
   brew services start ollama
   ```

5. Download the chat model (about 4 GB) and the embedding model (about 0.6 GB).

   ```bash
   ollama pull qwen3.5:4b
   ```

   ```bash
   ollama pull embeddinggemma
   ```

6. Start Docker Desktop, then the database (Postgres with pgvector).

   ```bash
   docker compose up -d
   ```

### Check it works

This should print Java 25:

```bash
java -version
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

## Layout

Each training module gets its own folder under `modules/`, with its own build and README, so Java and Python can sit side by side. Module folders appear when the work starts.

The flagship project gets its own repo in week 5.
