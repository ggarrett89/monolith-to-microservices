# Aula 7 — Domínio Orders

## Objetivo

Entender o domínio que amarra todos os outros e enxergar, no código, o
acoplamento intencional do monólito.

## O acoplamento começa nos imports

```python
from app.inventory import service as inventory_service
from app.payments import service as payment_service
from app.products import service as product_service
from app.users import service as user_service
```

O `orders` importa e chama diretamente o código de quatro outros domínios. É
isto que os acopla: nada de rede no meio, apenas chamadas de função no mesmo
processo, usando a mesma sessão de banco.

## create_order, passo a passo

```python
def create_order(db: Session, data: OrderCreate) -> Order:
    # 1. valida o usuário
    user = user_service.get_user(db, data.user_id)
    if not user:
        raise ValueError(f"User not found: id={data.user_id}")

    # 2. valida o produto e calcula o total
    product = product_service.get_product(db, data.product_id)
    if not product:
        raise ValueError(f"Product not found: id={data.product_id}")
    total = product.price * data.quantity

    # 3. reserva o estoque (levanta ValueError se faltar)
    inventory_service.reserve_stock(db, data.product_id, data.quantity)

    # 4. processa o pagamento
    try:
        payment_service.process_payment(db, user_id=data.user_id, amount=total)
    except ValueError:
        # transação compensatória: libera o estoque reservado
        inventory_service.release_stock(db, data.product_id, data.quantity)
        raise

    # 5. grava o pedido
    order = Order(..., status="CONFIRMED")
    db.add(order); db.commit(); db.refresh(order)
    return order
```

O ponto central é o passo 4. O estoque já foi baixado no passo 3. Se o
pagamento falhar, é preciso devolver esse estoque, ou o produto some do saldo
sem ter sido vendido. O bloco `except` faz esse desfazer: é a **transação
compensatória**, estudada na próxima aula.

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

Cancelar um pedido também devolve o estoque, reutilizando a mesma
`release_stock`.

## Por que isto é um problema (de propósito)

- Não dá para implantar `orders` sem levar junto `inventory` e `payments`.
- Um pagamento lento trava a mesma instância que atende todo o resto.
- Se o processo cair **entre** o passo 3 e o `release` do passo 4, o estoque
  fica baixado sem pedido. Esse é o problema de falha parcial que o padrão Saga
  resolve numa fase futura.

## Verificação

1. O que torna `orders` acoplado aos outros domínios?
2. Por que o estoque é liberado quando o pagamento falha?
3. Que problema surge se a aplicação cair logo após reservar o estoque?

## Próxima aula

[Aula 8 — Domínio Payments](aula-08-dominio-payments.md)
