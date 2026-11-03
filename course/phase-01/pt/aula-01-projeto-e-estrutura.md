# Aula 1 — Projeto e estrutura

## Objetivo

Conhecer a estrutura de pastas e o padrão de quatro arquivos que todo domínio segue.

## A estrutura

```
monolith-order-system/
├── app/
│   ├── __init__.py
│   ├── main.py            # ponto de entrada; liga tudo
│   ├── database.py        # engine, sessão e Base do SQLAlchemy
│   ├── users/
│   │   ├── models.py      # tabela (SQLAlchemy)
│   │   ├── schemas.py     # entrada e saída (Pydantic)
│   │   ├── service.py     # regra de negócio
│   │   └── router.py      # rotas HTTP
│   ├── products/          # mesmo padrão
│   ├── inventory/         # mesmo padrão
│   ├── orders/            # mesmo padrão
│   └── payments/          # mesmo padrão
├── tests/
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── .env.example
```

## O padrão de quatro arquivos

Cada domínio tem sempre os mesmos quatro arquivos, cada um com um papel:

| Arquivo | Responsabilidade | Conhece HTTP? | Conhece o banco? |
|---|---|---|---|
| `models.py` | A tabela no banco | não | sim |
| `schemas.py` | O formato que entra e sai pela API | não | não |
| `service.py` | A regra de negócio | não | sim (recebe a sessão) |
| `router.py` | As rotas, traduz erro em HTTP | sim | não |

Por que separar assim: a regra de negócio fica em `service.py`, longe do HTTP.
Quando, numa fase futura, um domínio virar um microsserviço, o `service.py` é o
que vai junto quase sem mudança, e só o `router.py` muda de forma.

## O fluxo de uma requisição

```
HTTP  →  router.py  →  service.py  →  models.py  →  PostgreSQL
                 ↑ usa schemas.py para validar entrada e formatar saída
```

## Verificação

1. Em qual arquivo de um domínio fica a regra de negócio?
2. Qual arquivo traduz um erro em um código HTTP (por exemplo, 404)?
3. Por que `schemas.py` não conhece o banco?

## Próxima aula

[Aula 2 — Dependências](aula-02-dependencias.md)
