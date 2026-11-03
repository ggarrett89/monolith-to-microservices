# Aula 8 — Domínio Payments

## Objetivo

Entender o gateway de pagamento simulado, por que ele falha de propósito e como
isso ativa a transação compensatória do domínio `orders`.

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

Cada tentativa de pagamento vira uma linha, aprovada ou recusada, com o motivo.

## service.py — o gateway simulado

```python
PAYMENT_FAILURE_RATE = 0.1   # 10% de recusa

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

Não há gateway de verdade. Em cerca de 10% das vezes, `process_payment` levanta
`ValueError`. Esse `ValueError` é justamente o que o bloco `except` do
`create_order` (aula 7) captura para liberar o estoque.

A taxa de falha fica exposta de propósito: dá para colocar `1.0` para forçar a
recusa e observar a compensação acontecer (veja a aula 11).

## A transação compensatória, ponta a ponta

```
reserve_stock        → saldo diminui
process_payment      → recusado! levanta ValueError
  └── except: release_stock → saldo volta ao valor anterior
```

Resultado: quando o pagamento é recusado, o cliente recebe `400` e o estoque
fica intacto, como se o pedido nunca tivesse começado.

## Dois limites importantes para as próximas fases

1. **"Reservar" aqui é baixar.** No `inventory`, `reserve_stock` já diminui o
   saldo de verdade. Não existe um estado "reservado" separado do saldo real.
   Numa arquitetura de eventos (Fase 4), reservar e baixar passam a ser dois
   momentos distintos.
2. **A compensação não é durável.** Ela só funciona se o processo continuar
   vivo entre reservar e liberar. Se ele cair no meio, o estoque fica baixado
   para sempre. O padrão Saga (Fase 6) resolve isso tornando cada passo durável.

## Verificação

1. O que `process_payment` faz quando a venda é recusada?
2. Como esse comportamento aciona a liberação do estoque em `orders`?
3. Por que dizemos que a compensação deste monólito não é durável?

## Próxima aula

[Aula 9 — main.py e a montagem](aula-09-main-e-wiring.md)
