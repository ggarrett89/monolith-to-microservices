# Aula 3 — Banco de dados

## Objetivo

Entender o `app/database.py`: a conexão, a sessão, a `Base` compartilhada e a
dependência `get_db`.

## O arquivo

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

## Parte por parte

**`DATABASE_URL` vem de variável de ambiente.** Com um valor padrão para a
máquina local. É isso que permite o Docker, e depois o Kubernetes, injetar uma
conexão diferente sem alterar o código.

**`engine`** é a conexão com o PostgreSQL. É criada uma vez e reaproveitada.

**`SessionLocal`** é uma fábrica de sessões. Cada requisição usa uma sessão
própria para falar com o banco. `autocommit=False` significa que nada é gravado
até um `commit` explícito.

**`Base`** é a classe-mãe de todos os modelos. Isto é importante no monólito:
**todos os domínios importam esta mesma `Base`**. Assim, um único objeto de
metadados conhece todas as tabelas, e `Base.metadata.create_all()` (na aula 9)
cria todas de uma vez.

**`get_db`** é uma dependência do FastAPI. A cada requisição ela abre uma
sessão, entrega para a rota com `yield` e, no fim, garante o fechamento com o
`finally`. Isso evita vazamento de conexões.

## Um detalhe que volta nas próximas fases

Uma `Base` única, compartilhada por todos os domínios, é exatamente o que torna
difícil separar os bancos depois. Guarde essa observação: ela é o motivo de uma
etapa inteira na Fase 4 (banco por serviço).

## Verificação

1. De onde vem a `DATABASE_URL` e por que isso é útil?
2. O que acontece com a sessão do banco ao fim de cada requisição?
3. Por que todos os domínios precisam importar a mesma `Base`?

## Próxima aula

[Aula 4 — Domínio Users](aula-04-dominio-users.md)
