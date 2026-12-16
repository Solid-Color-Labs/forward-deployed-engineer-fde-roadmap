# Week 0: Python application structure & modern workflow (for a Java/Scala developer)

Tasks are in this week's [issue](../../../issues). Four 1-hour sessions pitched at a 10-YOE Java/Scala engineer with 0 YOE in Python.

You already know variables, loops, OOP, and packages — you don't need intro programming exercises. What you need before Week 1 is **building a real Python application end to end** (`uv`, `pyproject.toml`, `FastAPI`, `pydantic` v2, `httpx`, `pytest`). Sessions 1–3 follow **Corey Schafer** coding live line by line; official library docs and syntax cheat sheets live under **Reference** for lookup while coding.

## 1. 📖 Study — Java→Python delta, `uv` setup & your first working REST API

**Training budget:** 45 min (10 min Java→Python delta skim + 35 min live code-along) + 15 min IDE practice (`= 60 min`)

### Training (code-along)

- 📖 [Python for Java Programmers (Chapters 1–7)](https://python.pages.doc.ic.ac.uk/java/lessons/java/01-intro/index.html) (Imperial College, 10 min fast delta skim): quick Java→Python syntax delta (types, variables, lists/slices, dicts, loops, functions — ignore its undergrad 30–40 min chapter estimates)
- 🎬 [Python Tutorial: UV — A Faster, All-in-One Package Manager](https://www.youtube.com/watch?v=AMdG7IjgSPM&t=343s) (Corey Schafer, 27 min, Apr 2025): watch `5:43–16:30` (11 min) — live `uv init`, `uv add`, `pyproject.toml`, lockfiles, and `uv run`
- 🎬 [Python FastAPI Tutorial (Part 1): Getting Started — Web App + REST API](https://www.youtube.com/watch?v=7AMjmCTumuo) (Corey Schafer, 24 min, Jan 2026): full watch (24 min) — live code-along initializing a real Python REST API project with `uv`, writing your first routes, and running the app locally

**Hands-on code check (15 min):** Code along inside `modules/python-basics/` — initialize the project with `uv`, run your FastAPI server locally, and hit your first JSON endpoint.

### Reference (look up while coding)

- 📖 [Python tooling for Java developers](https://pydevtools.com/handbook/explanation/python-tooling-for-java-developers/) (pydevtools): Maven → `uv`, JUnit → `pytest`, Checkstyle → `ruff`
- 📖 [Working on projects](https://docs.astral.sh/uv/guides/projects/) (uv docs): `pyproject.toml` and dependency groups

## 2. 📖 Study — Data modeling & validation with `pydantic` v2

**Training budget:** 35 min live code-along + 25 min IDE practice (`= 60 min`)

### Training (code-along)

- 🎬 [Python Pydantic Tutorial: Complete Data Validation Course](https://www.youtube.com/watch?v=M81pfi64eeM) (Corey Schafer, 89 min, Oct 2025): code along `00:00–35:00` (35 min) — `BaseModel`, `Field` constraints, nested models, validation errors, `model_dump()`, and JSON serialization (replaces Java records + Bean Validation + Jackson)

**Hands-on code check (25 min):** Inside `modules/python-basics/`, rewrite one Java domain DTO you know well as a nested `pydantic` v2 `BaseModel`, parse a sample JSON payload, and trigger a `ValidationError` on a malformed field.

### Reference (look up while coding)

- 📖 [Pydantic v2 Models](https://docs.pydantic.dev/latest/concepts/models/) (Pydantic docs): `BaseModel`, `model_validate`, `model_dump`
- 📖 [Type hints cheat sheet](https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html) (mypy docs)

### If you have extra time

- 🎬 [Python Pydantic Tutorial: Complete Data Validation Course](https://www.youtube.com/watch?v=M81pfi64eeM&t=2100s) (Corey Schafer, 89 min): continue `35:00–89:25` for custom `@field_validator`, `@model_validator`, and computed fields
- 🎬 [Better Python Code: Ditch the Dictionaries](https://www.youtube.com/watch?v=lM7zWJRrRtg) (ArjanCodes, 21 min, Jul 2026): watch `0:00–17:52` (18 min) — refactoring untyped dicts into typed structures

## 3. 📖 Study — Pydantic API schemas & testing with `pytest` + `httpx`

**Training budget:** 44 min live code-along + 16 min IDE practice (`= 60 min`)

### Training (code-along)

- 🎬 [Python FastAPI Tutorial (Part 4): Pydantic Schemas — Request and Response Validation](https://www.youtube.com/watch?v=9GHxnttXxrA) (Corey Schafer, 24 min, Jan 2026): code along `00:00–19:00` (19 min) — wiring `pydantic` v2 request and response schemas into your FastAPI endpoints
- 🎬 [Python FastAPI Tutorial (Part 17): Testing the API — Pytest, Fixtures & Mocking](https://www.youtube.com/watch?v=SO7m7nod0ts) (Corey Schafer, 82 min, Apr 2026): code along `00:00–25:00` (25 min) — `uv` dev dependencies, `pytest`, `conftest.py` shared fixtures, `httpx` / `TestClient`, and testing endpoints cleanly

**Hands-on code check (16 min):** Inside `modules/python-basics/`, wire one Pydantic request/response model into your FastAPI route, add `tests/conftest.py` with a shared fixture, and write 2 passing `pytest` tests (`@pytest.mark.parametrize` and `pytest.raises` / `TestClient`).

### Reference (look up while coding)

- 📖 [HTTPX QuickStart](https://www.python-httpx.org/quickstart/) (HTTPX docs): `httpx.get`, `httpx.Client`, timeouts, `raise_for_status()`
- 📖 [Get started with pytest](https://docs.pytest.org/en/stable/getting-started.html) (pytest docs)
- 📖 [Chapters 9–10: modules and files](https://python.pages.doc.ic.ac.uk/java/lessons/java/09-modules/index.html) (Imperial College): `with open(...)` and module imports lookup
- 📖 [Errors and exceptions](https://docs.python.org/3/tutorial/errors.html) (Python docs): `try` / `except` / `raise`
- 📖 [csv](https://docs.python.org/3/library/csv.html) (Python docs): `csv.DictReader`

### If you have extra time

- 🎬 [Anatomy of a Scalable Python Project (FastAPI)](https://www.youtube.com/watch?v=Af6Zr0tNNdE&t=38s) (ArjanCodes, 21 min, Oct 2025): watch `0:38–20:42` (20 min) — once you've coded a small FastAPI app above, this walkthrough shows how to layer a larger production app (`api/`, `services/`, `models/`, `core/config`) like Spring Boot
- 🎬 [Python FastAPI Tutorial (Part 17): Testing the API](https://www.youtube.com/watch?v=SO7m7nod0ts&t=1500s) (Corey Schafer, 82 min): continue `25:00–82:25` for mocking external services and database test isolation
- 🎬 [Python FastAPI Tutorial (Part 3): Path Parameters — Validation and Error Handling](https://www.youtube.com/watch?v=WRjXIA5pMtk) (Corey Schafer, 37 min, Jan 2026)

## 4. ✋ Hand — Build one real tested Python application

**Prep:** `0 min` (rely on Sessions 1–3; use the Reference links below only while coding) · **Build:** `60 min`

In `modules/python-basics/`, build a small, cohesive, tested Python application (mini FastAPI service or CLI) from scratch with no AI generation:

1. Ingest a 10-row messy CSV (`csv.DictReader`) or JSON payload (`httpx` / FastAPI `POST`) containing at least one bad row.
2. Validate every record with a `pydantic` v2 `BaseModel`, quarantining invalid rows with structured error reasons instead of crashing.
3. Aggregate totals per category and write clean JSON output via `pathlib` / `json` (or return it from a typed FastAPI response model).
4. Write a `pytest` suite (`tests/conftest.py` + `@pytest.mark.parametrize` + `pytest.raises` / `TestClient`) covering normal input, the quarantined bad row, and an empty input.

### Reference (look up while coding)

- 📖 [pathlib](https://docs.python.org/3/library/pathlib.html) (Python docs) · [json](https://docs.python.org/3/library/json.html) (Python docs) · [Pydantic ValidationError](https://docs.pydantic.dev/latest/errors/errors/) (Pydantic docs)

### If you have extra time

- ⌨️ [Optional Track: Weekly 30-min Python LeetCode drills](optional/leetcode-python.md)
