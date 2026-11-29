# Job Portal API — Architecture

## Request flow

```mermaid
flowchart TD
    Client[Browser / API client] --> FastAPI[FastAPI application]
    FastAPI --> Static[Static HTML, CSS and JavaScript]
    FastAPI --> Routers[Auth / users / jobs / applications]
    Routers --> Dependencies[JWT authentication and role / ownership checks]
    Dependencies --> Schemas[Pydantic request and response schemas]
    Routers --> ORM[SQLAlchemy 2 ORM models]
    ORM --> PostgreSQL[(PostgreSQL)]
    Alembic[Alembic migrations] --> PostgreSQL
    Pytest[Pytest + HTTPX integration tests] --> FastAPI
    CI[GitHub Actions] --> Pytest
    CI --> Alembic
    CI --> Docker[Docker image build]
```

## Responsibilities

- **FastAPI application:** application setup, middleware, health endpoint, and static frontend mounting.
- **Routers:** HTTP endpoints and response status codes for authentication, users, jobs, and applications.
- **Dependencies:** bearer-token authentication, role checks, and resource ownership enforcement.
- **Schemas:** Pydantic input validation and response serialization.
- **SQLAlchemy models:** users, employer-owned jobs, and applicant-owned applications with relational constraints.
- **Alembic:** version-controlled schema migrations. The repository includes an initial migration and CI applies it to PostgreSQL 16.
- **Tests:** authentication/security and job/application workflow tests.
- **Docker:** production-style container startup applies migrations before starting Uvicorn.

## Database

The application uses PostgreSQL through the configured SQLAlchemy database URL. See [ER_DIAGRAM.md](ER_DIAGRAM.md) for the current model relationships and [API_EXAMPLES.md](API_EXAMPLES.md) for request examples.

## Validation

Run `python -m pytest -v`, then `alembic upgrade head`. The GitHub Actions workflow runs the tests, applies the migration to a PostgreSQL service, verifies the resulting schema, and builds the Docker image.
