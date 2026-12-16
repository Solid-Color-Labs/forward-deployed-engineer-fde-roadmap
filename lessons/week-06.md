# Week 6: Python MCP server with FastMCP

Tasks are in this week's [issue](../../../issues). Session 1 is a dedicated `Study session` (≤ 45 minutes reading/watching plus 15–20 minutes running a guided example). All other sessions keep required prep to ≤ 10 minutes.

## 1. 📖 Study: MCP protocol, transports & Python FastMCP

_Study: 40 min (≤ 45 min) + 20 min guided example. No pressure to build the flagship server yet._

- 🎬 [How Model Context Protocol (MCP) actually works](https://www.youtube.com/watch?v=cGuyrANVi4A) (Google Cloud Tech, 8 min): host/client/server split and tools vs resources vs prompts
- 📖 [Build an MCP server (Python)](https://modelcontextprotocol.io/docs/2026-07-28/develop/build-server) (MCP docs, 10 min): Python quickstart, type-hint schema generation, and the `stdio` logging rule (never `print()` to stdout)
- 🎬 [Python + MCP: Building MCP servers with FastMCP](https://www.youtube.com/watch?v=_mUuhOwv9PY) (Microsoft Reactor, watch `18:00 to 40:00`, 22 min): `@mcp.tool`, `@mcp.resource`, `@mcp.prompt`, and `stdio` vs Streamable HTTP transports

Guided example (20 min): run a minimal FastMCP server locally with `uv run mcp dev` and invoke one tool in the browser UI.

If you have extra time:

- 📖 [Architecture overview](https://modelcontextprotocol.io/docs/2026-07-28/learn/architecture) (MCP docs, 17 min)
- 📖 [Official Python MCP SDK docs](https://py.sdk.modelcontextprotocol.io/) (MCP docs): `FastMCP` (v1) / `MCPServer` (v2) API reference

## 2. ✋ Hand: first read-only FastMCP tool (`psycopg3`)

_Prep: 6 min (≤ 10 min). Relies on Session 1's `Study session`; write one parameterized read-only NHTSA lookup tool from scratch._

- 📖 [Passing parameters to SQL queries](https://www.psycopg.org/psycopg3/docs/basic/params.html) (psycopg3 docs, 6 min): parameterized `%s` queries, never string interpolation

## 3. 🤖 Agentic: NHTSA data tools & agent tool design

_Prep: 10 min (≤ 10 min). Spec the read-only NHTSA toolset so tools match real questions rather than mirroring raw tables._

- 🎬 [Why We Deleted Our MCP Server and Rebuilt It](https://www.youtube.com/watch?v=jJQoVkd5yLg) (Abhi Arya, AI Engineer, watch `4:45 to 9:05`, 4 min): why one tool per endpoint fails and how fewer, structured tools keep agents verifiable
- 📖 [Writing effective tools for AI agents](https://www.anthropic.com/research/writing-tools-for-agents) (Anthropic, 6 min skim): read "Principles for writing effective tools" — consolidate workflows and return high-signal context

If you have extra time:

- 🎬 [Why We Deleted Our MCP Server and Rebuilt It](https://www.youtube.com/watch?v=jJQoVkd5yLg) (Abhi Arya, AI Engineer, full 17 min): surfacing uncertainty and self-improving instrumentation
- 📓 [Tool design](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/05-agents/02-tool-design.ipynb) (AI Engineer Notebooks): four before-and-after pairs

## 4. 🤖 Agentic: `pytest` suite & Claude Code connection

_Prep: 10 min (≤ 10 min). Add fast in-memory `pytest` coverage and wire the local `stdio` server into Claude Code._

- 📖 [Testing FastMCP servers](https://gofastmcp.com/docs/servers/testing) (FastMCP docs, 5 min): in-memory client testing with `pytest` and `pytest-asyncio`
- 📖 [Connect Claude Code to tools with MCP](https://code.claude.com/docs/en/mcp) (Claude Code docs, 5 min): registering and verifying a local `stdio` server

If you have extra time:

- 📖 [How to use fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html) (pytest docs): database fixtures for Postgres integration tests

## 5. 🔍 Trace: raw MCP messages in MCP Inspector

_Prep: 5 min (≤ 10 min). Trace one agent-written NHTSA tool call end to end, then write up the week._

- 📖 [MCP Inspector](https://modelcontextprotocol.io/docs/2026-07-28/tools/inspector) (MCP docs, 5 min): inspect `tools/list`, `tools/call`, and raw JSON-RPC payloads
