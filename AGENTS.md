# Repository Guidelines

## Project Structure & Module Organization
- House production code under `src/hotelai/`, grouping modules by domain (e.g. `api`, `core`, `integrations`) so agent logic and shared utilities stay isolated.
- Mirror runtime dependencies with configuration assets in `assets/` and keep sample hotel datasets in `data/samples/`; note provenance inside a `README.md`.
- Maintain automated tests in `tests/`, matching package paths (`tests/core/test_reservations.py` for `src/hotelai/core/reservations.py`).
- Capture architectural decisions and prompt templates in `docs/`, keeping diagrams as Markdown or `.drawio` exports.

## Build, Test, and Development Commands
- `python -m venv .venv && source .venv/bin/activate`: create and enter a local Python 3.11 environment before installing deps.
- `pip install -e .[dev]`: install the package and developer extras once `pyproject.toml` lands.
- `ruff check src tests` and `ruff format src tests`: lint and format code; run before committing.
- `pytest --maxfail=1 --disable-warnings`: execute the test suite quickly during development; use `pytest --cov=hotelai` for coverage reports.

## Coding Style & Naming Conventions
- Follow PEP 8 with 4-space indentation; prefer explicit imports and snake_case module/function names, PascalCase classes, and SCREAMING_SNAKE_CASE constants.
- Annotate public functions and agent entrypoints with type hints; use `mypy src tests` to keep typing consistent.
- Organize prompts and configuration YAML with lowercase kebab-case filenames (`room-allocation-agent.yaml`).

## Testing Guidelines
- Write `pytest` tests alongside features, naming files `test_<feature>.py` and fixtures `_conftest.py`.
- Cover the happy path, edge cases, and regression reproductions; target ≥85 % coverage once the core agent ships.
- Add contract tests for external APIs using `responses` or recorded cassettes to avoid live calls.

## Commit & Pull Request Guidelines
- Use Conventional Commit prefixes (`feat:`, `fix:`, `docs:`) so changelog generation remains automated.
- Keep commits focused and self-contained; include test updates or explain missing coverage in the message body.
- Open PRs with: summary of behavior change, testing evidence (`pytest` output snippet), linked issue/OKR, and screenshots or JSON diffs for user-visible agent flows.
- Request at least one review; respond to feedback with follow-up commits instead of force-pushing unless rebasing to resolve merge conflicts.
