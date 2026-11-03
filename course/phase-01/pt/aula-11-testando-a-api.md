# Aula 11 — Testando a API

## Objetivo

Exercitar o fluxo completo com `curl`: criar dados, fazer um pedido, conferir os
efeitos e observar a transação compensatória.

Com a aplicação no ar (aula 10), use `BASE=http://localhost:8000`.

## 1. Criar um usuário

```bash
curl -s -X POST $BASE/users \
  -H "Content-Type: application/json" \
  -d '{"name": "Alice", "email": "alice@example.com"}' | python3 -m json.tool
```

Esperado: um objeto com `"id": 1`.

## 2. Criar um produto

```bash
curl -s -X POST $BASE/products \
  -H "Content-Type: application/json" \
  -d '{"name": "Curso de Kubernetes", "price": "99.90"}' | python3 -m json.tool
```

## 3. Criar o estoque do produto

```bash
curl -s -X POST $BASE/inventory \
  -H "Content-Type: application/json" \
  -d '{"product_id": 1, "quantity": 20}' | python3 -m json.tool
```

## 4. Fazer um pedido

```bash
curl -s -X POST $BASE/orders \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1, "product_id": 1, "quantity": 2}' | python3 -m json.tool
```

Esperado: `"status": "CONFIRMED"` e `"total": "199.80"`. Se vier
`400 Payment rejected`, foi a falha simulada de 10% (aula 8): tente de novo.

## 5. Conferir os efeitos

```bash
curl -s $BASE/inventory/1 | python3 -m json.tool      # quantity = 18
curl -s $BASE/payments/user/1 | python3 -m json.tool  # status = APPROVED
```

## 6. Cancelar e ver o estoque voltar

```bash
curl -s -X POST $BASE/orders/1/cancel | python3 -m json.tool   # status = CANCELLED
curl -s $BASE/inventory/1 | python3 -m json.tool               # quantity = 20
```

## 7. Forçar uma falha de pagamento

Edite `app/payments/service.py`:

```python
PAYMENT_FAILURE_RATE = 1.0   # sempre recusa
```

Com o `--reload` (aula 10), a mudança vale na hora. Faça um pedido:

```bash
curl -s -X POST $BASE/orders \
  -H "Content-Type: application/json" \
  -d '{"user_id": 1, "product_id": 1, "quantity": 2}' | python3 -m json.tool
```

Esperado: `400 Payment rejected`. Agora confira o estoque:

```bash
curl -s $BASE/inventory/1 | python3 -m json.tool   # quantity NÃO mudou
```

O estoque intacto é a transação compensatória funcionando: foi reservado e,
diante da recusa, liberado. **Volte `PAYMENT_FAILURE_RATE` para `0.1` ao terminar.**

## Verificação

1. Por que o estoque cai de 20 para 18 após um pedido de 2 unidades?
2. O que acontece com o estoque quando o pagamento é recusado?
3. Qual rota desfaz um pedido e devolve o estoque?

## Próxima aula

[Aula 12 — Exercícios e conclusão](aula-12-exercicios-e-conclusao.md)
