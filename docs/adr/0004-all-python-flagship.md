# All-Python flagship with FastMCP and Arize Phoenix

The entire NHTSA flagship is built in Python — using the official Python MCP SDK (FastMCP), `psycopg3`, `pgvector`, `httpx`, `pytest`, and Arize Phoenix for local tracing — instead of building the MCP server in Java and Spring AI 2.1. With 10+ years of production Java and Spring Boot experience and zero professional years in Python, spending core hours on Spring plumbing repeats existing strengths, whereas end-to-end Python AI, eval, RAG, and MCP fluency carries far higher portability across 2027 FDE roles.

## Considered options

- **Spring AI 2.1 MCP server with Python data and eval scripts**: plays to existing enterprise Java strengths, but splits the flagship across two runtimes and spends 15–20 core hours on Java/Spring setup instead of genuine 0-YOE FDE gaps. Spring AI 2.1 is preserved as an optional extra lesson (`lessons/optional/spring-ai-mcp.md`) outside the 65 core hours.
- **Self-hosted Langfuse or Grafana LGTM for observability**: multi-container stacks (ClickHouse, Redis, MinIO, or full LGTM) compete with Ollama and Postgres on a 16 GB laptop. Arize Phoenix runs as a single lightweight Python process with OpenTelemetry/OpenInference instrumentation.

## Consequences

- One language (`uv`-managed Python) covers data loading, MCP server tools, RAG retrieval, deterministic eval harnesses, and tracing.
- Java and SDKMAN move out of core prerequisites into optional setup for the extra Spring AI lesson.
- Existing decisions (`ADR-0001` through `ADR-0003`) stay intact: one training repo plus a separate flagship repo, local-only Ollama models scored against known answers, and NHTSA vehicle complaints as the flagship dataset.
