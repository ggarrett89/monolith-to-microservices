# Lesson 7 — Orders domain

## Goal

Understand the domain that ties all the others together, and see, in the code,
the monolith's intentional coupling.

## The coupling starts in the imports

```python
from app.inventory import service as inventory_service
from app.payments import service as payment_service
from app.products import service as product_service
from app.users import service as user_service
```

`orders` imports and calls the code of four other domains directly. This is what
couples them: no network in between, just function calls in the same process,
using the same database session.

## create_order, step by step

```python
def create_order(db: Session, data: OrderCreate) -> Order:
    # 1. validate the user
    user = user_service.get_user(db, data.user_id)
    if not user:
        raise ValueError(f"User not found: id={data.user_id}")

    # 2. validate the product and compute the total
    product = product_service.get_product(db, data.product_id)
    if not product:
        raise ValueError(f"Product not found: id={data.product_id}")
    total = product.price * data.quantity

    # 3. reserve stock (raises ValueError if insufficient)
    inventory_service.reserve_stock(db, data.product_id, data.quantity)

    # 4. process payment
    try:
        payment_service.process_payment(db, user_id=data.user_id, amount=total)
    except ValueError:
        # compensating transaction: release the reserved stock
        inventory_service.release_stock(db, data.product_id, data.quantity)
        raise

    # 5. save the order
    order = Order(..., status="CONFIRMED")
    db.add(order); db.commit(); db.refresh(order)
    return order
```

The key point is step 4. Stock was already deducted in step 3. If payment fails,
that stock must be given back, or the product disappears from the balance
without being sold. The `except` block does that undo: it is the **compensating
transaction**, studied in the next lesson.

## cancel_order

```python
def cancel_order(db: Session, order_id: int) -> Order:
    order = get_order(db, order_id)
    if not order:
        raise ValueError(f"Order not found: id={order_id}")
    if order.status == "CANCELLED":
        raise ValueError("Order is already cancelled")
    inventory_service.release_stock(db, order.product_id, order.quantity)
    order.status = "CANCELLED"
    db.commit(); db.refresh(order)
    return order
```

Cancelling an order also gives the stock back, reusing the same `release_stock`.

## Why this is a problem (on purpose)

- You cannot deploy `orders` without also shipping `inventory` and `payments`.
- A slow payment blocks the same instance that serves everything else.
- If the process crashes **between** step 3 and the `release` in step 4, stock
  stays deducted with no order. This is the partial-failure problem that the
  Saga pattern solves in a later phase.

## Check yourself

1. What makes `orders` coupled to the other domains?
2. Why is stock released when payment fails?
3. What problem arises if the app crashes right after reserving stock?

## Next lesson

[Lesson 8 — Payments domain](lesson-08-payments-domain.md)
