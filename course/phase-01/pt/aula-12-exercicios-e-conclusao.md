# Aula 12 — Exercícios e conclusão

## Objetivo

Consolidar o que você viu e enxergar, com clareza, os problemas que as próximas
fases resolvem.

## Exercício de arquitetura

Responda com base no código. As respostas estão logo abaixo; tente primeiro.

1. Onde mora o estoque e por que ele não fica dentro do `Product`?
2. Dá para implantar só o `orders` sem levar junto `payments`?
3. Se o `inventory` precisar escalar 10× e o `users` não, o que acontece?
4. Se o pagamento demora 5 segundos, quem mais é afetado?
5. O que acontece se o processo cair entre `reserve_stock` e `release_stock`?

### Respostas

1. No domínio `inventory`, numa tabela própria. Catálogo e saldo são
   responsabilidades diferentes e mudam por motivos diferentes.
2. Não. São o mesmo processo e o mesmo pacote; sobem e caem juntos.
3. É preciso escalar o monólito inteiro, inclusive o que não precisa.
4. Toda a instância: a chamada é síncrona e no mesmo processo, então outras
   requisições esperam.
5. O estoque fica baixado sem pedido confirmado. É a falha parcial que o padrão
   Saga resolve na Fase 6.

## Desafios práticos (opcionais)

1. Adicione o campo `created_at` ao `Order` e exponha-o no `OrderResponse`.
2. Crie `GET /orders/{id}` e devolva `404` quando não existir.
3. Faça `cancel_order` recusar o cancelamento de um pedido que não esteja
   `CONFIRMED`, com uma mensagem clara.
4. Escreva um teste que crie usuário, produto, estoque e pedido, e verifique que
   o saldo caiu. (A pasta `tests/` existe, mas está vazia.)

## O que você aprendeu

- A organizar uma aplicação por domínios, com o padrão models/schemas/service/router.
- Por que a regra de negócio fica fora da camada HTTP.
- Como um monólito acopla domínios por chamadas diretas e por um banco único.
- O que é uma transação compensatória e por que, aqui, ela não é durável.

## Os problemas que ficam (de propósito)

| Problema | Onde | Resolvido em |
|---|---|---|
| `orders` chama `inventory` e `payments` direto | `orders/service.py` | Fase 3 (serviços + REST) |
| Banco único para todos | `database.py` | Fase 4 (banco por serviço) |
| Pagamento lento trava tudo | chamada síncrona | Fase 5 (eventos) |
| Compensação não durável | `orders/service.py` | Fase 6 (Saga) |
| Escala só o monólito inteiro | um processo | Fase 2 em diante (Kubernetes) |

## Conclusão

Você construiu e entendeu um monólito modular que funciona e, ao mesmo tempo,
viu com clareza onde ele dói. Esses pontos não são erros: são o motivo de cada
passo seguinte da jornada. Guarde as respostas do exercício, porque a próxima
fase começa exatamente por eles.

Fim do curso da Fase 1.
