# Lesson 1 — Project and structure

## Goal

Learn the folder layout and the four-file pattern that every domain follows.

## The structure

```
monolith-order-system/
├── app/
│   ├── __init__.py
│   ├── main.py            # entry point; wires everything
│   ├── database.py        # SQLAlchemy engine, session, and Base
│   ├── users/
│   │   ├── models.py      # table (SQLAlchemy)
│   │   ├── schemas.py     # input and output (Pydantic)
│   │   ├── service.py     # business logic
│   │   └── router.py      # HTTP routes
│   ├── products/          # same pattern
│   ├── inventory/         # same pattern
│   ├── orders/            # same pattern
│   └── payments/          # same pattern
├── tests/
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── .env.example
```

## The four-file pattern

Each domain always has the same four files, each with one job:

| File | Responsibility | Knows HTTP? | Knows the DB? |
|---|---|---|---|
| `models.py` | The database table | no | yes |
| `schemas.py` | The shape that enters and leaves the API | no | no |
| `service.py` | The business logic | no | yes (receives the session) |
| `router.py` | The routes; turns errors into HTTP | yes | no |

Why split it this way: the business logic stays in `service.py`, away from HTTP.
When, in a later phase, a domain becomes a microservice, `service.py` is what
moves over almost unchanged, and only `router.py` changes shape.

## A request's path

```
HTTP  →  router.py  →  service.py  →  models.py  →  PostgreSQL
                 ↑ uses schemas.py to validate input and format output
```

## Check yourself

1. Which file of a domain holds the business logic?
2. Which file turns an error into an HTTP status (for example, 404)?
3. Why does `schemas.py` not know the database?

## Next lesson

[Lesson 2 — Dependencies](lesson-02-dependencies.md)
