# Job Portal API — Database ER Diagram

The diagram reflects the SQLAlchemy models in `app/models.py` and the initial migration in `alembic/versions/0001_initial_schema.py`.

```mermaid
erDiagram
    USERS ||--o{ JOBS : posts
    USERS ||--o{ APPLICATIONS : submits
    JOBS ||--o{ APPLICATIONS : receives

    USERS {
        integer id PK
        varchar email UK
        varchar hashed_password
        varchar full_name
        varchar role
        datetime created_at
    }
    JOBS {
        integer id PK
        varchar title
        text description
        varchar company
        varchar location
        varchar employment_type
        integer salary_min
        integer salary_max
        datetime created_at
        integer employer_id FK
    }
    APPLICATIONS {
        integer id PK
        text cover_letter
        varchar status
        datetime created_at
        integer job_id FK
        integer applicant_id FK
    }
```

## Integrity rules

- A job references its employer through `jobs.employer_id -> users.id`.
- An application references a job and applicant through `applications.job_id -> jobs.id` and `applications.applicant_id -> users.id`.
- An applicant can apply to a given job only once; the database enforces a unique constraint on `(job_id, applicant_id)`.
- Foreign keys use cascading deletes as declared in the SQLAlchemy models.

Use the Alembic migration as the source of truth for the deployed schema; this diagram is a concise model reference, not a substitute for migration review.
