# Aula 5 — Domínio Products

## Objetivo

Entender o catálogo de produtos e uma decisão importante de modelagem: o estoque
não fica aqui.

## models.py

```python
class Product(Base):
    __tablename__ = "products"
    id = Column(Integer, primary_key=True, index=True)
    name = Column(String, nullable=False)
    description = Column(String, nullable=True)
    price = Column(Numeric(10, 2), nullable=False)
```

O preço usa `Numeric(10, 2)`, não `Float`. Dinheiro precisa de precisão exata;
`Float` arredonda errado. `Numeric(10, 2)` guarda valores com duas casas de
forma confiável.

## schemas.py

```python
class ProductCreate(BaseModel):
    name: str
    description: str | None = None
    price: Decimal = Field(gt=0, decimal_places=2)
```

`price` é `Decimal` com `gt=0` (maior que zero). O Pydantic recusa preço zero
ou negativo antes de chegar na regra de negócio.

## A decisão: o produto não tem `stock`

O `Product` tem nome, descrição e preço, mas **não** tem quantidade. O saldo
mora no domínio `inventory` (próxima aula).

Por quê: catálogo e estoque são responsabilidades diferentes. O catálogo muda
quando o marketing renomeia um produto; o estoque muda a cada venda. Separar
agora deixa claro o limite entre os dois domínios e prepara a extração futura
em serviços distintos.

## service.py e router.py

Seguem o mesmo padrão do domínio `users`: `create_product`, `get_product` e
`list_products` no service; `POST /products`, `GET /products` e
`GET /products/{id}` no router, com `404` quando o produto não existe.

## Verificação

1. Por que o preço usa `Numeric`/`Decimal` em vez de `Float`?
2. Onde fica a quantidade em estoque de um produto? Por que não no `Product`?
3. O que acontece ao enviar `price: 0` na criação?

## Próxima aula

[Aula 6 — Domínio Inventory](aula-06-dominio-inventory.md)
