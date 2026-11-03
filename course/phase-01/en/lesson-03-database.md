# Lesson 3 — Database

## Goal

Understand `app/database.py`: the connection, the session, the shared `Base`,
and the `get_db` dependency.

## The file

```python
import os
from sqlalchemy import create_engine
from sqlalchemy.orm import declarative_base, sessionmaker

DATABASE_URL = os.getenv(
    "DATABASE_URL",
    "postgresql://orders:orders@localhost:5432/orders",
)

engine = create_engine(DATABASE_URL)

SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

Base = declarative_base()

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

## Part by part

**`DATABASE_URL` comes from an environment variable,** with a default for local
machines. This is what lets Docker, and later Kubernetes, inject a different
connection without changing the code.

**`engine`** is the connection to PostgreSQL. It is created once and reused.

**`SessionLocal`** is a session factory. Each request uses its own session to
talk to the database. `autocommit=False` means nothing is written until an
explicit `commit`.

**`Base`** is the parent class of all models. This matters in the monolith:
**every domain imports this same `Base`**. So a single metadata object knows all
the tables, and `Base.metadata.create_all()` (Lesson 9) creates them all at once.

**`get_db`** is a FastAPI dependency. For each request it opens a session, hands
it to the route with `yield`, and guarantees closing it in the `finally`. This
avoids leaking connections.

## A detail that returns in later phases

A single `Base`, shared by all domains, is exactly what makes splitting the
databases hard later. Keep this observation: it is the reason for a whole step
in Phase 4 (database per service).

## Check yourself

1. Where does `DATABASE_URL` come from, and why is that useful?
2. What happens to the database session at the end of each request?
3. Why must every domain import the same `Base`?

## Next lesson

[Lesson 4 — Users domain](lesson-04-users-domain.md)
