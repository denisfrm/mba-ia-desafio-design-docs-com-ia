# ADR-006: Reuso dos padrões existentes do projeto

## Status

Aceito. Decidido em `[09:30] Larissa`.

## Contexto

O projeto tem convenções estáveis. Cada domínio é um módulo em `src/modules` com controller, service, repository, routes e schemas (`[09:27] Bruno`). Erros, logs e autorização também têm um caminho único. A feature poderia seguir essas convenções ou introduzir as suas.

## Decisão

Vamos tratar webhooks como um módulo igual aos outros, em `src/modules/webhooks` (novo), com reuso máximo do que existe.

| Padrão | Onde está | Uso em webhooks |
| --- | --- | --- |
| Estrutura de módulo | `src/modules/orders/order.routes.ts` e arquivos vizinhos | Mesma divisão de camadas |
| Classes de erro | `src/shared/errors/app-error.ts`, `src/shared/errors/http-errors.ts` | Novas subclasses com código `WEBHOOK_*` (`[09:29] Larissa`) |
| Tratamento de erros | `src/middlewares/error.middleware.ts` | Sem alteração (`[09:29] Bruno`) |
| Validação com Zod | `src/middlewares/validate.middleware.ts` | Schemas próprios do módulo |
| Autorização | `src/middlewares/auth.middleware.ts` | `authenticate` no CRUD e `requireRole` no replay (`[09:36] Larissa`) |
| Logger Pino | `src/shared/logger/index.ts` | Mesmo logger na API e no worker |
| Identificadores | `prisma/schema.prisma` | UUID em todas as tabelas (`[09:51] Larissa`) |

A lógica de envio fica no módulo, em `src/modules/webhooks/webhook.processor.ts` (novo). O arquivo `src/worker.ts` (novo) só inicia o processo (`[09:28] Bruno`).

## Alternativas Consideradas

### Serviço de webhooks separado

Alternativa plausível, não discutida na reunião. Isolaria deploy e escala, mas ficaria fora da transação que a outbox exige ou dependeria do mesmo banco. Também duplicaria autenticação, erros e logs, um custo alto para um time pequeno.

### Injetar o repository de webhooks no `OrderService`

Seguiria a injeção por construtor usada hoje. Preterida em favor de uma função que recebe o `tx`, porque o service de pedidos não precisa do repository inteiro (`[09:41] Diego`).

## Consequências

**Positivas**

- Quem conhece o projeto já sabe navegar no módulo novo.
- Nenhuma dependência nova.
- Os erros do módulo saem no formato que a API já usa.

**Negativas**

- As limitações atuais vêm junto. O projeto não tem biblioteca de métricas nem de tracing, então a observabilidade parte dos logs.
- `NotFoundError` fixa o código `NOT_FOUND`. Para emitir `WEBHOOK_NOT_FOUND`, a classe nova estende `AppError` diretamente.
- Os papéis existentes, ADMIN e OPERATOR, não distinguem um cliente de outro. Esse ponto está em aberto no [RFC](../RFC.md).

**Trade-off:** aceitamos as limitações dos padrões atuais em troca de consistência e de uma entrega em três sprints.
