# Lesson 12 — Exercises and conclusion

## Goal

Consolidate what you saw and clearly see the problems that the next phases solve.

## Architecture exercise

Answer from the code. The answers are below; try first.

1. Where does stock live, and why is it not inside `Product`?
2. Can you deploy `orders` alone, without shipping `payments`?
3. If `inventory` must scale 10x and `users` does not, what happens?
4. If payment takes 5 seconds, who else is affected?
5. What happens if the process crashes between `reserve_stock` and `release_stock`?

### Answers

1. In the `inventory` domain, in its own table. Catalogue and balance are
   different responsibilities and change for different reasons.
2. No. They are the same process and package; they go up and down together.
3. You must scale the entire monolith, including what does not need it.
4. The whole instance: the call is synchronous and in the same process, so other
   requests wait.
5. Stock stays deducted with no confirmed order. This is the partial failure
   that the Saga pattern solves in Phase 6.

## Practice challenges (optional)

1. Add a `created_at` field to `Order` and expose it in `OrderResponse`.
2. Create `GET /orders/{id}` and return `404` when it does not exist.
3. Make `cancel_order` refuse cancelling an order that is not `CONFIRMED`, with a
   clear message.
4. Write a test that creates a user, product, stock, and order, and checks that
   the balance went down. (The `tests/` folder exists but is empty.)

## What you learned

- To organize an application by domain, with the models/schemas/service/router pattern.
- Why business logic stays out of the HTTP layer.
- How a monolith couples domains through direct calls and a single database.
- What a compensating transaction is, and why, here, it is not durable.

## The problems that remain (on purpose)

| Problem | Where | Solved in |
|---|---|---|
| `orders` calls `inventory` and `payments` directly | `orders/service.py` | Phase 3 (services + REST) |
| Single database for everyone | `database.py` | Phase 4 (database per service) |
| Slow payment blocks everything | synchronous call | Phase 5 (events) |
| Non-durable compensation | `orders/service.py` | Phase 6 (Saga) |
| Only the whole monolith scales | one process | Phase 2 onward (Kubernetes) |

## Conclusion

You built and understood a modular monolith that works and, at the same time,
clearly saw where it hurts. These points are not mistakes: they are the reason
for every next step of the journey. Keep your exercise answers, because the next
phase starts exactly from them.

End of the Phase 1 course.
