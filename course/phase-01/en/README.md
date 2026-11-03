# Course — Phase 1: Modular Monolith

A step-by-step course to build and understand `monolith-order-system`: a
FastAPI + PostgreSQL modular monolith. One lesson per step.

This course teaches the code that already exists in `monolith-order-system/`.
It does not change that code; it explains how and why it was built.

## Who it is for

People who know basic Python and want to learn how an application is organized
by domain, why a monolith couples business areas, and what that costs. It is the
starting point of the monolith → microservices journey.

## Prerequisites

| Tool | What for |
|---|---|
| Docker and Docker Compose | Run the app and the database |
| Python 3.12+ | Read and, optionally, run outside Docker |
| HTTP and JSON basics | Understand the API |
| `curl` and, optionally, `python3 -m json.tool` | Test the API |

No prior FastAPI or SQLAlchemy knowledge is required. The lessons introduce what you need.

## What you will build

An order system with five domains in one process and one database:

```
         browser / curl
               │
               ▼
        ┌──────────────┐
        │   FastAPI    │
        │   MONOLITH   │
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

## Lessons

| # | Lesson | Topic |
|---|---|---|
| 0 | [Overview](lesson-00-overview.md) | Architecture, the order flow, and what a modular monolith is |
| 1 | [Project and structure](lesson-01-project-and-structure.md) | The domain folder layout and the four-file pattern |
| 2 | [Dependencies](lesson-02-dependencies.md) | `requirements.txt`, virtual environment |
| 3 | [Database](lesson-03-database.md) | `database.py`: engine, session, `Base`, `get_db` |
| 4 | [Users domain](lesson-04-users-domain.md) | models, schemas, service, router |
| 5 | [Products domain](lesson-05-products-domain.md) | The catalogue and why stock lives elsewhere |
| 6 | [Inventory domain](lesson-06-inventory-domain.md) | Balance, reserve, and release stock |
| 7 | [Orders domain](lesson-07-orders-domain.md) | The intentional coupling between domains |
| 8 | [Payments domain](lesson-08-payments-domain.md) | Simulated gateway and the compensating transaction |
| 9 | [main.py and wiring](lesson-09-main-and-wiring.md) | How it all becomes one process |
| 10 | [Docker Compose](lesson-10-docker-compose.md) | Run the app with the database |
| 11 | [Testing the API](lesson-11-testing-the-api.md) | Walkthrough with `curl` and Swagger |
| 12 | [Exercises and conclusion](lesson-12-exercises-and-conclusion.md) | Architecture exercise and what comes next |

## How to study

1. Read the lesson before looking at the matching source file.
2. Open the referenced file under `monolith-order-system/` and check it.
3. Do the "check yourself" at the end of each lesson before moving on.
4. Keep your exercise answers: Phase 2 picks them up.

> The goal is not to finish fast. It is to understand why each choice was made.
