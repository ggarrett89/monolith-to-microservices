# Lesson 2 — Dependencies

## Goal

Learn the project's libraries and prepare an environment to run outside Docker, if you want.

## `requirements.txt`

```
fastapi==0.115.0
uvicorn[standard]==0.30.6
sqlalchemy==2.0.35
psycopg2-binary==2.9.9
pydantic[email]==2.9.2
pydantic-settings==2.5.2
python-dotenv==1.0.1
```

| Library | What for |
|---|---|
| `fastapi` | The web framework: routes, validation, automatic docs |
| `uvicorn` | The server that runs the app |
| `sqlalchemy` | The ORM: maps Python classes to tables |
| `psycopg2-binary` | The driver that connects SQLAlchemy to PostgreSQL |
| `pydantic[email]` | Data validation; the `[email]` extra enables the `EmailStr` type |
| `pydantic-settings` | Configuration from environment variables |
| `python-dotenv` | Loads a `.env` file in development |

Note that every version is **pinned** (`==`). This prevents a library update
from breaking the project by surprise.

## Why `pydantic[email]`

The `users` domain validates e-mails with Pydantic's `EmailStr` type. That type
needs an extra package, installed by `[email]`. Without it, the app fails to
start. This lesson came from a real error in the lab.

## Run outside Docker (optional)

Not required: Lesson 10 brings everything up with Docker. To run on your machine:

```bash
cd monolith-order-system
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

To run this way you also need a reachable PostgreSQL and the `DATABASE_URL`
variable pointing to it. The simplest path is still Docker.

## Check yourself

1. Which library connects SQLAlchemy to PostgreSQL?
2. Why does `[email]` appear next to `pydantic`?
3. What is the benefit of pinning versions with `==`?

## Next lesson

[Lesson 3 — Database](lesson-03-database.md)
