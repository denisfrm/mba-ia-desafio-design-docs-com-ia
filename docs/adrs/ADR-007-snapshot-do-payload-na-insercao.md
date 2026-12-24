# ADR-007: Snapshot do payload na inserção

## Status

Aceito. Decidido em `[09:52] Bruno`, a partir da preferência de `[09:52] Larissa`.

## Contexto

Entre a mudança de status e a entrega podem passar segundos ou, com retentativas, mais de 14 horas ([ADR-003](./ADR-003-retry-com-backoff-e-dlq.md)). Nesse intervalo o pedido pode mudar de novo ou até ser removido: `OrderService.delete`, em `src/modules/orders/order.service.ts`, aceita pedidos cancelados. A outbox precisa guardar o conteúdo pronto ou só a referência ao pedido.

## Decisão

Vamos renderizar o payload no momento da inserção e gravá-lo na `webhook_outbox`. O worker envia o que foi gravado, sem reler o pedido.

O payload é enxuto e não inclui os itens. Quem quiser detalhes consulta `GET /orders/:id` (`[09:43] Diego`).

## Alternativas Consideradas

### Guardar só o `order_id` e renderizar no envio

Ocuparia menos espaço e enviaria sempre o dado mais recente. Descartada porque o evento deixaria de refletir o estado do momento da mudança (`[09:52] Larissa`).

## Consequências

**Positivas**

- O evento descreve o pedido como ele estava na mudança de status.
- Todas as retentativas enviam o mesmo conteúdo.
- O envio não depende da existência atual do pedido.

**Negativas**

- A outbox ocupa mais espaço, com cópia do payload por evento e por webhook inscrito.
- Um erro na montagem do payload fica gravado, e corrigir o código não corrige eventos já inseridos.
- O formato do payload vira um contrato que convive com eventos antigos após uma mudança.

**Trade-off:** aceitamos mais armazenamento em troca de eventos fiéis ao momento em que ocorreram.
