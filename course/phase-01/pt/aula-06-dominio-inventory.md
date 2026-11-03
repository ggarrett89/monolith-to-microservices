# Aula 6 — Domínio Inventory

## Objetivo

Entender como o estoque é guardado e as duas operações que o domínio `orders`
vai usar: reservar e liberar saldo.

## models.py

```python
class Inventory(Base):
    __tablename__ = "inventory"
    id = Column(Integer, primary_key=True, index=True)
    product_id = Column(Integer, ForeignKey("products.id"), unique=True, nullable=False)
    quantity = Column(Integer, nullable=False, default=0)
```

Uma linha por produto (`product_id` é único). `quantity` é o saldo.

Há uma chave estrangeira para `products.id`, mas **sem relacionamento ORM**
entre as classes. Isso é intencional: simula a futura fronteira entre serviços.
Quando `inventory` virar um microsserviço, essa referência deixa de ser um
`JOIN` no banco e passa a ser uma chamada de API.

## service.py — reservar e liberar

As duas funções abaixo são o coração do domínio e são chamadas pelo `orders`.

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

- `reserve_stock` **diminui** o saldo. Se não houver o bastante, levanta
  `ValueError` e nada muda.
- `release_stock` **devolve** o saldo. É o que desfaz uma reserva quando o
  pagamento falha (aula 8) ou quando um pedido é cancelado (aula 7).

Guarde o nome `reserve_stock`: na aula 8 vamos discutir por que, neste monólito,
"reservar" é na verdade uma baixa imediata.

## router.py

`POST /inventory` cria o registro de estoque de um produto, `GET /inventory` e
`GET /inventory/{product_id}` consultam, e `PATCH /inventory/{product_id}`
ajusta a quantidade.

## Verificação

1. Por que existe uma linha de estoque por produto?
2. O que `reserve_stock` faz quando o saldo é insuficiente?
3. Qual função desfaz uma reserva, e em quais situações ela é chamada?

## Próxima aula

[Aula 7 — Domínio Orders](aula-07-dominio-orders.md)
