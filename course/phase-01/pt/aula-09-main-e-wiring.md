# Aula 9 — main.py e a montagem

## Objetivo

Ver como os cinco domínios viram uma única aplicação FastAPI.

## O arquivo

```python
from fastapi import FastAPI
from app.database import Base, engine
from app.inventory.router import router as inventory_router
from app.orders.router import router as orders_router
from app.payments.router import router as payments_router
from app.products.router import router as products_router
from app.users.router import router as users_router

# importa todos os modelos para registrá-los na Base antes do create_all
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

## Os três passos da montagem

**1. Importar os modelos.** Os `import app.*.models` parecem inúteis, mas não
são. Eles fazem o SQLAlchemy registrar cada tabela na `Base` compartilhada. Os
comentários `# noqa: F401` dizem ao linter para não reclamar de "import não
usado".

**2. Criar as tabelas.** `Base.metadata.create_all(bind=engine)` cria no banco
todas as tabelas registradas. Como todos os domínios usam a mesma `Base` (aula
3), uma única chamada cria tudo. Em produção, isso daria lugar a migrações
(Alembic); aqui, `create_all` basta para o laboratório.

**3. Incluir os routers.** Cada `include_router` pendura as rotas de um domínio
na aplicação. É aqui que `/users`, `/products`, `/inventory`, `/orders` e
`/payments` passam a existir.

## Health check

`GET /health` responde `{"status": "ok"}`. É uma rota simples que orquestradores
usam para saber se a aplicação está de pé. Vamos usá-la na aula 10.

## Verificação

1. Por que os `import app.*.models` são necessários, mesmo "sem uso"?
2. O que `Base.metadata.create_all` faz, e por que uma chamada basta?
3. O que `include_router` acrescenta à aplicação?

## Próxima aula

[Aula 10 — Docker Compose](aula-10-docker-compose.md)
