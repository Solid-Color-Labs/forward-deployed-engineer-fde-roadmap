# Optional Track 2: Spring AI 2.1 MCP Server Comparison

**Outside the 65 core hours.** Preserved for enterprise Java FDE optionality. Per [ADR-0004](../../docs/adr/0004-all-python-flagship.md), the core NHTSA flagship is built end-to-end in Python (FastMCP, `psycopg3`, `pgvector`, Arize Phoenix) to close the 0-YOE Python gap. Use this optional track whenever you want to compare the exact same MCP architecture in Spring AI 2.1 / Spring Boot 4 or prep for Java-heavy enterprise FDE interviews.

## Prerequisites (only if building locally)

- Java 21+ (e.g. via SDKMAN) and Maven/Gradle
- Spring Initializr ([start.spring.io](https://start.spring.io/)) with Spring Boot 4.x and Spring AI 2.1.x
- The same local Postgres (`pgvector`) and Ollama containers used by the Python flagship

## FastMCP (Python flagship) vs. Spring AI 2.1 (Java optional)

| Concern | Python flagship (Weeks 5–11) | Spring AI 2.1 equivalent |
|---|---|---|
| MCP server setup | Official Python MCP SDK (`FastMCP`) | `spring-ai-starter-mcp-server-webmvc` / `webflux` |
| Tool declaration | `@mcp.tool()` + Pydantic schema | `@McpTool` / `@McpToolParam` annotations |
| Transport | Streamable HTTP / stdio | Stateless Streamable HTTP (MCP `2026-07-28` spec) |
| Data access | `psycopg3` + `pgvector` | Spring `JdbcClient` + Spring AI `PgVectorStore` |
| Observability | Arize Phoenix (OpenInference + OTel) | Spring Boot 4 OpenTelemetry starter + Spring AI `ObservationRegistry` / Custom Advisors |
| Auth & guardrails | OAuth2/bearer token middleware + Python input/output checks | Spring Security 7 + `mcp-security` (OAuth2 Resource Server + DCR) + Advisor chain (`SafeGuardAdvisor` + custom rails) |
| Integration tests | `pytest` + Postgres container | JUnit 5 + Spring Boot Testcontainers |

---

## 1. Stateless MCP server & transport choice (Spring AI 2.1)

Focus on how Spring AI 2.1 implements the stateless Streamable HTTP transport from the MCP `2026-07-28` spec and when to choose stateless vs. stateful servers.

- 🎬 [Build a Stateless MCP Server with Spring AI 2.1](https://www.youtube.com/watch?v=af0i5p_dits) (Dan Vega, 21 min, Dec 2026): watch `0:00–8:15` (why MCP dropped sessions, stateless requests, client compatibility) and `10:00–20:30` (tools + MCP Rig testing; skip the `8:17–10:02` Initializr setup)
- 📖 [Coffee orders reference repo](https://github.com/danvega/mcp-coffee-orders) (Dan Vega): companion Spring AI 2.1 stateless MCP server code
- 🎬 [Which MCP Transport Should You Pick? (Not SSE)](https://www.youtube.com/watch?v=CVXs2DMn--8) (Dan Vega, 1 min, Nov 2026): quick check on why Streamable HTTP replaced SSE
- 📖 [MCP server starter docs](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-server-boot-starter-docs.html) (Spring AI docs): read the "Server protocols" and configuration properties sections

If you have extra time:

- 📖 [Spring AI getting started](https://docs.spring.io/spring-ai/reference/getting-started.html) (Spring AI docs, 4 min)
- 📖 [Spring AI examples](https://github.com/spring-projects/spring-ai-examples) (Spring)

## 2. Tool annotations, `JdbcClient`, and Testcontainers

Compare declarative `@McpTool` annotations against Python's `@mcp.tool()`, and see how Spring Boot's `JdbcClient` + `PgVectorStore` + Testcontainers map onto the NHTSA schema.

- 📖 [MCP server annotations](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-annotations-server.html) (Spring AI docs): `@McpTool`, `@McpResource`, `@McpPrompt`
- 📖 [JdbcClient](https://docs.spring.io/spring-framework/reference/data-access/jdbc/core.html#jdbc-JdbcClient) (Spring Framework docs): named parameters and row mapping
- 📖 [PGvector store](https://docs.spring.io/spring-ai/reference/api/vectordbs/pgvector.html) (Spring AI docs, 7 min): compare against raw `psycopg3` + `pgvector` from Week 8
- 📖 [Testcontainers support](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html) (Spring Boot docs): `@ServiceConnection` for Postgres integration tests

## 3. OpenTelemetry observability & custom Advisors

Spring AI emits GenAI OpenTelemetry spans via Micrometer's `ObservationRegistry` and lets you intercept every model/tool call with Advisors.

- 📖 [Spring AI Observability](https://docs.spring.io/spring-ai/reference/observability/index.html) (Spring AI docs): read the "Chat Client", "Tool calling", and "Vector Store" sections
- 🎬 [Spring Boot 4 OpenTelemetry](https://www.youtube.com/watch?v=6_Y41z7OIv8) (Dan Vega, 23 min, Dec 2025): watch `6:30–18:00` for `spring-boot-starter-opentelemetry`, `ObservationRegistry`, and traces in Grafana (skip intro and Initializr boilerplate)
- 🎬 [Spring AI 2.0: Custom Advisors for Tool & Token Logging](https://www.youtube.com/watch?v=WNJFR-_N9bc) (Dan Vega, 32 min, Jul 2026): watch `10:00–21:30` for `AvailableToolsLoggingAdvisor` and `TokenCounterAdvisor` (skip project setup)

If you have extra time:

- 📖 [Grafana all-in-one OpenTelemetry image](https://grafana.com/docs/opentelemetry/docker-lgtm/) (Grafana docs): single container (`otel-lgtm`) that fits on 16 GB RAM
- 📖 [Spring AI observability with Langfuse](https://www.thomasvitale.com/spring-ai-observability-langfuse-arconia/) (Thomas Vitale, 11 min): reference architecture for OTLP-to-AI-observability export (note: self-hosted Langfuse is heavy for 16 GB RAM)

## 4. Spring Security MCP & layered guardrails

How Spring Security 7 and the Spring AI MCP Security project implement OAuth2 resource-server protection, metadata discovery, Dynamic Client Registration (DCR), and Advisor-chain guardrails.

- 📖 [Spring AI MCP security](https://docs.spring.io/spring-ai/reference/api/mcp/mcp-security.html) (Spring AI docs, 10 min)
- 📖 [MCP Security library](https://github.com/spring-ai-community/mcp-security) (Spring AI Community): OAuth2 authorization/resource server starters for MCP
- 🎬 [Dynamic Client Registration with Spring AI MCP Security](https://www.youtube.com/watch?v=aGSjjnvEZF4) (Coffee + Software, 10 min, Dec 2026): full watch — MCP server, client, and DCR on Spring AI 2.1
- 🎬 [New in Spring Security 7](https://www.youtube.com/watch?v=zO-bktrLju8) (Daniel Garnier, Spring I/O, 47 min, Jun 2026): watch `40:10–46:00` for the live MCP Security demo (optionally `32:30–40:10` for the OAuth2 resource-server discovery flow)
- 🎬 [Build Real Guardrails for Your Spring AI App](https://www.youtube.com/watch?v=EZ6Uh1-8Ui4) (Dan Vega, 24 min, Jul 2026): watch `7:30–22:30` — why `SafeGuardAdvisor` alone is bypassable, custom secret-leak input rail, PII masking advisor, and the logger-ordering trap

## Optional comparison exercise (1–2 hours, if you want hands-on Java proof)

Port two read-only NHTSA tools (`search_complaints_by_make_model` and `get_recall_summary`) from your Python FastMCP flagship to a stateless Spring AI 2.1 MCP server backed by the same local Postgres database via `JdbcClient`, then point Claude Code or MCP Inspector at both servers and compare:
1. Tool schema generation (`@McpTool` vs. FastMCP + Pydantic)
2. Cold-start / memory footprint alongside Ollama on 16 GB RAM
3. OAuth2 protection ergonomics (`mcp-security` vs. Python middleware)
