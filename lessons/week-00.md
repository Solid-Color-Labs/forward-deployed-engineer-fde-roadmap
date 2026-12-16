# Week 0: Python application structure & modern workflow (for a Java/Scala developer)

Tasks are in this week's [issue](../../../issues). Four 1-hour sessions pitched at a 10-YOE Java/Scala engineer with 0 YOE in Python.

You already know variables, loops, OOP, and packages — you don't need intro programming exercises. What you need before Week 1 is **how a real Python application is structured, validated, and tested end to end** (`pyproject.toml`, `src/` layout, `uv`, `pydantic` v2, `httpx`, `pytest`). Every `📖 Study` session below is a **code-along**; official library docs and syntax cheat sheets are separated under **Reference** for lookup while coding.

## 1. 📖 Study — Python project structure, packages & `uv` workflow

**Training budget:** 42 min code-along + 18 min IDE setup (`= 60 min`)

### Training (code-along)

- 🎬 [Python Project Structure: UV & Pytest | avoid module not found!](https://www.youtube.com/watch?v=gtdgkeekVzQ) (Dr Pi, 11 min, Jun 2026): full watch — flat vs. `src/` package layout, `__init__.py`, importing your own modules, and running `uv run pytest` cleanly
- 🎬 [Anatomy of a Scalable Python Project (FastAPI)](https://www.youtube.com/watch?v=Af6Zr0tNNdE&t=38s) (ArjanCodes, 21 min, Oct 2025): watch `0:38–20:42` (20 min) — real production Python app anatomy (`api/`, `services/`, `models/`, `core/config`), dependency injection, logging, hermetic tests, and `uv` tooling (maps directly to Spring Boot layers)
- 🎬 [Python Tutorial: UV — A Faster, All-in-One Package Manager](https://www.youtube.com/watch?v=AMdG7IjgSPM&t=343s) (Corey Schafer, 27 min, Apr 2025): watch `5:43–16:30` (11 min) — live `uv init`, `uv add`, `pyproject.toml`, lockfiles, and `uv run`

**Hands-on code check (18 min):** Run `uv init --package` in `modules/python-basics/` (`src/` layout), create one helper module under `src/` and one test under `tests/`, and verify `uv run pytest` imports your package cleanly.

### Reference (look up while coding)

- 📖 [Chapters 4–7: sequences, dicts, control flow, functions](https://python.pages.doc.ic.ac.uk/java/lessons/java/04-seq/index.html) (Imperial College, *Python for Java Programmers*): Java→Python syntax lookup only (ignore its undergrad 30–40 min chapter estimates)
- 📖 [Python tooling for Java developers](https://pydevtools.com/handbook/explanation/python-tooling-for-java-developers/) (pydevtools): Maven → `uv`, JUnit → `pytest`, Checkstyle → `ruff`
- 📖 [Working on projects](https://docs.astral.sh/uv/guides/projects/) (uv docs): `pyproject.toml` and dependency groups

## 2. 📖 Study — Data modeling & validation with `pydantic` v2

**Training budget:** 35 min code-along + 25 min IDE practice (`= 60 min`)

### Training (code-along)

- 🎬 [Python Pydantic Tutorial: Complete Data Validation Course](https://www.youtube.com/watch?v=M81pfi64eeM) (Corey Schafer, 89 min, Oct 2025): code along `00:00–35:00` (35 min) — `BaseModel`, `Field` constraints, nested models, validation errors, `model_dump()`, and JSON serialization (replaces Java records + Bean Validation + Jackson)

**Hands-on code check (25 min):** Inside `modules/python-basics/src/`, rewrite one Java domain DTO you know well as a nested `pydantic` v2 `BaseModel`, load a sample JSON payload, and trigger a `ValidationError` on a malformed field.

### Reference (look up while coding)

- 📖 [Pydantic v2 Models](https://docs.pydantic.dev/latest/concepts/models/) (Pydantic docs): `BaseModel`, `model_validate`, `model_dump`
- 📖 [Type hints cheat sheet](https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html) (mypy docs)

### If you have extra time

- 🎬 [Python Pydantic Tutorial: Complete Data Validation Course](https://www.youtube.com/watch?v=M81pfi64eeM&t=2100s) (Corey Schafer, 89 min): continue `35:00–89:25` for custom `@field_validator`, `@model_validator`, and computed fields
- 🎬 [Better Python Code: Ditch the Dictionaries](https://www.youtube.com/watch?v=lM7zWJRrRtg) (ArjanCodes, 21 min, Jul 2026): watch `0:00–17:52` (18 min) — refactoring untyped dicts into `dataclasses` and typed structures

## 3. 📖 Study — Building & testing a real Python HTTP/API app (`FastAPI` + `httpx` + `pytest`)

**Training budget:** 38 min code-along + 22 min IDE practice (`= 60 min`)

### Training (code-along)

- 🎬 [FastAPI Deep Dive: Build a REST API from Zero to Docker (Full Tutorial 2026)](https://www.youtube.com/watch?v=tAfOKD3yqzA) (Tech On Cue, 13 min, Dec 2026): full watch — end-to-end Python app from `uv init` → routes → Pydantic validation → storage → tests → Docker
- 🎬 [Python FastAPI Tutorial (Part 17): Testing the API — Pytest, Fixtures & Mocking](https://www.youtube.com/watch?v=SO7m7nod0ts) (Corey Schafer, 82 min, Apr 2026): code along `00:00–25:00` (25 min) — `uv` dev dependencies, `pytest`, `conftest.py` shared fixtures, `httpx` / `TestClient`, and testing endpoints cleanly

**Hands-on code check (22 min):** Inside `modules/python-basics/`, add a small `httpx` client (or one FastAPI route), create `tests/conftest.py` with a shared fixture, and write 2 passing `pytest` tests (`@pytest.mark.parametrize` and `pytest.raises`).

### Reference (look up while coding)

- 📖 [HTTPX QuickStart](https://www.python-httpx.org/quickstart/) (HTTPX docs): `httpx.get`, `httpx.Client`, timeouts, `raise_for_status()`
- 📖 [Get started with pytest](https://docs.pytest.org/en/stable/getting-started.html) (pytest docs)
- 📖 [Chapters 9–10: modules and files](https://python.pages.doc.ic.ac.uk/java/lessons/java/09-modules/index.html) (Imperial College): `with open(...)` and module imports lookup
- 📖 [Errors and exceptions](https://docs.python.org/3/tutorial/errors.html) (Python docs): `try` / `except` / `raise`
- 📖 [csv](https://docs.python.org/3/library/csv.html) (Python docs): `csv.DictReader`

### If you have extra time

- 🎬 [Python FastAPI Tutorial (Part 17): Testing the API](https://www.youtube.com/watch?v=SO7m7nod0ts&t=1500s) (Corey Schafer, 82 min): continue `25:00–82:25` for mocking external services and database test isolation
- 🎬 [Learn Python Testing in 15 Minutes](https://www.youtube.com/watch?v=69ZNyVeJ6ik&t=402s) (Indently, 16 min, Jul 2026): watch `6:42–15:20` (9 min) — quick standalone `pytest` parametrization & fixtures refresher

## 4. ✋ Hand — Build one real tested Python application

**Prep:** `0 min` (rely on Sessions 1–3; use the Reference links below only while coding) · **Build:** `60 min`

In `modules/python-basics/` using the `src/` package layout from Session 1, build a small, cohesive, tested Python application (CLI or mini FastAPI service) with no AI generation:

1. Ingest a 10-row messy CSV (`csv.DictReader`) or JSON endpoint (`httpx`) containing at least one bad row.
2. Validate every record with a `pydantic` v2 `BaseModel`, quarantining invalid rows with structured error reasons instead of crashing.
3. Aggregate totals per category and write clean JSON output via `pathlib` / `json` (or return it from an endpoint).
4. Write a `pytest` suite (`tests/conftest.py` + `@pytest.mark.parametrize` + `pytest.raises`) covering normal input, the quarantined bad row, and an empty input.

### Reference (look up while coding)

- 📖 [pathlib](https://docs.python.org/3/library/pathlib.html) (Python docs) · [json](https://docs.python.org/3/library/json.html) (Python docs) · [Pydantic ValidationError](https://docs.pydantic.dev/latest/errors/errors/) (Pydantic docs)

### If you have extra time

- ⌨️ [Optional Track: Weekly 30-min Python LeetCode drills](optional/leetcode-python.md)
