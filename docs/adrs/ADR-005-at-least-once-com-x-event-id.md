# ADR-005: Entrega at-least-once com X-Event-Id

## Status

Aceito. Decidido em `[09:26] Larissa`.

## Contexto

Quando o envio termina em timeout, a plataforma não sabe se o cliente processou o evento. O mesmo vale se o worker cair depois de enviar e antes de gravar o resultado. É preciso escolher entre arriscar uma perda e arriscar uma duplicata.

## Decisão

Vamos garantir entrega at-least-once. O cliente pode receber o mesmo evento mais de uma vez e deve estar preparado (`[09:24] Diego`).

- Cada evento recebe um UUID quando entra na outbox, enviado no header `X-Event-Id` (`[09:25] Diego`).
- As retentativas mantêm o mesmo identificador. O replay da DLQ também o mantém (derivado).
- O cliente deduplica pelo `X-Event-Id`.
- Marcos destaca essa responsabilidade no portal do desenvolvedor (`[09:26] Marcos`).

A garantia vale dentro da janela de retentativas do [ADR-003](./ADR-003-retry-com-backoff-e-dlq.md). Depois dela, a entrega depende do replay manual.

## Alternativas Consideradas

### Exactly-once

Livraria o cliente de deduplicar. Descartada porque exige coordenação dos dois lados e é muito mais complexa (`[09:25] Diego`).

### At-most-once

Alternativa plausível, não discutida na reunião. Um único envio, sem retry, nunca duplicaria. Não atende ao problema: qualquer falha momentânea perderia a notificação, e o cliente voltaria a consultar a API.

## Consequências

**Positivas**

- Uma falha momentânea não perde o evento.
- O modelo é conhecido: Stripe e GitHub fazem assim (`[09:25] Diego`).

**Negativas**

- A deduplicação passa a ser responsabilidade do cliente (`[09:25] Sofia`).
- Um cliente que ignore o `X-Event-Id` pode processar a mesma mudança duas vezes.

**Trade-off:** aceitamos duplicatas ocasionais, tratadas pelo cliente, em troca de não perder eventos e manter o sistema simples.
