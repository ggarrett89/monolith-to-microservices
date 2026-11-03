# Lesson 0 — Overview

## Goal

Understand what a modular monolith is, which system we will build, and the
central flow that crosses the domains.

## What a modular monolith is

A **monolith** is an application that runs as a single process and, here, uses a
single database. **Modular** means that inside, the code is split by business
area (domain), each in its own folder.

The five domains of this project:

| Domain | Responsibility |
|---|---|
| `users` | User registration |
| `products` | Product catalogue and prices |
| `inventory` | Stock balance per product |
| `orders` | Create and cancel orders |
| `payments` | Charging (simulated) |

They all live in the same FastAPI process and write to the same PostgreSQL.

## The central flow: creating an order

This is the most important flow of the course, because it is what links the domains:

```
POST /orders
    │
    ├── 1. validate the user       (users domain)
    ├── 2. validate the product    (products domain)
    ├── 3. reserve stock           (inventory domain)
    ├── 4. process payment         (payments domain)
    │        └── rejected? → release the reserved stock
    └── 5. save the order as CONFIRMED
```

Step 4 can fail. When it does, step 3 must be undone. That "undo" is called a
**compensating transaction**, and we will study it closely in Lesson 8.

## Why it is coupled on purpose

The `orders` domain calls the code of `inventory` and `payments` directly. That
couples the three areas: they deploy together, scale together, and depend on the
same database.

This is not a flaw in the course. It is the real starting point. By feeling the
cost of this coupling, you understand why the later phases split everything into
services, use events, and apply the Saga pattern.

## Check yourself

Answer without looking at the code:

1. How many processes and how many databases does this application use?
2. In the order flow, which step can fail and require undoing a previous step?
3. Why do we say `orders`, `inventory`, and `payments` are coupled?

## Next lesson

[Lesson 1 — Project and structure](lesson-01-project-and-structure.md)
