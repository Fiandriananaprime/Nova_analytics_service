# Nova Analytics Service

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="90" alt="Python"/>
</p>

<h3 align="center">Real-Time Analytics & Machine Learning for NovaMarket</h3>

<p align="center">
  An event-driven analytics service providing real-time insights, predictive product recommendations, and intelligent marketplace optimization.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white" alt="Python 3.14"/>
  <img src="https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white" alt="FastAPI"/>
  <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/TimescaleDB-Time--Series-FDB515?logo=timescale&logoColor=black" alt="TimescaleDB"/>
  <img src="https://img.shields.io/badge/RabbitMQ-Event--Driven-FF6600?logo=rabbitmq&logoColor=white" alt="RabbitMQ"/>
  <img src="https://img.shields.io/badge/Machine%20Learning-scikit--learn-F7931E?logo=scikitlearn&logoColor=white" alt="scikit-learn"/>
</p>

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Architecture](#architecture)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [Development](#development)
- [Roadmap](#roadmap)
- [License](#license)

## Overview

**Nova Analytics Service** is the analytics and machine learning component of NovaMarket, a microservices-based marketplace platform.

It collects business events from the marketplace, processes analytical data, identifies user behavior patterns, and powers intelligent recommendations.

The service is designed around asynchronous messaging to reduce coupling between microservices and support independent development and scaling.

### Core Objectives

- 📊 Transform marketplace events into actionable insights.
- ⚡ Process time-series and business data efficiently.
- 🧠 Generate predictive recommendations for products, categories, and sellers.
- 🔄 Automatically refresh featured products and sellers.
- 🔌 Integrate with the NovaMarket ecosystem through asynchronous communication.

## Features

### 📡 Event-Driven Data Ingestion

- Asynchronous communication through RabbitMQ.
- Reduced coupling between marketplace microservices.
- Event-based analytics processing.
- Independent scaling of event consumers.

### ⚡ Real-Time Analytics

- Time-series data storage with TimescaleDB.
- Efficient numerical computations with NumPy.
- Data manipulation and aggregation with Pandas.
- Analytical queries for marketplace activity and trends.

### 🧠 Machine Learning & Recommendations

- Product recommendation based on predicted user preferences.
- Category recommendation based on behavioral patterns.
- Seller recommendation based on marketplace activity and relevant signals.
- Data-driven ranking and recommendation strategies.

### 🔄 Featured Content Optimization

- Periodic updates of featured products.
- Periodic updates of featured sellers.
- Data-driven selection using analytical metrics and predictive scores.

## Architecture

```mermaid
flowchart TD
    A[Product Service]
    B[Order Service]
    C[Store Service]
    D[Other NovaMarket Services]

    A --> E[RabbitMQ]
    B --> E
    C --> E
    D --> E

    E --> F[Analytics Event Consumers]
    F --> G[Data Processing]

    G --> H[Pandas and NumPy]
    G --> I[PostgreSQL and TimescaleDB]

    H --> J[Machine Learning]
    I --> J

    J --> K[Recommendation Engine]
    K --> L[FastAPI]
    L --> M[Marketplace Applications]

    N[Redis Cache] <--> L
```

### Architectural Principles

- **Loose coupling:** services communicate through events instead of depending on synchronous calls for every analytical operation.
- **Separation of concerns:** event ingestion, data processing, storage, and recommendations are distinct responsibilities.
- **Scalability:** consumers and API workloads can be scaled independently.
- **Data-driven decisions:** recommendations and featured content can be improved using historical and behavioral data.

## Technology Stack

### 🐍 Language & API

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/python/python-original.svg" width="55" alt="Python"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/fastapi/fastapi-original.svg" width="55" alt="FastAPI"/>
</p>

| Technology | Purpose |
|---|---|
| Python 3.14 | Main programming language |
| FastAPI | REST API framework |
| Uvicorn | ASGI application server |
| Pydantic | Data validation and settings |

### 🗄️ Database & Data Access

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/postgresql/postgresql-original.svg" width="55" alt="PostgreSQL"/>
  <img src="https://cdn.simpleicons.org/timescale/FCB515" width="55" alt="TimescaleDB"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/sqlalchemy/sqlalchemy-original.svg" width="55" alt="SQLAlchemy"/>
</p>

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational data storage |
| TimescaleDB | Time-series analytics |
| SQLAlchemy | Database access and ORM |
| Psycopg | PostgreSQL driver |
| asyncpg | Asynchronous PostgreSQL access |

### 📈 Data Science

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/numpy/numpy-original.svg" width="55" alt="NumPy"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/pandas/pandas-original.svg" width="55" alt="Pandas"/>
</p>

| Technology | Purpose |
|---|---|
| NumPy | Numerical computing and array operations |
| Pandas | Data cleaning, transformation, and aggregation |

### 🤖 Machine Learning

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/scikitlearn/scikitlearn-original.svg" width="65" alt="scikit-learn"/>
</p>

| Technology | Purpose |
|---|---|
| scikit-learn | Predictive models and recommendation algorithms |

### 📨 Messaging & Caching

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rabbitmq/rabbitmq-original.svg" width="55" alt="RabbitMQ"/>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/redis/redis-original.svg" width="55" alt="Redis"/>
</p>

| Technology | Purpose |
|---|---|
| RabbitMQ | Asynchronous event messaging |
| Redis | Caching and fast data access |

## Getting Started

### Prerequisites

Make sure the following tools are installed:

- Python 3.14 or compatible with the project's dependencies.
- PostgreSQL with TimescaleDB available.
- RabbitMQ.
- Redis.
- Git.

### 1. Clone the repository

```bash
git clone https://github.com/Fiandriananaprime/Nova_analytics_service.git
cd Nova_analytics_service
```

### 2. Create a virtual environment

**Windows (PowerShell)**

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

**Linux / macOS**

```bash
python3.14 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

If the repository contains a `requirements.txt` file:

```bash
python -m pip install --upgrade pip
pip install -e ".[dev]"
```

If dependencies are managed through `pyproject.toml`, follow the installation instructions defined there instead.

### 4. Configure environment variables

Create a local `.env` file based on the configuration expected by the application.

See [Configuration](#configuration) for the required connection settings.

### 5. Start the application

For a FastAPI application exposed through `app.main:app`, the development command is:

```bash
uvicorn app.main:app --reload
```

Adjust the import path to match the actual application entry point.

When the API is running, FastAPI commonly exposes interactive documentation at:

- Swagger UI: `http://localhost:8000/docs`
- ReDoc: `http://localhost:8000/redoc`

These URLs are available if the application uses the default FastAPI documentation settings.

## Configuration

The service needs connection settings for the infrastructure it actually uses.

Typical environment variables include:

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `RABBITMQ_URL` | RabbitMQ connection URL |
| `REDIS_URL` | Redis connection URL |

Example values for local development:

```dotenv
DATABASE_URL=postgresql://<user>:<password>@localhost:5432/<database>
RABBITMQ_URL=amqp://<user>:<password>@localhost:5672/
REDIS_URL=redis://localhost:6379/0
```

These names are proposed conventions, not a verified configuration schema. Use the exact variable names expected by the application.

**Security:** never commit real credentials, production URLs, or secret keys. Keep `.env` out of version control and provide a sanitized `.env.example` for contributors.

## Development

### Recommended Workflow

1. Create a feature branch.
2. Implement and test changes locally.
3. Verify database and messaging integration.
4. Open a pull request with a clear description.

### Testing

If the project uses pytest, run:

```bash
pytest
```

### Code Quality

Ruff can be used for linting and formatting if configured in the project:

```bash
ruff check .
ruff format .
```

## Roadmap

- [ ] Implement robust event ingestion and processing.
- [ ] Expand real-time marketplace analytics.
- [ ] Develop product, category, and seller recommendation models.
- [ ] Automate featured-content refreshes.
- [ ] Add monitoring for event-processing failures.
- [ ] Add integration tests for PostgreSQL, RabbitMQ, and Redis.
- [ ] Improve recommendation quality through model evaluation.

## License

See the [`LICENSE`](LICENSE) file for licensing terms.

---

## 🌟 Explore the NovaMarket Ecosystem

Want to explore the complete **NovaMarket** project?

Visit the [NovaMarket organization hub](https://github.com/Fiandriananaprime/NovaMarket) to discover the repositories that power the ecosystem.

If you find this project useful, please consider starring **all NovaMarket repositories** to support the development of the entire ecosystem.

⭐ **Don't forget to star this repository too!** Your support helps the project grow.



<p align="center">
  Part of the <strong>NovaMarket</strong> ecosystem.
</p>
