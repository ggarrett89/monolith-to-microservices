# Lesson 10 — Docker Compose

## Goal

Bring up the app and the database together, with one command, and understand the
`Dockerfile` and `docker-compose.yml`.

## Dockerfile

```dockerfile
FROM python:3.12-slim
ENV PYTHONUNBUFFERED=1 PYTHONDONTWRITEBYTECODE=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app ./app
EXPOSE 8000
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

- `python:3.12-slim`: a lean image.
- `PYTHONUNBUFFERED=1`: logs appear immediately, not stuck in a buffer.
- Installs dependencies, then copies the code. The final command starts the app
  with uvicorn.

## docker-compose.yml

```yaml
services:
  db:
    image: postgres:16-alpine
    environment:
      POSTGRES_DB: orders
      POSTGRES_USER: orders
      POSTGRES_PASSWORD: orders
    ports: ["5432:5432"]
    volumes: [postgres_data:/var/lib/postgresql/data]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U orders -d orders"]
      interval: 5s
      timeout: 5s
      retries: 10

  app:
    build: .
    environment:
      DATABASE_URL: postgresql://orders:orders@db:5432/orders
    ports: ["8000:8000"]
    depends_on:
      db:
        condition: service_healthy
    volumes: ["./app:/app/app"]
    command: ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000", "--reload"]
```

Key points:

- **`DATABASE_URL` points to `db`.** Inside Compose, the service name (`db`) is
  the database's address. Recall that in `database.py` this variable comes from
  the environment: here it is injected.
- **`healthcheck` + `depends_on: condition: service_healthy`.** The app starts
  only after PostgreSQL answers `pg_isready`. Without it, the app would start
  before the database and break at `create_all`.
- **`volumes` + `--reload`.** The code is mounted from outside, and uvicorn
  reloads on every change. Great for studying: change a file, see the effect
  immediately.

## Bring it up and check

```bash
cd monolith-order-system
docker compose up --build
```

In another terminal:

```bash
curl -s http://localhost:8000/health
# {"status":"ok"}
```

The interactive docs are at http://localhost:8000/docs.

To stop: `docker compose down`. To also delete the database data:
`docker compose down -v`.

## Check yourself

1. Why does the app start only after the database's `healthcheck`?
2. Where does the app read the database address inside Compose?
3. What are the volume and the `--reload` flag for?

## Next lesson

[Lesson 11 — Testing the API](lesson-11-testing-the-api.md)
