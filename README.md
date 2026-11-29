# Job Portal API

[![Job Portal tests](https://github.com/kirubanandhan016/job-portal-api/actions/workflows/tests.yml/badge.svg)](https://github.com/kirubanandhan016/job-portal-api/actions/workflows/tests.yml)

Recruitment management backend built with Python, FastAPI, SQLAlchemy, and PostgreSQL.

The project models job seekers, employer-managed job listings, and applications. It includes a small static web interface served by FastAPI.

## Features

- Public job-seeker registration and token-based login
- Employer-only job creation, modification, and deletion
- Job search by title, location, employment type, and minimum salary
- Job application submission and withdrawal
- Employer review and status updates for applications
- Role and resource-ownership checks
- PostgreSQL persistence through SQLAlchemy
- Pydantic request validation and interactive OpenAPI documentation
- Static HTML, CSS, and JavaScript interface

## Technology

Python · FastAPI · SQLAlchemy · PostgreSQL · Pydantic · python-jose · pwdlib/Argon2 · Uvicorn · Pytest

## Project structure

```text
app/
├── routers/
│   ├── auth.py
│   ├── users.py
│   ├── jobs.py
│   └── applications.py
├── static/
│   ├── app.js
│   ├── index.html
│   └── styles.css
├── auth.py
├── database.py
├── dependencies.py
├── main.py
├── models.py
└── schemas.py
tests/
├── conftest.py
└── test_auth_security.py
.env.example
requirements.txt
```

## Request flow and architecture

```mermaid
flowchart TD
    C[Browser or API client] --> F[FastAPI application]
    F --> R[Auth, users, jobs, applications routers]
    R --> D[Authentication and role dependencies]
    R --> ORM[SQLAlchemy models]
    ORM --> DB[(PostgreSQL)]
    F --> UI[Static HTML, CSS and JavaScript]
    T[Pytest security and workflow tests] --> R
```

The routers expose the API contract, dependencies enforce authentication and role checks, and SQLAlchemy models persist users, jobs, and applications. The static frontend is served by the same FastAPI application.

## Local setup

Clone the repository and create a virtual environment:

```bash
git clone https://github.com/kirubanandhan016/job-portal-api.git
cd job-portal-api
python -m venv .venv
```

Activate it:

Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

macOS/Linux:

```bash
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## Environment configuration

Copy `.env.example` to `.env`. Set the PostgreSQL host, port, database, username, and password.

Generate a unique JWT signing secret:

```bash
python -c "import secrets; print(secrets.token_urlsafe(48))"
```

Put the generated value in `SECRET_KEY`. The application refuses to start when the signing secret is shorter than 32 characters. Keep `.env` out of version control. Do not use the example file's empty values as production credentials.

You may supply `DATABASE_URL` instead of the individual `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, and `DB_PASSWORD` values.

## Run with Docker Compose

Docker Compose starts PostgreSQL and the FastAPI application. The application currently creates database tables from SQLAlchemy metadata during startup; this project does not yet include Alembic migrations. For local development, configure `DATABASE_URL` and `SECRET_KEY`, then start the application.

PowerShell:

```powershell
$env:POSTGRES_PASSWORD = "use-a-long-local-password"
$env:SECRET_KEY = python -c "import secrets; print(secrets.token_urlsafe(48))"
docker compose up --build
```

macOS/Linux:

```bash
export POSTGRES_PASSWORD='use-a-long-local-password'
export SECRET_KEY="$(python -c 'import secrets; print(secrets.token_urlsafe(48))')"
docker compose up --build
```

Open `http://localhost:8000/docs` for Swagger UI or `http://localhost:8000/` for the web interface. Stop with `docker compose down`. Add `-v` only when you intentionally want to remove the local PostgreSQL data volume. Use a URL-safe alphanumeric database password for this Compose example; never reuse local credentials in production.

## Database schema management

This repository currently uses SQLAlchemy metadata to create its tables during application startup. **Alembic migrations are not implemented yet.** For a production system, add and review versioned migrations before evolving the database schema; do not rely on automatic table creation as a production migration strategy.

## PostgreSQL setup

Create a PostgreSQL database and a dedicated application user. Grant that user only the permissions required by the application. Configure the same connection values in `.env`.

The database schema is managed with versioned Alembic migrations. Apply migrations with `alembic upgrade head`; the Docker Compose API container runs this command before starting Uvicorn. The GitHub Actions workflow applies the initial migration to PostgreSQL 16 and verifies the recorded revision and expected tables. Do not rely on automatic `create_all()` calls for schema upgrades.

## Run the application

```bash
python -m uvicorn app.main:app --reload
```

- Web interface: `http://127.0.0.1:8000/`
- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`
- Health check: `http://127.0.0.1:8000/health`

## Authentication and employer approval

### Public registration

`POST /auth/register` accepts JSON:

```json
{
  "email": "candidate@example.com",
  "full_name": "Job Candidate",
  "password": "a-secure-password"
}
```

Public registration always creates a `job_seeker`. The schema rejects extra fields, including a client-supplied `role`. Users cannot grant themselves employer access.

### Login

Login is `POST /auth/token` (OAuth2 password form), not `/auth/login`.

Form fields:

- `username`: registered email address
- `password`: account password

The response contains an `access_token` and `token_type: bearer`. Send the token as `Authorization: Bearer <access_token>` to protected endpoints.

Passwords are hashed using the recommended Argon2 implementation from pwdlib. JWTs are signed with HS256 and contain `sub`, `iat`, and `exp` claims. Protected requests validate the signature, expiry, required claim types, and corresponding user record.

### Trusted employer approval

There is no public employer self-registration or role-upgrade endpoint. Employer access must be granted by a trusted database administrator only after independently verifying the organization and requester. The administrator should follow the organization's audited access-change procedure and execute a parameterized update, for example:

```sql
UPDATE users
SET role = 'employer'
WHERE email = :verified_email
  AND role = 'job_seeker';
```

Confirm exactly one intended account was changed and retain an approval record outside this application. Do not run this update using public application credentials or accept an approval decision supplied by the requester. An in-application employer-request queue and administrator approval UI are future work, not current features.

## API endpoints

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/auth/register` | Public | Register a job seeker |
| POST | `/auth/token` | Public | Exchange credentials for a bearer token |
| GET | `/users/me` | Authenticated | Read the current profile |
| PATCH | `/users/me` | Authenticated | Update the current profile |
| GET | `/jobs` | Public | Search and paginate job listings |
| GET | `/jobs/{job_id}` | Public | Read a job |
| POST | `/jobs` | Employer | Create a job |
| PUT | `/jobs/{job_id}` | Owning employer | Update a job |
| DELETE | `/jobs/{job_id}` | Owning employer | Delete a job |
| POST | `/applications` | Job seeker | Apply for a job |
| GET | `/applications` | Authenticated | List own applications or applications to own jobs |
| GET | `/applications/{application_id}` | Owner / relevant employer | Read an application |
| PATCH | `/applications/{application_id}` | Owning employer | Update application status |
| DELETE | `/applications/{application_id}` | Owning job seeker | Withdraw a pending application |
| GET | `/health` | Public | Health check |

Check the generated OpenAPI schema for exact request and response fields.

## Error handling and authorization

The API uses HTTP 401 for invalid authentication, 403 for authenticated users without the required role or resource ownership, 404 for missing resources, 409 for duplicate registration/application conflicts, and 422 for schema validation errors where applicable.

Employer permissions are enforced by role dependencies. Job and application operations also check ownership so one employer cannot manage another employer's listings or applications.

## Tests

Run:

```bash
python -m pytest -v
```

The test suite uses an isolated SQLite database and covers:

- Registration security, including rejection of client-supplied employer roles
- JWT validation, malformed claims, and expired tokens
- Job search filters and minimum-salary filtering
- Employer ownership checks for updating and deleting job listings
- Application submission, duplicate-application conflicts, and withdrawal
- Employer review permissions and applicant-level resource isolation

The tests exercise the route-handler functions with SQLAlchemy sessions; they are not full HTTP-client end-to-end tests.

GitHub Actions runs the security and workflow tests on pushes and pull requests, applies the Alembic migration to a PostgreSQL 16 service, verifies the recorded revision and required tables, and builds the Docker image. The automated test suite uses isolated SQLite sessions for route-level tests; the PostgreSQL CI step currently verifies migration application and schema state rather than running the full HTTP workflow suite against PostgreSQL.

## Project status and limitations

This is a learning and portfolio project, not a production recruitment service. The employer approval process is currently a trusted, out-of-band database-administrator operation. An application-managed approval queue, audit trail, rate limiting, token revocation, full PostgreSQL-backed application workflow tests, deployment hardening, and operational monitoring remain future work.

## Author

**Kirubanandhan V**

- GitHub: [@kirubanandhan016](https://github.com/kirubanandhan016)
- Portfolio: [kirubanandhan016.github.io](https://kirubanandhan016.github.io/)
- LinkedIn: [Kirubanandhan V](https://www.linkedin.com/in/kirubanandhan-v-98bb83443/)


## Portfolio documentation

- [Architecture diagram](docs/ARCHITECTURE.md)
- [Database ER diagram](docs/ER_DIAGRAM.md)
- [API request examples](docs/API_EXAMPLES.md)
- Swagger/OpenAPI: `/docs`; ReDoc: `/redoc` after starting the service.
- [Environment template](.env.example); copy to `.env`, set a generated secret and database credentials, and keep real values out of Git.
- Tests: `python -m pytest -v`; see GitHub Actions for CI checks.

## Screenshots and deployment

A verified public deployment URL and committed screenshots are not available yet. Capture the job-search interface, Swagger UI, and sample API responses using synthetic data. Redact bearer tokens and personal information, store approved images under `docs/screenshots/`, and add a live URL only after deployment and health-check verification.
