# Week 10: The customer changes their mind, add auth & tool boundaries

Tasks are in this week's [issue](../../../issues). Every session fits strictly inside 1 hour: required prep is ≤ 10 minutes (leaving 50+ minutes to negotiate, build, design, or trace), and deep dives live under "If you have extra time".

## 1. 💬 Customer: scope-change negotiation

- 📖 [Decide when to stop](https://basecamp.com/shapeup/3.5-chapter-14) (Shape Up, chapter 14, 8 min): cutting scope without cutting quality when requirements shift mid-engagement

If you have extra time:

- 📖 [Stakeholder map template](https://github.com/priyankavergadia/fde-cookbook/blob/main/03-soft-skills/templates/stakeholder-map.md) (The FDE Cookbook)

## 2. ✋ Hand: resilient Python HTTP retries and backoff

- 📖 [Timeouts, retries and backoff with jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/) (AWS Builders' Library, 10 min): why retries need bounded timeouts, exponential backoff, and jitter

If you have extra time:

- 📖 [Timeouts in httpx](https://www.python-httpx.org/advanced/timeouts/) (HTTPX docs): connect, read, write, and pool timeout configuration in Python
- 📖 [Tenacity](https://tenacity.readthedocs.io/en/latest/) (Tenacity docs): declarative retry/backoff/jitter library for Python

## 3. ✏️ Design: agent tool boundaries, auth & prompt-injection defense

Prep: 9 min. Spend 36 minutes designing on paper with no AI, then 15 minutes writing one page: the choices, the trade-offs, and what breaks first.

- 📖 [Design patterns for securing LLM agents](https://simonwillison.net/2025/Jun/13/prompt-injection-design-patterns/) (Simon Willison, 9 min): architectural patterns that contain prompt injection without relying on model obedience

If you have extra time:

- 📖 [OWASP Top 10 for Agentic Applications (2026)](https://genai.owasp.org/resource/owasp-top-10-for-agentic-applications-for-2026/) (OWASP): ASI01–ASI10 risk taxonomy for autonomous tool-using agents

## 4. 🤖 Agentic: Python MCP authorization & OAuth

- 📖 [Token verification](https://gofastmcp.com/docs/servers/auth/token-verification) (FastMCP docs, 5 min): wiring `TokenVerifier` to validate bearer tokens on a Python MCP resource server
- 📖 [Authorization](https://gofastmcp.com/docs/servers/authorization) (FastMCP docs, 5 min): enforcing component-level scopes and read-only tool permissions with `require_scopes` and `AuthContext`

If you have extra time:

- 📖 [Understanding authorization in MCP](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/authorization) (MCP docs, 27 min): OAuth 2.1, PKCE, and RFC 9728 Protected Resource Metadata end to end
- 📖 [MCP Python SDK simple-auth example](https://github.com/modelcontextprotocol/python-sdk/tree/main/examples/servers/simple-auth) (Model Context Protocol): reference Python implementation of `TokenVerifier` and `AuthSettings`
- 📖 [Authentication overview](https://gofastmcp.com/docs/servers/auth/authentication) (FastMCP docs): remote OAuth providers and OAuth proxy patterns

## 5. 🔍 Trace: authenticated & unauthorized MCP tool calls

Nothing new to study (0 min). Use the full hour to trace one authorized tool call and one rejected/unscoped tool call end to end through your Python MCP server, then write up the week.

If you have extra time:

- 📖 [OWASP API Security Top 10](https://api-security.owasp.org/editions/2023/en/0x11-t10/) (OWASP)
