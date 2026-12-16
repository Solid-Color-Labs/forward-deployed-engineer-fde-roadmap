# Week 10: The customer changes their mind, add auth & tool boundaries

Tasks are in this week's [issue](../../../issues). Every session fits strictly inside 1 hour: required prep is ≤ 10 minutes (leaving 50+ minutes to negotiate, build, design, or trace), official library/spec docs live under **Reference (look up while coding)**, and deep dives live under **If you have extra time**.

## 1. 💬 Customer — Scope-change negotiation

**Prep:** `8 min` · **Negotiation & re-scoping:** `52 min`

- 📖 [Decide when to stop](https://basecamp.com/shapeup/3.5-chapter-14) (Shape Up, chapter 14, 8 min): cutting scope without cutting quality when requirements shift mid-engagement

### If you have extra time

- 📖 [Stakeholder map template](https://github.com/priyankavergadia/fde-cookbook/blob/main/03-soft-skills/templates/stakeholder-map.md) (The FDE Cookbook)

## 2. ✋ Hand — Resilient Python HTTP retries and backoff

**Prep:** `10 min` · **Build:** `50 min`

### Training (code-along)

- 🎬 [Master Flaky Systems With Retries in Python (avoid self-DDoS)](https://www.youtube.com/watch?v=BxikFuvaT1Y) (Hynek Schlawack, 17 min, Dec 2024): watch `00:00–10:15` (10 min) — live Python walkthrough showing why naive retries cause thundering herds, combining bounded `httpx` timeouts with exponential backoff and jitter, and wiring clean retry decorators

### Reference (look up while coding)

- 📖 [Timeouts in httpx](https://www.python-httpx.org/advanced/timeouts/) (HTTPX docs): connect, read, write, and pool timeout configuration in Python
- 📖 [Tenacity](https://tenacity.readthedocs.io/en/latest/) (Tenacity docs): declarative `@retry`, `wait_exponential_jitter`, and `stop_after_attempt` reference
- 📖 [Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) (AWS Builders' Library): full-jitter math and retry-budget reference

### If you have extra time

- 🎬 [Master Flaky Systems With Retries in Python (avoid self-DDoS)](https://www.youtube.com/watch?v=BxikFuvaT1Y&t=615s) (Hynek Schlawack, 17 min): continue `10:15–16:40` (6 min) for `pytest` testing mode (disabling backoff sleeps in unit tests) and retry metrics
- 📓 [Reliability and fallbacks](https://github.com/calmrocks/ai-engineer-notebooks/blob/main/08-operations/02-reliability-and-fallbacks.ipynb) (AI Engineer Notebooks): run locally with Ollama (`qwen3.5:4b`) to test graceful degradation patterns

## 3. ✏️ Design — Agent tool boundaries, auth & prompt-injection defense

**Prep:** `9 min` · **Design on paper (no AI):** `36 min` · **One-page write-up:** `15 min` (`= 60 min`)

### Training (code-along)

- 📖 [Design patterns for securing LLM agents](https://simonwillison.net/2025/Jun/13/prompt-injection-design-patterns/) (Simon Willison, 9 min): six concrete architectural patterns (Plan-Then-Execute, Dual LLM, Action-Selector, Context-Minimization) that contain prompt injection without relying on model obedience

### Reference (look up while coding)

- 📖 [OWASP Top 10 for Agentic Applications (2026)](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) (OWASP): ASI01–ASI10 risk taxonomy to check your one-page design against

## 4. 📖 Study & 🤖 Agentic — Python MCP authorization & OAuth

**Training budget:** 30 min (20 min OAuth walkthrough + 10 min runnable `simple-auth` code) + 30 min hands-on wiring & tests (`= 60 min`)

### Training (code-along)

- 🎬 [MCP Gets OAuth: Understanding the New Authorization Specification](https://www.youtube.com/watch?v=EXxIeOfJsqA) (Microsoft Developer, 33 min, Jul 2025): watch `00:00–20:00` (20 min) — Aaron Parecki (OAuth 2.1 spec author) and Dan Delimarsky walking through the MCP authorization flow end to end
- ⌨️ [MCP Python SDK `simple-auth` example](https://github.com/modelcontextprotocol/python-sdk/tree/main/examples/servers/simple-auth) (Model Context Protocol, 10 min code walkthrough): clone and run `mcp_simple_auth/` (`token_verifier.py` and `server.py`) to see a working Python MCP resource server wired with `TokenVerifier`, `AuthSettings`, and scope checks

**Hands-on code check (30 min):** Adapt `TokenVerifier` and `require_scopes` into your Python flagship with Claude Code, review every line, and run `pytest` tests verifying both an authorized caller and a rejected/unscoped caller.

### Reference (look up while coding)

- 📖 [Token verification](https://gofastmcp.com/docs/servers/auth/token-verification) (FastMCP docs): `TokenVerifier` API and bearer-token validation syntax
- 📖 [Authorization](https://gofastmcp.com/docs/servers/authorization) (FastMCP docs): enforcing component-level scopes and read-only tool permissions with `require_scopes` and `AuthContext`
- 📖 [Authentication overview](https://gofastmcp.com/docs/servers/auth/authentication) (FastMCP docs): remote OAuth providers and OAuth proxy patterns
- 📖 [Understanding authorization in MCP](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/authorization) (MCP docs): OAuth 2.1, PKCE, and RFC 9728 Protected Resource Metadata spec reference

### If you have extra time

- 🎬 [MCP Gets OAuth: Understanding the New Authorization Specification](https://www.youtube.com/watch?v=EXxIeOfJsqA&t=1200s) (Microsoft Developer, 33 min, Jul 2025): finish `20:00–32:55` (13 min) on dynamic client registration and enterprise IdPs

## 5. 🔍 Trace — Authenticated & unauthorized MCP tool calls

**Prep:** `0 min` · **Trace & write-up:** `60 min`

Nothing new to study. Use the full hour to trace one authorized tool call and one rejected/unscoped tool call end to end through your Python MCP server, then write up the week.

### Reference (look up while coding)

- 📖 [OWASP API Security Top 10](https://api-security.owasp.org/editions/2023/en/0x11-t10/) (OWASP): broken object- and function-level authorization checklist while tracing rejected calls
