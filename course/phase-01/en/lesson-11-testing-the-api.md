# Lesson 11 — Testing the API

## Goal

Exercise the full flow with `curl`: create data, place an order, check the
effects, and watch the compensating transaction.

With the app running (Lesson 10), use `BASE=http://localhost:8000`.

## 1. Create a user

```bash
curl -s -X POST $BASE/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice", "email": "alice@example.com"}' | python3 -m json.tool
```

Expected: an object with `"id": 1`.

## 2. Create a product

```bash
curl -s -X POST $BASE/products \
  -H "Content-Type: application/json" \
  -d '{"name": "Kubernetes Course", "price": "99.90"}' | python3 -m json.tool
```

## 3. Create the product's stock

```bash
curl -s -X POST $BASE/inventory \
  -H "Content-Type: application/json" \
  -d '{"product_id": 1, "quantity": 20}' | python3 -m json.tool
```

## 4. Place an order

```bash
curl -s -X POST $BASE/orders \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1, "product_id": 1, "quantity": 2}' | python3 -m json.tool
```

Expected: `"status": "CONFIRMED"` and `"total": "199.80"`. If you get
`400 Payment rejected`, that was the 10% simulated failure (Lesson 8): try again.

## 5. Check the effects

```bash
curl -s $BASE/inventory/1 | python3 -m json.tool      # quantity = 18
curl -s $BASE/payments/user/1 | python3 -m json.tool  # status = APPROVED
```

## 6. Cancel and watch stock come back

```bash
curl -s -X POST $BASE/orders/1/cancel | python3 -m json.tool   # status = CANCELLED
curl -s $BASE/inventory/1 | python3 -m json.tool               # quantity = 20
```

## 7. Force a payment failure

Edit `app/payments/service.py`:

```python
PAYMENT_FAILURE_RATE = 1.0   # always reject
```

With `--reload` (Lesson 10), the change takes effect immediately. Place an order:

```bash
curl -s -X POST $BASE/orders \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1, "product_id": 1, "quantity": 2}' | python3 -m json.tool
```

Expected: `400 Payment rejected`. Now check the stock:

```bash
curl -s $BASE/inventory/1 | python3 -m json.tool   # quantity did NOT change
```

The untouched stock is the compensating transaction at work: it was reserved
and, on rejection, released. **Set `PAYMENT_FAILURE_RATE` back to `0.1` when done.**

## Check yourself

1. Why does stock drop from 20 to 18 after an order of 2 units?
2. What happens to stock when payment is rejected?
3. Which route undoes an order and gives the stock back?

## Next lesson

[Lesson 12 — Exercises and conclusion](lesson-12-exercises-and-conclusion.md)
