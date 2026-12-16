# NovaMarket Analytics Service

Python package scaffold for the NovaMarket analytics and machine-learning domain.

## Intended domain

The planned service is intended to consume marketplace events, maintain analytical/time-series data, calculate marketplace metrics, and support recommendation and forecasting workflows.

The declared dependency stack includes:

- FastAPI, Uvicorn, Pydantic and pydantic-settings.
- SQLAlchemy async and Psycopg for PostgreSQL.
- NumPy, pandas and scikit-learn for data processing and ML.
- aio-pika for RabbitMQ and Redis for caching/coordination.

## Current implementation status

This repository is currently a scaffold rather than a complete running analytics API. At the current `dev` revision, `src/main.py` is empty and no implemented API routes, event consumers, model pipelines, or database repositories are present. Do not assume the planned capabilities are available until their modules and tests are added.

The packaging configuration currently searches for Python packages matching `app*`; align the source package layout and ASGI entry point before exposing a runnable server.

## Requirements

- Python 3.14+
- PostgreSQL; TimescaleDB extension if time-series hypertables are introduced.
- RabbitMQ and Redis when the corresponding integrations are implemented.

## Setup

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

python -m pip install --upgrade pip
pip install -e ".[dev]"
```

Set `DATABASE_URL` in the local environment using `.env.example` as a template. Never commit database credentials.

## Development checks

```bash
python -m compileall src
ruff check src
pytest
```

## Package configuration

- `pyproject.toml`: runtime/dev dependencies, package discovery, Ruff, mypy, and pytest configuration.
- `src/main.py`: currently an empty placeholder; add the FastAPI application and define the supported ASGI import path before documenting a run command.
- `tests/`: automated tests when implemented.

## CI

GitHub Actions installs the package with development dependencies, compiles Python source, runs Ruff, and executes pytest when the test directory is present.
