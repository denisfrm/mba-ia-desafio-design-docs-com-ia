# Architectural Decision Records

Decisões arquiteturais do Sistema de Webhooks de Notificação de Pedidos, uma por arquivo, no formato MADR.

| ADR | Decisão | Origem |
| --- | --- | --- |
| [ADR-001](./ADR-001-outbox-no-mysql.md) | Outbox no MySQL, na transação da mudança de status | `[09:06] Diego`, `[09:08] Larissa` |
| [ADR-002](./ADR-002-worker-em-processo-separado-com-polling.md) | Worker em processo separado, com polling de 2 segundos | `[09:10] Larissa`, `[09:11] Diego` |
| [ADR-003](./ADR-003-retry-com-backoff-e-dlq.md) | Retry com backoff exponencial e DLQ em tabela própria | `[09:17] Larissa`, `[09:18] Diego` |
| [ADR-004](./ADR-004-hmac-sha256-com-secret-por-endpoint.md) | HMAC-SHA256 com secret por endpoint e rotação | `[09:22] Sofia` |
| [ADR-005](./ADR-005-at-least-once-com-x-event-id.md) | Entrega at-least-once com `X-Event-Id` | `[09:26] Larissa` |
| [ADR-006](./ADR-006-reuso-dos-padroes-do-projeto.md) | Reuso dos padrões existentes do projeto | `[09:30] Larissa` |
| [ADR-007](./ADR-007-snapshot-do-payload-na-insercao.md) | Snapshot do payload na inserção | `[09:52] Bruno` |

## Convenção

- Nome do arquivo: `ADR-NNN-titulo-em-kebab-case.md`, com numeração sequencial.
- Seções: Status, Contexto, Decisão, Alternativas Consideradas e Consequências.
- Uma decisão aceita não é reescrita. Uma nova decisão a substitui e aponta para ela.
