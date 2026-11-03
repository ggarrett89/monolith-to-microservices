# Aula 0 — Visão geral

## Objetivo

Entender o que é um monólito modular, qual sistema vamos construir e qual o
fluxo central que atravessa os domínios.

## O que é um monólito modular

Um **monólito** é uma aplicação que roda como um único processo e, aqui,
usa um único banco de dados. **Modular** quer dizer que, por dentro, o código
é separado por áreas de negócio (domínios), cada uma na sua pasta.

Os cinco domínios deste projeto:

| Domínio | Responsabilidade |
|---|---|
| `users` | Cadastro de usuários |
| `products` | Catálogo de produtos e preços |
| `inventory` | Saldo de estoque por produto |
| `orders` | Criação e cancelamento de pedidos |
| `payments` | Cobrança (simulada) |

Todos moram no mesmo processo FastAPI e gravam no mesmo PostgreSQL.

## O fluxo central: criar um pedido

É o fluxo mais importante do curso, porque é ele que liga os domínios:

```
POST /orders
    │
    ├── 1. valida o usuário        (domínio users)
    ├── 2. valida o produto        (domínio products)
    ├── 3. reserva o estoque       (domínio inventory)
    ├── 4. processa o pagamento    (domínio payments)
    │        └── recusado? → libera o estoque reservado
    └── 5. grava o pedido como CONFIRMED
```

O passo 4 pode falhar. Quando falha, o passo 3 precisa ser desfeito. Essa
"volta atrás" se chama **transação compensatória**, e vamos vê-la de perto na
aula 8.

## Por que de propósito acoplado

O domínio `orders` chama diretamente o código de `inventory` e de `payments`.
Isso acopla as três áreas: elas sobem juntas, escalam juntas e dependem do
mesmo banco.

Isso não é um defeito do curso. É o ponto de partida real. Ao sentir na prática
o custo desse acoplamento, você entende por que, nas fases seguintes, separamos
tudo em serviços, usamos eventos e aplicamos o padrão Saga.

## Verificação

Responda sem olhar o código:

1. Quantos processos e quantos bancos esta aplicação usa?
2. No fluxo do pedido, qual passo pode falhar e exigir desfazer um passo anterior?
3. Por que dizemos que `orders`, `inventory` e `payments` estão acoplados?

## Próxima aula

[Aula 1 — Projeto e estrutura](aula-01-projeto-e-estrutura.md)
