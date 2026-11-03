# Lesson 8 — Payments domain

## Goal

Understand the simulated payment gateway, why it fails on purpose, and how that
triggers the compensating transaction in the `orders` domain.

## models.py

```python
class Payment(Base):
    __tablename__ = "payments"
    id = Column(Integer, primary_key=True, index=True)
    user_id = Column(Integer, ForeignKey("users.id"), nullable=False)
    amount = Column(Numeric(10, 2), nullable=False)
    status = Column(String, nullable=False)   # APPROVED | REJECTED
    reason = Column(String, nullable=True)
```

Each payment attempt becomes a row, approved or rejected, with the reason.

## service.py — the simulated gateway

```python
PAYMENT_FAILURE_RATE = 0.1   # 10% rejection

def process_payment(db: Session, user_id: int, amount: Decimal) -> Payment:
    approved = random.random() >= PAYMENT_FAILURE_RATE
    payment = Payment(
        user_id=user_id,
        amount=amount,
        status="APPROVED" if approved else "REJECTED",
        reason=None if approved else "Simulated gateway rejection",
    )
    db.add(payment); db.commit(); db.refresh(payment)
    if not approved:
        raise ValueError(f"Payment rejected: {payment.reason}")
    return payment
```

There is no real gateway. About 10% of the time, `process_payment` raises
`ValueError`. That `ValueError` is exactly what the `except` block in
`create_order` (Lesson 7) catches to release the stock.

The failure rate is exposed on purpose: set it to `1.0` to force a rejection and
watch the compensation happen (see Lesson 11).

## The compensating transaction, end to end

```
reserve_stock        → balance goes down
process_payment      → rejected! raises ValueError
  └── except: release_stock → balance returns to its previous value
```

Result: when payment is rejected, the client gets `400` and the stock stays
intact, as if the order had never started.

## Two limits that matter for later phases

1. **"Reserving" here means deducting.** In `inventory`, `reserve_stock` already
   decreases the real balance. There is no "reserved" state separate from the
   actual balance. In an event-driven architecture (Phase 4), reserving and
   deducting become two distinct moments.
2. **The compensation is not durable.** It only works if the process stays alive
   between reserve and release. If it crashes in between, stock stays deducted
   forever. The Saga pattern (Phase 6) fixes this by making each step durable.

## Check yourself

1. What does `process_payment` do when the sale is rejected?
2. How does that behavior trigger the stock release in `orders`?
3. Why do we say this monolith's compensation is not durable?

## Next lesson

[Lesson 9 — main.py and wiring](lesson-09-main-and-wiring.md)
