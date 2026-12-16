# Week 5: Start the flagship

Tasks are in this week's [issue](../../../issues). Every session fits inside one hour — start with the required prep (≤ 10 minutes) and leave deep dives for extra time.

## 1. ✋ Hand: NHTSA API client (`httpx`)

_Prep: 8 min (≤ 10 min). Write the fetch client from scratch with no AI generation or autocomplete._

- 📖 [HTTPX QuickStart](https://www.python-httpx.org/quickstart/) (HTTPX docs, 8 min): read "Timeouts" and "Exceptions" — like Spring's `RestClient`

## 2. ✋ Hand: Postgres schema & `psycopg3 COPY` bulk loader

_Prep: 8 min (≤ 10 min). Write the schema and `COPY` loader from scratch._

- 📖 [COPY](https://www.psycopg.org/psycopg3/docs/basic/copy.html) (psycopg3 docs, 8 min): fast bulk loading into Postgres with `copy()`

## 3. 🤖 Agentic: flagship repo scaffold & local Postgres

_Prep: 6 min (≤ 10 min). Write the spec for the standalone Python flagship repo (`uv` + Postgres/`pgvector` Compose), let the agent build, and review every line._

- 📖 [Working on projects](https://docs.astral.sh/uv/guides/projects/) (uv docs, 6 min): `pyproject.toml`, `uv.lock`, and package layout

If you have extra time:

- 📖 [Official Python MCP SDK](https://github.com/modelcontextprotocol/python-sdk) (MCP GitHub): skim repo layout and `uv add "mcp[cli]"`

## 4. 🤖 Agentic: full NHTSA complaints & recalls pipeline

_Prep: 8 min (≤ 10 min). Load NHTSA complaints and recalls via `psycopg3 COPY` and check key query plans._

- 📖 [Using `EXPLAIN`](https://www.postgresql.org/docs/current/using-explain.html) (PostgreSQL docs, 8 min): read "EXPLAIN Basics" to verify indexes on make, model, year, and component

If you have extra time:

- 📖 [Passing parameters to SQL queries](https://www.psycopg.org/psycopg3/docs/basic/params.html) (psycopg3 docs, 6 min): server-side binding and safe SQL composition

## 5. 🔍 Trace: end-to-end NHTSA ingestion

_Prep: 0 min. Use the full hour._

Nothing new to study. Trace one NHTSA vehicle fetch → normalization → `psycopg3 COPY` load → `EXPLAIN` query plan end to end, then write up the week.
