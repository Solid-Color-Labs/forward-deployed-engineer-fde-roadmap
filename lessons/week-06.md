# Week 6: Python MCP server with FastMCP

Tasks are in this week's [issue](../../../issues). Session 1 is a dedicated code-first `Study session` (≤ 45 minutes of live code-along video + runnable SDK examples plus 15–20 minutes running/extending code). All other sessions keep required prep to ≤ 10 minutes, with official API docs kept under **Reference** for lookup while coding.

## 1. 📖 Study — MCP protocol, transports & Python FastMCP

**Training budget:** 43 min (8 min protocol overview + 25 min live code-along + 10 min runnable SDK examples) + 17 min hands-on code check (`= 60 min`)

### Training (code-along)

- 🎬 [How Model Context Protocol (MCP) actually works](https://www.youtube.com/watch?v=cGuyrANVi4A) (Google Cloud Tech, 8 min, Jun 2026): full watch (8 min) — host/client/server split and tools vs. resources vs. prompts
- 🎬 [Python + MCP: Building MCP servers with FastMCP](https://www.youtube.com/watch?v=_mUuhOwv9PY&t=1083s) (Microsoft Reactor, 63 min, Dec 2025): code along `18:03–42:52` (25 min) — live Python FastMCP server authoring (`@mcp.tool`, `@mcp.resource`, `@mcp.prompt`, and `stdio` vs. Streamable HTTP transports)
- ⌨️ [Official Python MCP SDK: `examples/servers`](https://github.com/modelcontextprotocol/python-sdk/tree/main/examples/servers) (MCP GitHub, 10 min code walkthrough): inspect the runnable server examples (`simple-tool/` and server layout) to see official SDK idioms and `stdio` logging discipline

**Hands-on code check (17 min):** Initialize a minimal FastMCP server locally (`uv add "mcp[cli]"`), write one typed `@mcp.tool` returning structured data, launch it with `uv run mcp dev`, and invoke the tool once in MCP Inspector.

### Reference (look up while coding)

- 📖 [Build an MCP server (Python)](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server) (MCP docs): Python quickstart, type-hint schema generation, and the `stdio` logging rule (never `print()` to stdout)
- 📖 [Official Python MCP SDK docs](https://py.sdk.modelcontextprotocol.io/) (MCP docs): `FastMCP` (v1) / `MCPServer` (v2) API reference

### If you have extra time

- 🎬 [FastMCP Tutorial: Build an MCP Server the FastAPI Way](https://www.youtube.com/watch?v=raHW_gklmDw) (Eric Roby, 13 min, Jul 2026): concise FastAPI→FastMCP walkthrough with `uv`, type hints, docstrings, and Claude Desktop setup
- 🎬 [Intro to MCP Servers – Model Context Protocol with Python Course](https://www.youtube.com/watch?v=DosHnyq78xY&t=286s) (freeCodeCamp / Carlos Leon, 73 min, Oct 2025): watch `04:46–49:58` for three additional hands-on FastMCP coding scenarios (`stdio` + Streamable HTTP)
- 📖 [Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture) (MCP docs, 17 min)

## 2. ✋ Hand — First read-only FastMCP tool (`psycopg3`)

**Prep:** `0 min` (rely on Session 1's `Study session`; look up `psycopg3` parameter binding while coding) · **Build:** `60 min`

Write one parameterized read-only NHTSA lookup tool from scratch with no AI generation or autocomplete, logging strictly to `stderr` so `stdio` JSON-RPC framing stays clean.

### Reference (look up while coding)

- 📖 [Passing parameters to SQL queries](https://www.psycopg.org/psycopg3/docs/basic/params.html) (psycopg3 docs): parameterized `%s` queries, never string interpolation
- 📖 [Build an MCP server (Python)](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server) (MCP docs): `@mcp.tool` schema rules and `stdio` logging

## 3. 🤖 Agentic — NHTSA data tools & agent tool design

**Prep:** `10 min` (≤ 10 min) · **Build:** `50 min`

Spec the read-only NHTSA toolset so tools match real customer questions rather than mirroring raw database tables, let the agent implement, and review every line.

### Training (code-along)

- 🎬 [Why We Deleted Our MCP Server and Rebuilt It](https://www.youtube.com/watch?v=jJQoVkd5yLg&t=285s) (Abhi Arya, AI Engineer, 17 min, Oct 2026): watch `4:45–9:05` (4 min) — why one tool per endpoint fails and how fewer, structured tools keep agents verifiable
- 📓 [Tool design](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/05-agents/02-tool-design.ipynb) (AI Engineer Notebooks, 6 min): inspect the before-and-after tool schema pairs (consolidate workflows and return high-signal context)

### Reference (look up while coding)

- 📖 [Writing effective tools for AI agents](https://www.anthropic.com/research/writing-tools-for-agents) (Anthropic): "Principles for writing effective tools" checklist

### If you have extra time

- 🎬 [Why We Deleted Our MCP Server and Rebuilt It](https://www.youtube.com/watch?v=jJQoVkd5yLg) (Abhi Arya, AI Engineer, full 17 min, Oct 2026): surfacing uncertainty and self-improving instrumentation

## 4. 🤖 Agentic — `pytest` suite & Claude Code connection

**Prep:** `0 min` (look up FastMCP testing and Claude Code MCP registration docs while coding) · **Build:** `60 min`

Add fast in-memory `pytest` coverage for every NHTSA FastMCP tool and wire the local `stdio` server into Claude Code.

### Reference (look up while coding)

- 📖 [Testing FastMCP servers](https://gofastmcp.com/docs/servers/testing) (FastMCP docs): in-memory client testing with `pytest` and `pytest-asyncio`
- 📖 [Connect Claude Code to tools with MCP](https://code.claude.com/docs/en/mcp) (Claude Code docs): registering and verifying a local `stdio` server
- 📖 [How to use fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html) (pytest docs): database fixtures for Postgres integration tests

## 5. 🔍 Trace — Raw MCP messages in MCP Inspector

**Prep:** `0 min` (look up MCP Inspector docs while tracing) · **Trace:** `60 min`

Trace one agent-written NHTSA tool call end to end in MCP Inspector — inspecting `tools/list`, `tools/call`, and raw JSON-RPC payloads — then write up the week.

### Reference (look up while coding)

- 📖 [MCP Inspector](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector) (MCP docs): inspect `tools/list`, `tools/call`, and raw JSON-RPC payloads

### If you have extra time

- 🎬 [Python + MCP: Building MCP servers with FastMCP](https://www.youtube.com/watch?v=_mUuhOwv9PY&t=2809s) (Microsoft Reactor, 63 min, Dec 2025): watch `46:49–49:06` (2 min) — live MCP Inspector walkthrough
