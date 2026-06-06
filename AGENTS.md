# Agent Instructions

Repository root (package root): `.`

## Build

Install the package in editable mode with dev dependencies:

```bash
pip install -e ".[dev]"
```

Build distribution artifacts:

```bash
python -m build
```

## Test

Run the full test suite from the repository root:

```bash
pytest tests/ -v
```

Run tests with coverage:

```bash
pytest tests/ -v --cov=. --cov-report=term-missing
```

## Lint

Run lint checks from the repository root:

```bash
ruff check .
```

Run format checks:

```bash
ruff format --check .
```

Run type checks (if configured):

```bash
mypy .
```
