# Topics

Every topic on [roadmap.sh's FDE roadmap](https://roadmap.sh/forward-deployed-engineer) (all 94 topic and subtopic nodes), audited against my 10-YOE Engineer IV baseline and mapped to the All-Python 65-hour roadmap.

| Verdict | Meaning | Topics |
|---|---|---|
| Learn | Genuine FDE gap, studied and practised in the 65 hours | 38 |
| Refresh | Known at senior level; adapted to FDE context or optional track | 9 |
| Skip | Shipped in production already, or not needed for this plan | 44 |
| Later | Worth learning after these 90 days (cloud-provider / IaC gaps) | 3 |

## The role

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Introduction | Learn | 1 | FDE role overview via one concise talk before customer discovery |
| Roles & Responsibilities | Learn | 1 | How FDE differs from internal Tech Lead (external scoping, speed to value, handover) |
| The Delta | Skip |  | Palantir history; background context only |
| FDE Tiers | Skip |  | Career-ladder taxonomy, nothing to practise |
| From X to FDE | Skip |  | This repo is my Engineer IV to FDE transition plan |
| Embedded Engineering | Learn | 1, 10, 12 | External customer-embedded workflow practised through the customer conversations |
| Productized Consulting | Skip |  | A business model, not a technical skill for this plan |

## Customer and business

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Discovery & Scoping | Learn | 1, 2 | External FDE customer discovery (vs internal PI planning), then a one-page brief |
| Requirements Gathering | Learn | 1, 2 | Surface undocumented customer workflows and data quirks during discovery calls |
| Technical Scoping & Sequencing | Learn | 2, 10 | Set a tight FDE boundary, then re-scope when the customer changes their mind |
| Tradeoffs: Scope, Speed, Quality | Learn | 10 | Offer sized options when requirements shift mid-engagement |
| Stakeholder Management | Refresh | 10 | Internal PI/stakeholder leadership is known; adapt to external sponsor vs daily users |
| Communication | Refresh | 1, 10, 12 | Tech Lead communication is strong; practise external FDE calls and executive readout |
| Business Acumen | Learn | 2 | Tie technical scope to a customer's budget and measurable outcome |
| ROI & AI Impact | Learn | 2, 12 | Define a baseline metric up front, then report measured impact at handover |
| Time-to-Value | Learn | 2 | Ship the smallest valuable vertical slice fast |
| Executive Reporting | Learn | 12 | Final customer readout with eval scores, risks, and next steps |
| UAT | Learn | 12 | Structured customer acceptance and sign-off checklist |
| Product Feedback Loop | Learn | 9, 10 | Eval scores and customer feedback drive retrieval and scope changes |
| Enterprise Workflow | Skip |  | Known from 10+ years in enterprise financial services |
| Technical Writing | Refresh | 12 | Customer handover runbook and operational docs |

## AI engineering

| Topic | Verdict | Week | Note |
|---|---|---|---|
| AI Engineering Skills | Learn | 1–12 | Core thread of the entire 65-hour All-Python plan |
| LLM Fundamentals | Skip |  | Known (Anthropic Claude 101 cert and production AI tooling) |
| Prompt Engineering | Skip |  | Known (23 custom Copilot skills, 6 custom agents) |
| Context Engineering | Learn | 9 | Control what enters the context window via retrieval, ranking, and truncation |
| RAGs | Learn | 8, 9 | 0-YOE gap: embeddings and chunking first, then hybrid search and retrieval evals |
| Vector DBs | Learn | 8 | `pgvector` indexing, HNSW/IVFFlat trade-offs, and query plans |
| Choosing your Model Provider | Learn | 4 | Benchmark local Ollama models and quantization trade-offs backed by eval numbers |
| Prompt Management | Learn | 7 | Versioned prompts in git, regression-tested by the deterministic eval pipeline |

## Agents

| Topic | Verdict | Week | Note |
|---|---|---|---|
| AI Agents | Learn | 4 | Hand-built Python tool-calling agent loop from scratch (no framework) |
| Agent Architectures | Learn | 4 | Workflows vs agents, and when a plain script beats an agent loop |
| Tools & Functions | Learn | 4, 6 | Tool schemas, read-only boundaries, and error contracts decide agent reliability |
| Memory & State Management | Learn | 4 | Study session reading; understand session/state patterns even though flagship stays stateless |
| MCP | Learn | 6, 7, 10 | Used Atlassian MCP, but 0 YOE authoring a Python FastMCP server from scratch |
| Multi-Agents | Learn | 4 | Study session reading: coordination overhead and when multi-agent is worth the cost |

## Production AI

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Observability | Learn | 7 | K8s distributed tracing is known; 0 YOE in LLM/RAG/MCP tracing with Arize Phoenix & OpenInference |
| Building Eval Pipelines | Learn | 2, 3, 7, 9 | Core 0-YOE gap: golden sets, deterministic eval harness, regression tracking, retrieval evals |
| Debugging Agent Logic | Learn | 7 | Inspect tool-call traces in Arize Phoenix to pinpoint the first wrong step |
| Inference Optimization | Learn | 4 | Local Ollama quantization, context limits, and latency/memory profiling on 16 GB RAM |
| MLOps | Learn | 7 | LLM-ops slice only: versioned datasets, evals, traces, and reproducible local runs |
| Day 2 Operations | Learn | 11, 12 | Failure modes, audit logs, and customer handover runbook |

## Security and governance

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Security | Learn | 10, 11 | Agent tool boundaries, prompt injection defense, and red-teaming |
| AI Governance | Learn | 12 | One-page AI risk record (NIST AI RMF) for customer handover |
| Data Privacy & Compliance | Learn | 11 | PII redaction and what audit logs must exclude |
| Authentication | Refresh | 10 | Enterprise OAuth/auth is known; apply OAuth/token boundaries to an MCP server |
| API Security | Refresh | 10 | Enterprise API security is known; enforce read-only MCP tool permissions with tests |
| DevSecOps | Skip |  | Enterprise CI/CD security practices known; out of scope for a single local service |

## Integration

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Integration Engineering | Learn | 5, 6 | Ingest public NHTSA data (`psycopg3`) and expose it cleanly via FastMCP |
| Last-Mile Integration | Learn | 12 | Fresh-clone setup, customer handover, and making it work outside my laptop |
| Working with Legacy Systems | Skip |  | Known from 10+ years of enterprise Java/Spring Boot and cloud migrations |

## Languages

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Learn a Programming Language | Learn | 0–12 | Python — primary language for the entire All-Python flagship |
| Python | Learn | 0–12 | 0 YOE professionally; Week 0 crash course (`uv`, `pydantic`, `httpx`, `pytest`), then used every week |
| Java / Scala | Skip | Optional | 10+ YOE in production (Java 25, Spring Boot, Scala/Spark); Spring AI 2.1 MCP comparison lives in `lessons/optional/spring-ai-mcp.md` |
| JavaScript / TypeScript | Skip |  | Known from production web work |
| JavaScript | Skip |  | Known |
| Go | Skip |  | Not needed for this plan |
| Rust | Skip |  | Not needed for this plan |
| C++ | Skip |  | Not needed for this plan |
| Data Structures & Algorithms | Refresh | Optional | Weekly 30-min optional Python LeetCode drills (`lessons/optional/leetcode-python.md`) and optional senior backend system design checklist (`lessons/optional/backend-system-design.md`) |

## Frontend and backend

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Frontend | Skip |  | Known (React/JS/HTML/CSS) |
| HTML | Skip |  | Known |
| CSS | Skip |  | Known |
| React | Skip |  | Known |
| Backend | Skip | Optional | 10+ YOE backend microservices; generic senior backend system design lives in `lessons/optional/backend-system-design.md` while core Design sessions focus on FDE/AI architecture |
| Node.js | Skip |  | Known |
| APIs Design | Skip |  | Known (Spring MVC/WebFlux production APIs) |
| GraphQL | Skip |  | Not needed for this plan |
| SQL | Skip |  | 10+ YOE production SQL; used in Weeks 1–9 without dedicated study hours |
| PostgreSQL | Refresh | 1, 5, 8 | Skip CRUD basics; focus only on `pgvector`, indexing, and `EXPLAIN` query plans |
| NoSQL Databases | Skip |  | Known; Redis and NoSQL ops cut from the 65 core hours |

## Data engineering

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Data Engineering | Skip |  | Known (Azure Databricks, ADLS, enterprise ETL) |
| Data Modeling | Skip |  | Known |
| Data Pipelines | Skip |  | Known (Spring Batch, Kafka, Spark) |
| Data Warehouses | Skip |  | Known (Azure Databricks / ADLS) |
| Spark | Skip |  | Known in production (Spark/Scala) |
| Airflow | Skip |  | Not needed for this plan |

## Cloud and operations

| Topic | Verdict | Week | Note |
|---|---|---|---|
| DevOps Skills | Skip |  | Known from enterprise Kubernetes microservices and CI/CD |
| Containers | Skip |  | Known in production |
| Docker | Skip |  | Known in production; used for local Postgres + `pgvector` Compose setup |
| Linux | Skip |  | Known |
| Git & GitHub | Skip |  | Known |
| Cloud Platforms | Refresh |  | Production Azure experience (Databricks/ADLS); AWS and GCP deferred to Later |
| AWS | Later |  | Cloud-provider gap outside current Azure stack; after the 90 days |
| Azure | Skip |  | Production experience (Azure Databricks & ADLS enterprise cloud migration) |
| GCP | Later |  | Cloud-provider gap outside current Azure stack; after the 90 days |
| Kubernetes | Skip |  | Production experience (Kubernetes microservices with custom metrics & distributed tracing) |
| Terraform | Later |  | IaC gap to pick up after the 90 days alongside AWS/GCP |

## Coding tools

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Claude Code | Refresh | 1–12 | Strong Copilot agentic workflow (23 skills, 6 agents); used in every Agentic session |
| Vibe Coding | Skip |  | The plan is the opposite: specs, evals, and line-by-line review |
| Codex | Skip |  | One coding agent used well is enough |
| Gemini | Skip |  | Same |
| Grok Build | Skip |  | Same |
| OpenClaw | Skip |  | Same |
| OpenCode | Skip |  | Same |
