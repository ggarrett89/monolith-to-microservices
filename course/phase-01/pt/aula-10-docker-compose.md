# Aula 10 — Docker Compose

## Objetivo

Subir a aplicação e o banco juntos, com um comando, e entender o `Dockerfile` e
o `docker-compose.yml`.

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

- `python:3.12-slim`: imagem enxuta.
- `PYTHONUNBUFFERED=1`: os logs aparecem na hora, sem ficar presos num buffer.
- Instala as dependências e depois copia o código. O comando final sobe a
  aplicação com o uvicorn.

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

Pontos importantes:

- **`DATABASE_URL` aponta para `db`.** Dentro do Compose, o nome do serviço
  (`db`) é o endereço do banco. Lembre que em `database.py` essa variável vem do
  ambiente: aqui ela é injetada.
- **`healthcheck` + `depends_on: condition: service_healthy`.** A aplicação só
  inicia depois que o PostgreSQL responde ao `pg_isready`. Sem isso, a aplicação
  subiria antes do banco e quebraria no `create_all`.
- **`volumes` + `--reload`.** O código é montado de fora e o uvicorn recarrega a
  cada alteração. Ótimo para estudar: você muda um arquivo e vê o efeito na hora.

## Subir e verificar

```bash
cd monolith-order-system
docker compose up --build
```

Em outro terminal:

```bash
curl -s http://localhost:8000/health
# {"status":"ok"}
```

A documentação interativa fica em http://localhost:8000/docs.

Para parar: `docker compose down`. Para apagar também os dados do banco:
`docker compose down -v`.

## Verificação

1. Por que a aplicação só sobe depois do `healthcheck` do banco?
2. De onde a aplicação lê o endereço do banco dentro do Compose?
3. Para que servem o volume e a flag `--reload`?

## Próxima aula

[Aula 11 — Testando a API](aula-11-testando-a-api.md)
