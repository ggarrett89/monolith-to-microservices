# Lesson 5 — Products domain

## Goal

Understand the product catalogue and an important modeling decision: stock does
not live here.

## models.py

```python
class Product(Base):
    __tablename__ = "products"
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String, nullable=False)
    description = Column(String, nullable=True)
    price = Column(Numeric(10, 2), nullable=False)
```

The price uses `Numeric(10, 2)`, not `Float`. Money needs exact precision;
`Float` rounds wrong. `Numeric(10, 2)` stores two-decimal values reliably.

## schemas.py

```python
class ProductCreate(BaseModel):
    name: str
    description: str | None = None
    price: Decimal = Field(gt=0, decimal_places=2)
```

`price` is a `Decimal` with `gt=0` (greater than zero). Pydantic rejects a zero
or negative price before it reaches the business logic.

## The decision: the product has no `stock`

`Product` has name, description, and price, but **no** quantity. The balance
lives in the `inventory` domain (next lesson).

Why: catalogue and stock are different responsibilities. The catalogue changes
when marketing renames a product; the stock changes on every sale. Splitting now
makes the boundary between the two domains clear and prepares the future
extraction into separate services.

## service.py and router.py

They follow the same pattern as the `users` domain: `create_product`,
`get_product`, and `list_products` in the service; `POST /products`,
`GET /products`, and `GET /products/{id}` in the router, with `404` when the
product does not exist.

## Check yourself

1. Why does the price use `Numeric`/`Decimal` instead of `Float`?
2. Where is a product's stock quantity? Why not in `Product`?
3. What happens when you send `price: 0` on creation?

## Next lesson

[Lesson 6 — Inventory domain](lesson-06-inventory-domain.md)
