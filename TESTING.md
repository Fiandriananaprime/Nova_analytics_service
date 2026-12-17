# TESTING — Nova_analytics_service

## Current status
- This repository is a **scaffold**, not an implemented service. On `dev`/this branch `src/main.py` is 0 bytes, and there are no implemented FastAPI routes, consumers, models, repositories, or tests.
- Therefore there are **no automated tests to run** in this repository. No tests were invented for code that does not exist.

## Stack declared in `pyproject.toml`
- Python >= 3.14, FastAPI/Uvicorn/Pydantic, SQLAlchemy async/Psycopg, NumPy/pandas/scikit-learn, aio-pika, Redis, pytest/pytest-asyncio/httpx dev extras.
- Pytest config currently targets `tests` with `asyncio_mode = "auto"`, but no `tests/` package exists.
- Packaging config searches for `app*` packages; the source currently only has empty `src/main.py`, so package layout/ASGI entry point must be defined before the project is runnable.

## Commands
```bash
# No test suite exists yet
python -m pytest
# Expected today: no tests collected / no runnable service module
```
`python -m pytest` is documented for future work; it does not validate any implemented feature now.

## Test plan once implementation starts
- FastAPI endpoint contract tests with `httpx`/ASGI transport and dependency overrides.
- Unit tests for metric calculations, aggregation windows, and model/feature transforms with deterministic fixtures.
- Consumer contract tests with fake RabbitMQ channels (ack/nack/idempotency).
- Repository/integration tests against disposable PostgreSQL/TimescaleDB/Redis when those adapters exist.
- Security tests for internal service authentication and input validation once those modules exist.

## Known gaps
- No production behavior, endpoints, or models exist to test.
- No coverage configuration or CI test job can pass meaningfully yet.
- UI and infrastructure are outside this repository.
