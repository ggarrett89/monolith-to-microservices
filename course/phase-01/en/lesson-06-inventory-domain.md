# Lesson 6 — Inventory domain

## Goal

Understand how stock is stored and the two operations the `orders` domain will
use: reserve and release the balance.

## models.py

```python
class Inventory(Base):
    __tablename__ = "inventory"
    id = Column(Integer, primary_key=True, index=True)
    product_id = Column(Integer, ForeignKey("products.id"), unique=True, nullable=False)
    quantity = Column(Integer, nullable=False, default=0)
```

One row per product (`product_id` is unique). `quantity` is the balance.

There is a foreign key to `products.id` but **no ORM relationship** between the
classes. This is intentional: it simulates the future boundary between services.
When `inventory` becomes a microservice, that reference stops being a database
`JOIN` and becomes an API call.

## service.py — reserve and release

The two functions below are the heart of the domain and are called by `orders`.

```python
def reserve_stock(db: Session, product_id: int, quantity: int) -> Inventory:
    inventory = get_inventory_by_product(db, product_id)
    if not inventory:
        raise ValueError(f"No inventory record found for product_id={product_id}")
    if inventory.quantity < quantity:
        raise ValueError(
            f"Insufficient stock: requested={quantity}, available={inventory.quantity}"
        )
    inventory.quantity -= quantity
    db.commit()
    db.refresh(inventory)
    return inventory

def release_stock(db: Session, product_id: int, quantity: int) -> Inventory:
    inventory = get_inventory_by_product(db, product_id)
    if not inventory:
        raise ValueError(f"No inventory record found for product_id={product_id}")
    inventory.quantity += quantity
    db.commit()
    db.refresh(inventory)
    return inventory
```

- `reserve_stock` **decreases** the balance. If there is not enough, it raises
  `ValueError` and nothing changes.
- `release_stock` **gives back** the balance. It undoes a reservation when
  payment fails (Lesson 8) or when an order is cancelled (Lesson 7).

Remember the name `reserve_stock`: in Lesson 8 we discuss why, in this monolith,
"reserving" is actually an immediate deduction.

## router.py

`POST /inventory` creates a product's stock record, `GET /inventory` and
`GET /inventory/{product_id}` read it, and `PATCH /inventory/{product_id}`
adjusts the quantity.

## Check yourself

1. Why is there one stock row per product?
2. What does `reserve_stock` do when the balance is insufficient?
3. Which function undoes a reservation, and in which situations is it called?

## Next lesson

[Lesson 7 — Orders domain](lesson-07-orders-domain.md)
