# Lesson 9 — main.py and wiring

## Goal

See how the five domains become a single FastAPI application.

## The file

```python
from fastapi import FastAPI
from app.database import Base, engine
from app.inventory.router import router as inventory_router
from app.orders.router import router as orders_router
from app.payments.router import router as payments_router
from app.products.router import router as products_router
from app.users.router import router as users_router

# import all models so they register on Base before create_all
import app.users.models       # noqa: F401
import app.products.models    # noqa: F401
import app.inventory.models   # noqa: F401
import app.orders.models      # noqa: F401
import app.payments.models    # noqa: F401

Base.metadata.create_all(bind=engine)

app = FastAPI(title="Order Management System", version="0.1.0")

app.include_router(users_router)
app.include_router(products_router)
app.include_router(inventory_router)
app.include_router(orders_router)
app.include_router(payments_router)

@app.get("/health", tags=["Health"])
def health():
    return {"status": "ok"}
```

## The three wiring steps

**1. Import the models.** The `import app.*.models` lines look useless, but they
are not. They make SQLAlchemy register each table on the shared `Base`. The
`# noqa: F401` comments tell the linter not to complain about an "unused import".

**2. Create the tables.** `Base.metadata.create_all(bind=engine)` creates every
registered table in the database. Since all domains share the same `Base`
(Lesson 3), a single call creates everything. In production this would be
replaced by migrations (Alembic); here, `create_all` is enough for the lab.

**3. Include the routers.** Each `include_router` attaches a domain's routes to
the app. This is where `/users`, `/products`, `/inventory`, `/orders`, and
`/payments` come into existence.

## Health check

`GET /health` returns `{"status": "ok"}`. It is a simple route that orchestrators
use to know whether the app is up. We will use it in Lesson 10.

## Check yourself

1. Why are the `import app.*.models` lines needed, even when "unused"?
2. What does `Base.metadata.create_all` do, and why is one call enough?
3. What does `include_router` add to the application?

## Next lesson

[Lesson 10 — Docker Compose](lesson-10-docker-compose.md)
