# ADR-001: Outbox no MySQL

## Status

Aceito. Decidido em `[09:08] Larissa`.

## Contexto

Três clientes B2B querem saber quando o status dos seus pedidos muda (`[09:00] Marcos`). A mudança acontece em `OrderService.changeStatus`, em `src/modules/orders/order.service.ts`. Numa única transação, o método atualiza o pedido, grava o histórico e, conforme a transição, ajusta o estoque.

Duas exigências puxam em direções opostas:

- O status não pode mudar sem que o evento saia (`[09:40] Bruno`).
- Um cliente lento ou fora do ar não pode travar nem desfazer a mudança de status (`[09:04] Bruno`).

## Decisão

Vamos usar o padrão outbox no MySQL que já existe. A transação do `changeStatus` também insere o evento na tabela `webhook_outbox`. Um processo separado lê a tabela e faz as chamadas HTTP ([ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md)).

- Commit da transação registra o evento. Rollback descarta o evento junto (`[09:06] Diego`).
- Falha ao inserir na outbox desfaz a mudança de status (`[09:40] Bruno`).
- O `order.service` chama a função `publishWebhookEvent(tx, order, fromStatus, toStatus)`, que recebe o client da transação atual (`[09:41] Bruno`).
- O filtro de status inscritos roda na inserção. Se nenhum webhook do cliente quer aquele status, nenhuma linha é gravada (`[09:34] Bruno`).

## Alternativas Consideradas

### Chamada HTTP síncrona no `changeStatus`

Dispensaria tabela e worker. Descartada porque colocaria a latência do cliente dentro de uma transação já pesada, e a queda dele obrigaria a escolher entre desfazer o status e perder o evento (`[09:04] Bruno`).

### Redis Streams

Entregaria uma fila pronta. Descartada porque exige subir e operar mais infraestrutura, o que é excessivo para um time pequeno (`[09:07] Larissa`, `[09:07] Diego`). Há ainda um custo que a outbox não tem: a gravação no Redis fica fora da transação do MySQL.

## Consequências

**Positivas**

- Status e evento são atômicos, sem coordenação entre sistemas.
- Nenhuma infraestrutura nova para operar.
- A disponibilidade do cliente não afeta a operação de pedidos.

**Negativas**

- A transação do `changeStatus` ganha uma consulta e uma inserção.
- Um defeito na inserção da outbox bloqueia mudanças de status.
- A tabela cresce com o uso. O arquivamento das linhas entregues, estimado em 30 dias, ficou fora desta feature (`[09:08] Diego`).

**Trade-off:** aceitamos mais carga no MySQL e o acoplamento do pedido à outbox em troca de nunca mudar um status sem registrar o evento.
