# NovaMarket Analytics Service

Analytics and machine-learning service for marketplace events, reporting, and recommendations. Built with Python 3.14, FastAPI, SQLAlchemy, PostgreSQL/TimescaleDB, RabbitMQ, Redis, NumPy, pandas, and scikit-learn.

## Responsibilities

- Consume marketplace events asynchronously through RabbitMQ.
- Store and query business and time-series data.
- Aggregate marketplace activity and calculate trends.
- Prepare behavioral features for product/category/seller recommendations.
- Expose analytics and recommendation capabilities through a FastAPI application.
- Use Redis for caching/coordination where configured.

## Architecture

```text
NovaMarket services -> RabbitMQ -> Analytics consumers
                                      |
                               PostgreSQL/TimescaleDB
                                      |
                           aggregation / feature pipeline
                                      |
                         FastAPI analytics endpoints
```

The service is a consumer of domain events; source services remain owners of their transactional data.

## Requirements

- Python 3.14+
- PostgreSQL (TimescaleDB extension where time-series hypertables are used)
- RabbitMQ
- Redis when enabled

## Local setup

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

python -m pip install --upgrade pip
pip install -e ".[dev]"
cp .env.example .env
```

Run the API (adjust the module path if the ASGI entry point changes):

```bash
uvicorn app.main:app --reload
```

## Configuration

Set `DATABASE_URL` to the analytics PostgreSQL database. Configure RabbitMQ and Redis variables for the event consumers and cache. Keep credentials out of source control.

## Development checks

```bash
python -m compileall app
ruff check .
pytest
```

## Project layout

- `app/`: API, settings, database, event consumers, analytics and ML logic.
- `tests/`: automated tests.
- `pyproject.toml`: runtime/dev dependencies, Ruff, mypy and pytest configuration.

## Versioning and CI

The Python package version is declared in `pyproject.toml`. GitHub Actions installs the project with development dependencies, compiles the source, runs Ruff, and runs pytest when tests are present.
