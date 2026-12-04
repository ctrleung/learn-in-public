# Plan

No dates: sessions happen when I ask. The order below flexes with `gaps.md`. A diagnostic comes first so that the plan skips what I already know.

## 0. Diagnostic
- A few typed questions and small coding tasks to find out what I remember and what I need. Results set which blocks below get skipped.

## 1. The language, through JavaScript's differences
- Running Python, the REPL, scripts; indentation; names and objects
- Types and truthiness; `None`; `is` vs `==`; mutability and references
- Strings and f-strings; lists, tuples, dicts, sets; slicing
- Control flow, `for` over iterables, `range`, `enumerate`, `zip`
- Functions: defaults, `*args`, `**kwargs`, scope, the mutable default argument trap
- Comprehensions and generators

## 2. Working Python
- Modules and imports; the standard library tour (`pathlib`, `json`, `collections`, `itertools`, `datetime`)
- Files and context managers (`with`)
- Exceptions
- Virtual environments, `pip`, `pyproject.toml`

## 3. Structure
- Classes, `__init__`, `__repr__`, dataclasses, properties
- Type hints
- Testing with pytest

## 4. Backend
- A small HTTP API with FastAPI (or Flask), request and response models, a data store
- Tests for it; compare with the JavaScript equivalent

Each block ends with a small hand-coded exercise in `practice/`.
