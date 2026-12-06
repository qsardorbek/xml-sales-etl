# XML Sales ETL

A test task: a service that ingests product sales data delivered as XML, stores it in PostgreSQL and produces a daily sales report.

## How it works

- **cron** (`cronfile`, `cronjob.sh`) runs two scripts every minute:
  - `src/utils/xml_generator.py` generates a sample sales XML file (see `task_schema.xml`)
  - `src/utils/scraper.py` parses the XML with lxml and bulk-inserts the rows into PostgreSQL
- **FastAPI** exposes a file API: `POST /api/v1/file/upload/` and `POST /api/v1/file/download/`
- **Celery + RabbitMQ** is the task queue
- **supervisord** runs the API and cron in one container

## Stack

Python 3.11 · FastAPI · SQLAlchemy (async) · Alembic · PostgreSQL · Celery · RabbitMQ · lxml · Docker

## Run with Docker

```bash
docker compose up --build
```

| Service | URL |
|---|---|
| API | <http://localhost:7100/docs> |
| PostgreSQL | `localhost:5430` |
| RabbitMQ UI | <http://localhost:15672> |

Settings use the `NE_` environment prefix (see `src/settings.py`).

## Sample report

The task asked for an LLM-generated analytics report. No OpenAI token was available, so a sample report written by hand is in [`REPORT.md`](REPORT.md) (in Russian).
