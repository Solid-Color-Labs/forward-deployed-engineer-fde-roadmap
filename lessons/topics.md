# Topics

Every topic on [roadmap.sh's FDE roadmap](https://roadmap.sh/forward-deployed-engineer), and what I'm doing about it.

| Verdict | Meaning | Topics |
|---|---|---|
| Learn | New, or worth learning properly | 45 |
| Refresh | Known, gets practice along the way | 10 |
| Skip | Known already, or not needed for this plan | 34 |
| Later | Worth it, but after these 90 days | 8 |

## The role

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Introduction | Learn | 1 | One good talk instead of the articles |
| Roles & Responsibilities | Learn | 1 | Same talk |
| The Delta | Skip |  | Palantir history |
| FDE Tiers | Skip |  | Useful to know, nothing to practise |
| From X to FDE | Skip |  | This repo is my version |
| Embedded Engineering | Learn | 1, 10, 12 | Practised through the customer conversations |
| Productized Consulting | Skip |  | A business model, not a skill for this plan |

## Customer and business

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Discovery & Scoping | Learn | 1, 2 | Customer conversation, then a one-page brief |
| Requirements Gathering | Learn | 1, 2 | Same work |
| Technical Scoping & Sequencing | Learn | 2, 10 | Set a boundary, then defend it |
| Tradeoffs: Scope, Speed, Quality | Learn | 10 | The customer changes their mind |
| Stakeholder Management | Learn | 10 | Stakeholder map |
| Communication | Learn | 1, 10, 12 | Customer conversations and a recorded talk |
| Presenting Options | Learn | 10 | Offer two sizes of the change |
| Business Acumen | Learn | 2 | Whose budget does this help? |
| ROI & AI Impact | Learn | 2, 12 | Pick a number, then report it |
| Time-to-Value | Learn | 2 | The smallest first version |
| Executive Reporting | Learn | 12 | The readout |
| UAT | Learn | 12 | The customer signs off |
| Product Feedback Loop | Learn | 9, 10 | Scores and customer feedback change the plan |
| Enterprise Workflow | Skip |  | Mostly vendor articles |
| Technical Writing | Refresh | 12 | Runbook |

## AI engineering

| Topic | Verdict | Week | Note |
|---|---|---|---|
| AI Engineering Skills | Learn | 1–13 | The whole plan |
| LLM Fundamentals | Skip |  | Known |
| Prompt Engineering | Skip |  | Known |
| Context Engineering | Learn | 9 | What the model sees, and what to leave out |
| RAGs | Learn | 8, 9 | Two weeks: build it, then measure it |
| Vector DBs | Learn | 8 | pgvector |
| Choosing your Model Provider | Learn | 4 | A choice backed by numbers |
| Prompt Management | Learn | 7 | Prompts in git, tested by the eval pipeline |

## Agents

| Topic | Verdict | Week | Note |
|---|---|---|---|
| AI Agents | Learn | 4 | Write the loop by hand |
| Agent Architectures | Learn | 4 | And when a plain script is better |
| Tools & Functions | Learn | 4, 6 | Tool design decides how well the agent works |
| Memory & State Management | Learn | 4 | Reading only; the flagship doesn't need it |
| MCP | Learn | 5–7, 10 | The core of the flagship |
| Multi-Agents | Learn | 4 | Reading only: when it's worth the cost |

## Production AI

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Observability | Learn | 7 | Traces for model and tool calls |
| Building Eval Pipelines | Learn | 2, 3, 7, 9 | The main thread of the plan |
| Debugging Agent Logic | Learn | 7 | Find the first wrong step |
| Inference Optimization | Learn | 4 | Measured on a laptop |
| MLOps | Learn | 7 | Only the LLM side: evals, traces, versions |
| Managed ML Services | Later |  | Needs a paid cloud account |
| Day 2 Operations | Learn | 11, 12 | Failure notes and runbook |

## Security and governance

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Security | Learn | 11 | Prompt injection first |
| AI Governance | Learn | 12 | A one-page risk record |
| Data Privacy & Compliance | Learn | 11 | What the audit log must leave out |
| Authentication | Learn | 10 | OAuth for MCP |
| API Security | Learn | 10 | Permission checks with tests |
| DevSecOps | Later |  | Not needed for one small service |

## Integration

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Integration Engineering | Learn | 5, 6 | A public API and Claude Code |
| Last-Mile Integration | Learn | 12 | A fresh clone works for someone else |
| System of Record | Learn | 5 | NHTSA owns the data; mine is a copy that goes stale |
| Working with Legacy Systems | Skip |  | Known from enterprise Java |

## Languages

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Learn a Programming Language | Learn | 0–13 | Python |
| Python | Learn | 0–13 | Basics first, then by hand most weeks |
| Java / Scala | Refresh | 1–13 | By hand, so it stays sharp |
| JavaScript / TypeScript | Skip |  | Known |
| JavaScript | Skip |  | Known |
| Go | Skip |  | Not needed |
| Rust | Skip |  | Not needed |
| C++ | Skip |  | Not needed |
| Data Structures & Algorithms | Refresh | 2 and weekly | Optional weekly problem |

## Frontend and backend

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Frontend | Skip |  | Known |
| HTML | Skip |  | Known |
| CSS | Skip |  | Known |
| React | Skip |  | Known |
| Backend | Refresh | 3, 6, 12 | Through system design |
| Node.js | Skip |  | Known |
| APIs Design | Skip |  | Known |
| GraphQL | Skip |  | Known |
| SQL | Refresh | 2, 6–9 | Used, not studied |
| PostgreSQL | Refresh | 1–12 | New parts only: pgvector, query plans, isolation |
| NoSQL Databases | Refresh | 4 | Running Redis, not just using it |

## Data engineering

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Data Engineering | Skip |  | Known |
| Data Modeling | Skip |  | Known |
| Data Pipelines | Skip |  | Known |
| Data Warehouses | Skip |  | Known |
| Spark | Skip |  | Known |
| Airflow | Skip |  | Not needed for this plan |

## Cloud and operations

| Topic | Verdict | Week | Note |
|---|---|---|---|
| DevOps Skills | Refresh | 4, 12 | Redis and the runbook |
| Containers | Refresh | 4 | Used every week |
| Docker | Refresh | 4 | My own Compose file |
| Linux | Skip |  | Known |
| Git & GitHub | Skip |  | Known |
| Cloud Platforms | Later |  | First choice for the next 90 days |
| AWS | Later |  | Same |
| Azure | Later |  | Same |
| GCP | Later |  | Same |
| Kubernetes | Later |  | Same |
| Terraform | Later |  | Same |

## Coding tools

| Topic | Verdict | Week | Note |
|---|---|---|---|
| Claude Code | Learn | 1 | Used in every agentic session |
| Vibe Coding | Skip |  | The plan is the opposite: specs and review |
| Codex | Skip |  | One tool used well is enough |
| Gemini | Skip |  | Same |
| Grok Build | Skip |  | Same |
| OpenClaw | Skip |  | Same |
| OpenCode | Skip |  | Same |
