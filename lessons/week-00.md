# Week 0: Python crash course for a Java/Scala developer

Tasks are in this week's [issue](../../../issues). This is a 4-hour Java/Scala → Python delta — not an intro to programming. Skip any syntax you already recognize, keep Imperial College's chapters as a fast skim (ignore its undergrad 30–45 minute chapter estimates), and spend the remaining minutes running code in `uv`.

Every session obeys its 1-hour budget (`📖 Study`: ≤ 45 min reading/video + 15–20 min guided run; `✋ Hand`: ≤ 10 min prep + 50+ min building from scratch).

## 1. 📖 Study — `uv` workflow & Java/Scala → Python syntax delta

**Study budget: 40 min** (plus 20 min guided run: `uv init`, add a script, and transform a list of dicts using list/dict comprehensions).

- 📖 [Working on projects](https://docs.astral.sh/uv/guides/projects/) (uv docs, 10 min): `uv init`, `pyproject.toml`, `uv add`, `uv.lock`, and `uv run`
- 📖 [Python tooling for Java developers](https://pydevtools.com/handbook/explanation/python-tooling-for-java-developers/) (pydevtools, 8 min): Maven/Gradle → `uv`, JUnit → `pytest`, Checkstyle → `ruff`
- 📖 [Python for Java Programmers — Chapters 4–7](https://python.pages.doc.ic.ac.uk/java/lessons/java/04-seq/index.html) (Imperial College, 15 min fast delta skim): skim [sequence types](https://python.pages.doc.ic.ac.uk/java/lessons/java/04-seq/index.html), [sets & dicts](https://python.pages.doc.ic.ac.uk/java/lessons/java/05-dict/index.html), [control flow](https://python.pages.doc.ic.ac.uk/java/lessons/java/06-control/index.html), and [functions](https://python.pages.doc.ic.ac.uk/java/lessons/java/07-function/index.html) for syntax deltas only — ignore the undergrad 30–45 min per-chapter estimates
- 📖 [Data structures — comprehensions](https://docs.python.org/3/tutorial/datastructures.html#list-comprehensions) (Python docs, 7 min): sections 5.1.3–5.6 (list/dict/set comprehensions and unpacking replace Java Streams and Scala `map`/`filter`)

If you have extra time:

- 🎬 [UV: A Faster, All-in-One Package Manager](https://www.youtube.com/watch?v=AMdG7IjgSPM&t=343s) (Corey Schafer, 27 min; watch 05:43–15:30, 10 min): live walkthrough of `uv init`, `pyproject.toml`, `uv.lock`, and `uv run`
- 📖 [Chapters 1–3: intro, data types, variables](https://python.pages.doc.ic.ac.uk/java/lessons/java/01-intro/index.html) (Imperial College, 5 min skim): quick check on mutability and truthiness

## 2. 📖 Study — Type hints, `dataclasses`, and `pydantic` v2

**Study budget: 37 min** (plus 23 min guided run: `uv add pydantic`, model a messy JSON record with `BaseModel`, and trigger a `ValidationError`).

- 🎬 [Type Hinting vs Type Checking vs Data Validation](https://www.youtube.com/watch?v=fM4O9bModsE&t=240s) (Corey Schafer, 18 min; watch 04:00–16:30, 13 min): why Python ignores type hints at runtime, what `mypy` catches statically, and why Pydantic validates external boundaries
- 🎬 [Better Python Code: Ditch the Dictionaries](https://www.youtube.com/watch?v=lM7zWJRrRtg) (ArjanCodes, 21 min; watch 00:00–17:52, 18 min): refactoring loose dicts into `dataclasses`, enums, value objects, and boundary validation
- 📖 [Pydantic v2 — Models](https://docs.pydantic.dev/latest/concepts/models/) (Pydantic docs, 6 min): `BaseModel`, `model_validate`, `model_validate_json`, `model_dump`, and `ValidationError`

If you have extra time:

- 📖 [Chapter 8: object-oriented programming](https://python.pages.doc.ic.ac.uk/java/lessons/java/08-oop/index.html) (Imperial College, 5 min skim): `self`, `__init__`, and dunder methods compared to Java classes
- 📖 [Type hints cheat sheet](https://mypy.readthedocs.io/en/stable/cheat_sheet_py3.html) (mypy docs): reference for `|` unions, `Protocol`, and generics

## 3. 📖 Study — Files, CSV/JSON, errors, `httpx`, and `pytest`

**Study budget: 34 min** (plus 26 min guided run: `uv add httpx && uv add --dev pytest`, fetch a public JSON endpoint or parse a CSV with `csv.DictReader`, and run `uv run pytest`).

- 📖 [Chapters 9–10: modules & files](https://python.pages.doc.ic.ac.uk/java/lessons/java/10-files/index.html) (Imperial College, 6 min fast delta skim): skim [modules](https://python.pages.doc.ic.ac.uk/java/lessons/java/09-modules/index.html) and [files/context managers](https://python.pages.doc.ic.ac.uk/java/lessons/java/10-files/index.html) (`with open(...)` ≈ Java try-with-resources)
- 📖 [Errors and exceptions](https://docs.python.org/3/tutorial/errors.html#handling-exceptions) (Python docs, 6 min): sections 8.2–8.4 (`try`/`except`/`else`/`finally` and raising exceptions)
- 📖 [HTTPX QuickStart](https://www.python-httpx.org/quickstart/) (HTTPX docs, 8 min): `httpx.get`, `params`, `response.raise_for_status()`, `response.json()`, and `httpx.Client`
- 📖 [Get started with pytest](https://docs.pytest.org/en/stable/getting-started.html) (pytest docs, 5 min): test discovery and plain `assert`
- 🎬 [Learn Python Testing in 15 minutes (Unittest vs Pytest)](https://www.youtube.com/watch?v=69ZNyVeJ6ik&t=402s) (Indently, 16 min; watch 06:42–15:20, 9 min): skip `unittest`; covers `@pytest.fixture`, `pytest.raises`, and `@pytest.mark.parametrize`

If you have extra time:

- 📖 [csv — DictReader and DictWriter](https://docs.python.org/3/library/csv.html#csv.DictReader) (Python docs)
- 📖 [json — JSON encoder and decoder](https://docs.python.org/3/library/json.html) (Python docs)
- 📖 [pathlib — Object-oriented filesystem paths](https://docs.python.org/3/library/pathlib.html) (Python docs): prefer `Path` over string concatenation

## 4. ✋ Hand — Build one real tested data-cleaning script

**Prep budget: 0 min** (use Sessions 1–3; keep the [Pydantic Models](https://docs.pydantic.dev/latest/concepts/models/) and [HTTPX QuickStart](https://www.python-httpx.org/quickstart/) docs open as reference while coding from scratch with no AI).

Build one small, real Python script inside a `uv` project: fetch or load a messy CSV/JSON dataset with `httpx` or `csv.DictReader`, validate and normalize rows with `pydantic` (quarantining invalid records instead of crashing), write clean JSON output with `pathlib`/`json`, and test happy paths, malformed rows, and error handling with `pytest` (`@pytest.mark.parametrize` and `pytest.raises`).

If you have extra time:

- 📖 [HTTPX Advanced Usage — Clients](https://www.python-httpx.org/advanced/clients/) (HTTPX docs): connection pooling and explicit timeouts (revisited in Week 5)
