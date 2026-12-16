# NovaMarket Analytics Service

![Python 3.14](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white) ![TimescaleDB](https://img.shields.io/badge/TimescaleDB-FDB515?logo=timescale&logoColor=black) ![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?logo=rabbitmq&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white) ![NumPy](https://img.shields.io/badge/NumPy-013243?logo=numpy&logoColor=white) ![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit-learn-F7931E?logo=scikitlearn&logoColor=white)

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
