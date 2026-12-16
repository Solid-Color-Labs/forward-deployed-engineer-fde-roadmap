# Week 5: Start the flagship

Tasks are in this week's [issue](../../../issues). Every session fits inside one hour — rely on your Week 0–4 Python/Postgres skills and use the **Reference** links only for lookup while coding (`0 min` required prep, leaving the full hour to build or trace). Everything runs locally in Python (`uv`, `httpx`, `psycopg3`, Postgres/`pgvector` per [ADR-0004](../docs/adr/0004-all-python-flagship.md)).

## 1. ✋ Hand — NHTSA API client (`httpx`)

**Prep:** `0 min` (rely on Week 0 `httpx` + `pydantic` v2 skills; look up the Reference docs below while coding) · **Build:** `60 min`

Write the NHTSA fetch client from scratch with no AI generation or autocomplete: explicit timeouts, status checks (`raise_for_status()`), typed exception handling, and `pydantic` v2 validation for fetched complaint/recall records.

### Reference (look up while coding)

- 📖 [HTTPX QuickStart](https://www.python-httpx.org/quickstart/) (HTTPX docs): `httpx.Client`, "Timeouts", and "Exceptions" — like Spring's `RestClient`
- 📖 [Pydantic v2 Models](https://docs.pydantic.dev/latest/concepts/models/) (Pydantic docs): `model_validate` for external API payloads

## 2. ✋ Hand — Postgres schema & `psycopg3 COPY` bulk loader

**Prep:** `8 min` (walk through the `psycopg3` streaming `COPY` pattern before coding) · **Build:** `52 min`

### Training (code-along)

- 📖 [Building Python Apps With PostgreSQL and Psycopg3](https://www.tigerdata.com/learn/building-python-apps-with-postgresql-and-psycopg3) (TigerData, 8 min code walkthrough): review the `with cur.copy(...)` batch ingestion section before coding your NHTSA loader

Write the NHTSA Postgres schema (`complaints`, `recalls`, indexes on `make`, `model`, `model_year`, `component`) and the `psycopg3 COPY` bulk loader from scratch with no AI generation or autocomplete.

### Reference (look up while coding)

- 📖 [COPY](https://www.psycopg.org/psycopg3/docs/basic/copy.html) (psycopg3 docs): fast bulk loading into Postgres with `copy()`
- 📖 [Passing parameters to SQL queries](https://www.psycopg.org/psycopg3/docs/basic/params.html) (psycopg3 docs): server-side binding and safe SQL composition

## 3. 🤖 Agentic — Flagship repo scaffold & local Postgres

**Prep:** `0 min` (rely on Week 0 `uv` project layout; look up Reference links while reviewing) · **Build:** `60 min`

Write the spec for the standalone Python flagship repo (`uv` + Postgres/`pgvector` Docker Compose), let the agent build the scaffold, and review every line.

### Reference (look up while coding)

- 📖 [Working on projects](https://docs.astral.sh/uv/guides/projects/) (uv docs): `pyproject.toml`, `uv.lock`, and package layout

### If you have extra time

- ⌨️ [Official Python MCP SDK](https://github.com/modelcontextprotocol/python-sdk) (MCP GitHub): skim repo layout and `uv add "mcp[cli]"` ahead of Week 6

## 4. 🤖 Agentic — Full NHTSA complaints & recalls pipeline

**Prep:** `0 min` (look up `EXPLAIN` syntax while verifying query plans) · **Build:** `60 min`

Spec and run the full NHTSA complaints and recalls ingestion pipeline via `psycopg3 COPY`, then run `EXPLAIN` on your core lookup queries to verify indexes on `make`, `model`, `model_year`, and `component`.

### Reference (look up while coding)

- 📖 [Using `EXPLAIN`](https://www.postgresql.org/docs/current/using-explain.html) (PostgreSQL docs): "EXPLAIN Basics" to verify index scans vs. sequential scans
- 📖 [Passing parameters to SQL queries](https://www.psycopg.org/psycopg3/docs/basic/params.html) (psycopg3 docs): safe parameterized queries

## 5. 🔍 Trace — End-to-end NHTSA ingestion

**Prep:** `0 min` · **Trace:** `60 min`

Nothing new to study. Trace one NHTSA vehicle fetch → `pydantic` normalization → `psycopg3 COPY` load → `EXPLAIN` query plan end to end, slowly enough to explain every step, then write up the week.

### Reference (look up while coding)

- 📖 [Using `EXPLAIN`](https://www.postgresql.org/docs/current/using-explain.html) (PostgreSQL docs) · [COPY](https://www.psycopg.org/psycopg3/docs/basic/copy.html) (psycopg3 docs)
