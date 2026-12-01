---
id: "testing"
title: "Testing Guidelines & Execution"
sidebar_label: "Testing Guidelines"
description: "The quality gate, the database tests and how to test providers without network"
---

# Testing Guidelines & Execution

## The quality gate

```bash
make fast    # quick loop: lint, typing, migrations and the guard tests
make ci      # full gate
```

`make fast` runs the steps below except the full test suite and the database tests, plus the guard tests that hold the [architecture rules](architecture-rules.md). Use it while you work; a change is finished when `make ci` passes.

`make ci` is what GitHub Actions runs on every pull request and push to `main`:

| Step | Command | Blocks |
|---|---|---|
| Lint | `make lint` (Ruff) | Strict Ruff violations |
| Types | `make typecheck` | Untyped boundaries of the listed modules (Ruff), then type errors in them (mypy, strict mode) |
| Syntax | `make syntax` | Python files that do not compile |
| Migrations | `make migration-check` | More than one Alembic head |
| Tests and coverage | `make test-cov` | Failing tests, warnings (`PYTHONWARNINGS=error`), global coverage under 70 %, a module under its own floor |
| Database tests | `make test-db-auto` | Runs the TimescaleDB tests when Docker is running (or `FONREX_TEST_DATABASE_URL` is set); warns loudly when they could not run |

Coverage floors are listed per module in `scripts/check_coverage_distribution.py`, including every data provider; a provider without a floor fails the gate. Floors only go up: `tests/test_guard_ratchets.py` compares them, and every allowlist and quality setting, with `main`. The CI also runs `make clean` last, so that the target keeps working with GNU `find`.

## Running tests

```bash
PYTHONPATH=. pytest                                   # everything
PYTHONPATH=. pytest tests/test_technical_indicators.py -v
PYTHONPATH=. pytest -k "cache_key"
```

The suite never talks to a real service: `tests/conftest.py` clears the credentials of your shell, points Redis and the database to unreachable addresses and makes any real Yahoo lookup fail.

## Database tests

`tests/test_timescale_integration.py` runs the real migrations on a real TimescaleDB: migration of existing prices, compressed hypertable, upserts, cleanup, downgrade and upgrade, and a migration that waits for a TimescaleDB job. Without a server they are skipped.

```bash
make test-db     # throwaway container of the image of docker-compose.yml, port 54329
```

Or against any TimescaleDB server — each run creates and drops its own database:

```bash
FONREX_TEST_DATABASE_URL=postgresql://user:password@127.0.0.1:5432/postgres make ci
```

`make ci` runs them by itself when Docker is running. The CI runs them on a `timescaledb` service of the same image as `docker-compose.yml`. The container of `make test-db` is removed however the run ends.

## Writing tests

- **No real network.** Provider tests use the `fake_network` fixture (`tests/conftest.py`): every `httpx` request is answered by a canned response, and a request without one fails the test.
- **Real pages.** Parsers are tested on reduced copies of real pages in `tests/fixtures/providers/`.
- **Cache keys.** A route that gains a parameter gets a test with two requests differing by that parameter only (`tests/test_cache_keys.py`).
- **Statements by fiscal year.** Test a calculation on rows stored the way the enrichment stores them: three rows per fiscal year.
- **A test must fail without the fix.** Check it by reverting the change once.

Some guards read the documents: `tests/test_docs_consistency.py` compares the tables of `ARCHITECTURE.md` (routes, migrations, modules, cache lifetimes, canary assets) and the figures of `README.md` with the code.
