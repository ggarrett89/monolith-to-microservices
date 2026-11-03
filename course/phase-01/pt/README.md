# Curso — Fase 1: Monólito Modular

Curso passo a passo para construir e entender o `monolith-order-system`: um
monólito modular em FastAPI + PostgreSQL. Uma aula por passo.

Este curso ensina o código que já existe em `monolith-order-system/`. Ele não
altera esse código: explica como e por que ele foi construído.

## Para quem é

Pessoas que sabem o básico de Python e querem aprender como se organiza uma
aplicação por domínios, por que um monólito acopla áreas de negócio e o que
isso custa. É o ponto de partida da jornada monólito → microsserviços.

## Pré-requisitos

| Ferramenta | Para quê |
|---|---|
| Docker e Docker Compose | Rodar a aplicação e o banco |
| Python 3.12+ | Ler e, opcionalmente, rodar fora do Docker |
| Noções de HTTP e JSON | Entender a API |
| `curl` e, opcional, `python3 -m json.tool` | Testar a API |

Não é preciso saber FastAPI nem SQLAlchemy de antemão. As aulas apresentam o necessário.

## O que você vai construir

Um sistema de pedidos com cinco domínios no mesmo processo e no mesmo banco:

```
         navegador / curl
               │
               ▼
        ┌──────────────┐
        │   FastAPI    │
        │   MONÓLITO   │
        │  users       │
        │  products    │
        │  inventory   │
        │  orders      │
        │  payments    │
        └──────┬───────┘
               ▼
        ┌──────────────┐
        │  PostgreSQL  │
        └──────────────┘
```

## Aulas

| # | Aula | Assunto |
|---|---|---|
| 0 | [Visão geral](aula-00-visao-geral.md) | Arquitetura, o fluxo do pedido e o que é um monólito modular |
| 1 | [Projeto e estrutura](aula-01-projeto-e-estrutura.md) | A estrutura de pastas por domínio e o padrão de quatro arquivos |
| 2 | [Dependências](aula-02-dependencias.md) | `requirements.txt`, ambiente virtual |
| 3 | [Banco de dados](aula-03-database.md) | `database.py`: engine, sessão, `Base`, `get_db` |
| 4 | [Domínio Users](aula-04-dominio-users.md) | models, schemas, service e router de usuários |
| 5 | [Domínio Products](aula-05-dominio-products.md) | O catálogo e por que o estoque fica fora dele |
| 6 | [Domínio Inventory](aula-06-dominio-inventory.md) | Saldo, reserva e liberação de estoque |
| 7 | [Domínio Orders](aula-07-dominio-orders.md) | O acoplamento intencional entre domínios |
| 8 | [Domínio Payments](aula-08-dominio-payments.md) | Gateway simulado e a transação compensatória |
| 9 | [main.py e a montagem](aula-09-main-e-wiring.md) | Como tudo é ligado num processo só |
| 10 | [Docker Compose](aula-10-docker-compose.md) | Subir a aplicação com o banco |
| 11 | [Testando a API](aula-11-testando-a-api.md) | Passo a passo com `curl` e o Swagger |
| 12 | [Exercícios e conclusão](aula-12-exercicios-e-conclusao.md) | Exercício de arquitetura e o que vem depois |

## Como estudar

1. Leia a aula antes de olhar o código do arquivo correspondente.
2. Abra o arquivo citado em `monolith-order-system/` e confira.
3. Faça a verificação do fim da aula antes de seguir.
4. Guarde as respostas dos exercícios: elas são retomadas na Fase 2.

> O objetivo não é terminar rápido, e sim entender por que cada escolha foi feita.
