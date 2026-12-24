# Tracker de Rastreabilidade

Cada item com ID nos documentos tem uma linha aqui, com a sua origem na transcrição ou no código.

## Como ler

- **Fonte `TRANSCRICAO`**: a localização traz o horário e quem falou, em [TRANSCRICAO.md](../TRANSCRICAO.md).
- **Fonte `CODIGO`**: a localização traz o caminho do arquivo.
- **Tipo "Derivado"**: a reunião não definiu o item. A localização aponta a fala ou o arquivo que o **motiva**, não que o decide. São propostas sujeitas à revisão.

## Resumo

| Medida | Valor |
| --- | --- |
| Itens rastreados | 184 |
| Fonte `TRANSCRICAO` | 156 (85%) |
| Fonte `CODIGO` | 28 (15%) |
| Itens derivados | 51 |

## Itens

| ID | Documento | Tipo | Conteúdo (resumo) | Fonte | Localização |
| --- | --- | --- | --- | --- | --- |
| ADR-001 | `docs/adrs/ADR-001-outbox-no-mysql.md` | Decisão | Outbox no MySQL, na transação da mudança de status | TRANSCRICAO | `[09:06] Diego`, `[09:08] Larissa` |
| ADR-002 | `docs/adrs/ADR-002-worker-em-processo-separado-com-polling.md` | Decisão | Worker em processo separado, com polling de 2 segundos | TRANSCRICAO | `[09:10] Larissa`, `[09:11] Diego` |
| ADR-003 | `docs/adrs/ADR-003-retry-com-backoff-e-dlq.md` | Decisão | 1 envio e 5 retentativas com backoff; depois, DLQ em tabela própria | TRANSCRICAO | `[09:17] Diego`, `[09:17] Larissa`, `[09:18] Diego` |
| ADR-004 | `docs/adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md` | Decisão | HMAC-SHA256 com secret por endpoint e rotação com 24h de convivência | TRANSCRICAO | `[09:21] Sofia`, `[09:22] Sofia` |
| ADR-005 | `docs/adrs/ADR-005-at-least-once-com-x-event-id.md` | Decisão | Entrega at-least-once com deduplicação por `X-Event-Id` | TRANSCRICAO | `[09:25] Diego`, `[09:26] Larissa` |
| ADR-006 | `docs/adrs/ADR-006-reuso-dos-padroes-do-projeto.md` | Decisão | Reuso máximo dos padrões existentes do projeto | TRANSCRICAO | `[09:30] Larissa` |
| ADR-007 | `docs/adrs/ADR-007-snapshot-do-payload-na-insercao.md` | Decisão | Payload renderizado e gravado na inserção | TRANSCRICAO | `[09:52] Larissa`, `[09:52] Bruno` |
| RFC-ALT-01 | `docs/RFC.md` | Alternativa descartada | Envio síncrono no `changeStatus` | TRANSCRICAO | `[09:04] Bruno`, `[09:06] Diego` |
| RFC-ALT-02 | `docs/RFC.md` | Alternativa descartada | Redis Streams como fila | TRANSCRICAO | `[09:07] Larissa`, `[09:07] Diego` |
| RFC-ALT-03 | `docs/RFC.md` | Alternativa descartada | Trigger do banco para acionar o worker | TRANSCRICAO | `[09:09] Bruno`, `[09:09] Diego` |
| RFC-ALT-04 | `docs/RFC.md` | Alternativa descartada | Três tentativas em vez de cinco | TRANSCRICAO | `[09:16] Bruno`, `[09:16] Diego` |
| RFC-ALT-05 | `docs/RFC.md` | Alternativa descartada | Entrega exactly-once | TRANSCRICAO | `[09:25] Diego` |
| RFC-OPEN-01 | `docs/RFC.md` | Questão em aberto | Rate limiting de saída: observar e decidir depois | TRANSCRICAO | `[09:38] Diego`, `[09:39] Larissa` |
| RFC-OPEN-02 | `docs/RFC.md` | Questão em aberto | Endurecimento futuro das permissões do CRUD | TRANSCRICAO | `[09:37] Sofia` |
| RFC-OPEN-03 | `docs/RFC.md` | Questão em aberto | Como escalar para mais de um worker | TRANSCRICAO | `[09:13] Diego` |
| RFC-OPEN-04 | `docs/RFC.md` | Questão em aberto | Prazo e dono do arquivamento da outbox | TRANSCRICAO | `[09:08] Diego` |
| RFC-OPEN-05 | `docs/RFC.md` | Derivado: Questão em aberto | Usuário sem vínculo com cliente: falta isolamento | CODIGO | `prisma/schema.prisma` |
| RFC-OPEN-06 | `docs/RFC.md` | Derivado: Questão em aberto | Registro público aceita papel ADMIN | CODIGO | `src/modules/auth/auth.schemas.ts` |
| RFC-OPEN-07 | `docs/RFC.md` | Derivado: Questão em aberto | Proteção da secret no banco e chamadas a endereços internos | TRANSCRICAO | `[09:21] Bruno`, `[09:46] Sofia` |
| RFC-OPEN-08 | `docs/RFC.md` | Derivado: Questão em aberto | `X-Timestamp` fora da assinatura | TRANSCRICAO | `[09:22] Sofia`, `[09:44] Diego` |
| RFC-OPEN-09 | `docs/RFC.md` | Derivado: Questão em aberto | Ordem dos eventos durante retentativas | TRANSCRICAO | `[09:12] Diego`, `[09:13] Larissa` |
| RFC-OPEN-10 | `docs/RFC.md` | Derivado: Questão em aberto | Sem endpoint para descobrir os ids da DLQ | TRANSCRICAO | `[09:35] Diego` |
| RFC-RISK-01 | `docs/RFC.md` | Risco | Falha na outbox bloqueia mudanças de status | TRANSCRICAO | `[09:40] Bruno` |
| RFC-RISK-02 | `docs/RFC.md` | Derivado: Risco | Parada do worker interrompe as entregas | TRANSCRICAO | `[09:11] Diego`, `[09:12] Diego` |
| RFC-RISK-03 | `docs/RFC.md` | Risco | Cliente que não deduplica processa duas vezes | TRANSCRICAO | `[09:25] Sofia`, `[09:26] Marcos` |
| RFC-RISK-04 | `docs/RFC.md` | Derivado: Risco | Brechas de acesso existentes expõem a feature | CODIGO | `src/modules/auth/auth.schemas.ts` |
| FDD-OBJ-01 | `docs/FDD.md` | Objetivo | Nenhuma mudança de status sem registro do evento | TRANSCRICAO | `[09:40] Bruno` |
| FDD-OBJ-02 | `docs/FDD.md` | Objetivo | Entrega em menos de 10 segundos | TRANSCRICAO | `[09:02] Marcos` |
| FDD-OBJ-03 | `docs/FDD.md` | Objetivo | Cliente lento ou fora do ar não afeta pedidos | TRANSCRICAO | `[09:04] Bruno` |
| FDD-OBJ-04 | `docs/FDD.md` | Objetivo | Cliente verifica origem e integridade | TRANSCRICAO | `[09:19] Sofia` |
| FDD-OBJ-05 | `docs/FDD.md` | Derivado: Objetivo | Nenhuma dependência nova | TRANSCRICAO | `[09:29] Bruno`, `[09:30] Larissa` |
| FDD-DADOS-01 | `docs/FDD.md` | Modelo de dados | Configuração com url, secret, cliente e estado ativo | TRANSCRICAO | `[09:21] Bruno`, `[09:21] Sofia` |
| FDD-DADOS-02 | `docs/FDD.md` | Modelo de dados | Quatro estados na outbox, com índice por estado e criação | TRANSCRICAO | `[09:08] Diego` |
| FDD-DADOS-03 | `docs/FDD.md` | Modelo de dados | DLQ em tabela separada, com payload, motivo e timestamp | TRANSCRICAO | `[09:18] Diego` |
| FDD-DADOS-04 | `docs/FDD.md` | Modelo de dados | Ids em UUID | TRANSCRICAO | `[09:51] Larissa` |
| FDD-DADOS-05 | `docs/FDD.md` | Derivado: Modelo de dados | Uma linha na outbox por webhook inscrito, com o mesmo `eventId` | TRANSCRICAO | `[09:25] Diego`, `[09:44] Sofia` |
| FDD-DADOS-06 | `docs/FDD.md` | Derivado: Modelo de dados | `payload` como `MediumText` | TRANSCRICAO | `[09:24] Larissa`, `[09:52] Larissa` |
| FDD-DADOS-07 | `docs/FDD.md` | Derivado: Modelo de dados | Sem chave estrangeira, para preservar evidência | TRANSCRICAO | `[09:18] Diego` |
| FDD-DADOS-08 | `docs/FDD.md` | Derivado: Modelo de dados | Remoção de cliente remove seus webhooks em cascata | CODIGO | `src/modules/customers/customer.service.ts` |
| FDD-FLUXO-01 | `docs/FDD.md` | Fluxo | Criação do evento na outbox por `publishWebhookEvent` | TRANSCRICAO | `[09:40] Bruno`, `[09:41] Bruno`, `[09:34] Bruno` |
| FDD-FLUXO-02 | `docs/FDD.md` | Fluxo | Processamento pelo worker em ciclos de 2 segundos; reserva e recuperação são derivadas | TRANSCRICAO | `[09:08] Diego`, `[09:09] Diego` |
| FDD-FLUXO-03 | `docs/FDD.md` | Fluxo | Retentativas com backoff de 1m a 12h | TRANSCRICAO | `[09:17] Diego`, `[09:42] Diego` |
| FDD-FLUXO-04 | `docs/FDD.md` | Fluxo | Passagem para a DLQ | TRANSCRICAO | `[09:15] Diego`, `[09:18] Diego` |
| FDD-FLUXO-05 | `docs/FDD.md` | Fluxo | Replay manual que recoloca na outbox | TRANSCRICAO | `[09:18] Diego`, `[09:36] Sofia` |
| FDD-CONTRATO-01 | `docs/FDD.md` | Contrato | `POST /webhooks` | TRANSCRICAO | `[09:31] Marcos`, `[09:32] Larissa` |
| FDD-CONTRATO-02 | `docs/FDD.md` | Contrato | `GET /webhooks` por cliente | TRANSCRICAO | `[09:33] Bruno` |
| FDD-CONTRATO-03 | `docs/FDD.md` | Contrato | `PATCH /webhooks/:id` | TRANSCRICAO | `[09:33] Bruno` |
| FDD-CONTRATO-04 | `docs/FDD.md` | Contrato | `DELETE /webhooks/:id` | TRANSCRICAO | `[09:33] Bruno` |
| FDD-CONTRATO-05 | `docs/FDD.md` | Contrato | Rotação de secret pela API; o caminho da rota é derivado | TRANSCRICAO | `[09:21] Sofia` |
| FDD-CONTRATO-06 | `docs/FDD.md` | Contrato | `GET /webhooks/:id/deliveries`, últimas 100 | TRANSCRICAO | `[09:34] Marcos` |
| FDD-CONTRATO-07 | `docs/FDD.md` | Contrato | `POST /admin/webhooks/dead-letter/:id/replay` | TRANSCRICAO | `[09:35] Diego`, `[09:36] Larissa` |
| FDD-CONTRATO-08 | `docs/FDD.md` | Contrato | Payload e headers enviados ao cliente | TRANSCRICAO | `[09:43] Diego`, `[09:44] Diego`, `[09:44] Sofia` |
| FDD-CONTRATO-09 | `docs/FDD.md` | Derivado: Contrato | Formato da assinatura e dupla assinatura na rotação | TRANSCRICAO | `[09:20] Sofia`, `[09:21] Sofia` |
| FDD-ERRO-01 | `docs/FDD.md` | Erro | `WEBHOOK_NOT_FOUND` | TRANSCRICAO | `[09:28] Bruno` |
| FDD-ERRO-02 | `docs/FDD.md` | Erro | `WEBHOOK_INVALID_URL` | TRANSCRICAO | `[09:28] Bruno`, `[09:23] Sofia` |
| FDD-ERRO-03 | `docs/FDD.md` | Erro | `WEBHOOK_SECRET_REQUIRED` | TRANSCRICAO | `[09:28] Bruno` |
| FDD-ERRO-04 | `docs/FDD.md` | Derivado: Erro | `WEBHOOK_CUSTOMER_NOT_FOUND` | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-ERRO-05 | `docs/FDD.md` | Derivado: Erro | `WEBHOOK_ROTATION_IN_PROGRESS` | TRANSCRICAO | `[09:21] Sofia` |
| FDD-ERRO-06 | `docs/FDD.md` | Derivado: Erro | `WEBHOOK_INACTIVE` | TRANSCRICAO | `[09:21] Bruno` |
| FDD-ERRO-07 | `docs/FDD.md` | Derivado: Erro | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | TRANSCRICAO | `[09:18] Diego`, `[09:29] Larissa` |
| FDD-ERRO-08 | `docs/FDD.md` | Derivado: Erro | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | TRANSCRICAO | `[09:18] Diego`, `[09:29] Larissa` |
| FDD-ERRO-09 | `docs/FDD.md` | Erro | `WEBHOOK_PAYLOAD_TOO_LARGE`; o nome do código é derivado | TRANSCRICAO | `[09:23] Sofia`, `[09:24] Larissa` |
| FDD-ERRO-10 | `docs/FDD.md` | Erro | `WEBHOOK_DELIVERY_TIMEOUT`; o nome do código é derivado | TRANSCRICAO | `[09:42] Diego` |
| FDD-ERRO-11 | `docs/FDD.md` | Derivado: Erro | `WEBHOOK_DELIVERY_HTTP_ERROR` | TRANSCRICAO | `[09:34] Marcos`, `[09:29] Larissa` |
| FDD-ERRO-12 | `docs/FDD.md` | Derivado: Erro | `WEBHOOK_DELIVERY_NETWORK_ERROR` | TRANSCRICAO | `[09:14] Larissa`, `[09:29] Larissa` |
| FDD-RES-01 | `docs/FDD.md` | Resiliência | Timeout de 10 segundos por chamada | TRANSCRICAO | `[09:42] Diego` |
| FDD-RES-02 | `docs/FDD.md` | Resiliência | Retentativas em 1m, 5m, 30m, 2h e 12h | TRANSCRICAO | `[09:17] Diego`, `[09:17] Larissa` |
| FDD-RES-03 | `docs/FDD.md` | Resiliência | DLQ com replay manual como fallback | TRANSCRICAO | `[09:18] Diego` |
| FDD-RES-04 | `docs/FDD.md` | Resiliência | `X-Event-Id` constante para deduplicação | TRANSCRICAO | `[09:25] Diego` |
| FDD-RES-05 | `docs/FDD.md` | Derivado: Resiliência | Isolamento entre clientes por envio paralelo | TRANSCRICAO | `[09:02] Marcos`, `[09:04] Bruno` |
| FDD-RES-06 | `docs/FDD.md` | Derivado: Resiliência | Recuperação de linhas presas em processamento | TRANSCRICAO | `[09:08] Diego`, `[09:24] Diego` |
| FDD-RES-07 | `docs/FDD.md` | Derivado: Resiliência | Encerramento ordenado do worker | CODIGO | `src/server.ts` |
| FDD-OBS-01 | `docs/FDD.md` | Derivado: Métrica | Latência entre criação e entrega | TRANSCRICAO | `[09:02] Marcos` |
| FDD-OBS-02 | `docs/FDD.md` | Derivado: Métrica | Quantidade e idade dos pendentes | TRANSCRICAO | `[09:07] Bruno` |
| FDD-OBS-03 | `docs/FDD.md` | Derivado: Métrica | Taxa de sucesso e duração por webhook | TRANSCRICAO | `[09:34] Marcos` |
| FDD-OBS-04 | `docs/FDD.md` | Derivado: Métrica | Entradas na DLQ por motivo | TRANSCRICAO | `[09:18] Diego` |
| FDD-OBS-05 | `docs/FDD.md` | Derivado: Métrica | Envios por minuto, por webhook | TRANSCRICAO | `[09:38] Diego`, `[09:39] Diego` |
| FDD-OBS-06 | `docs/FDD.md` | Derivado: Log | Início e parada do worker | CODIGO | `src/server.ts` |
| FDD-OBS-07 | `docs/FDD.md` | Derivado: Log | Entrega com sucesso | TRANSCRICAO | `[09:29] Bruno`, `[09:34] Marcos` |
| FDD-OBS-08 | `docs/FDD.md` | Derivado: Log | Entrega com falha | TRANSCRICAO | `[09:29] Bruno`, `[09:34] Marcos` |
| FDD-OBS-09 | `docs/FDD.md` | Derivado: Log | Evento movido para a DLQ | TRANSCRICAO | `[09:18] Diego` |
| FDD-OBS-10 | `docs/FDD.md` | Log | Quem fez o replay, para auditoria | TRANSCRICAO | `[09:36] Sofia` |
| FDD-OBS-11 | `docs/FDD.md` | Derivado: Tracing | `eventId` como correlação de ponta a ponta | TRANSCRICAO | `[09:25] Diego` |
| FDD-OBS-12 | `docs/FDD.md` | Derivado: Tracing | Ligação com a requisição de origem pelo pedido | CODIGO | `src/middlewares/request-logger.middleware.ts` |
| FDD-INT-01 | `docs/FDD.md` | Integração | `changeStatus` chama `publishWebhookEvent` na transação | TRANSCRICAO | `[09:40] Bruno`, `[09:41] Bruno` |
| FDD-INT-02 | `docs/FDD.md` | Integração | Novas classes de erro `WEBHOOK_*` | CODIGO | `src/shared/errors/http-errors.ts` |
| FDD-INT-03 | `docs/FDD.md` | Integração | Composição do módulo na aplicação | CODIGO | `src/app.ts` |
| FDD-INT-04 | `docs/FDD.md` | Integração | Registro das rotas | CODIGO | `src/routes/index.ts` |
| FDD-INT-05 | `docs/FDD.md` | Derivado: Integração | Redação de secrets no logger | CODIGO | `src/shared/logger/index.ts` |
| FDD-INT-06 | `docs/FDD.md` | Integração | Modelos novos e relação com `Customer` | CODIGO | `prisma/schema.prisma` |
| FDD-INT-07 | `docs/FDD.md` | Integração | Script `npm run worker` | TRANSCRICAO | `[09:11] Larissa` |
| FDD-INT-08 | `docs/FDD.md` | Derivado: Integração | Limpeza das tabelas novas nos testes | CODIGO | `tests/setup.ts` |
| FDD-INT-09 | `docs/FDD.md` | Integração | Error middleware reutilizado sem mudança | CODIGO | `src/middlewares/error.middleware.ts` |
| FDD-INT-10 | `docs/FDD.md` | Integração | `authenticate` e `requireRole` reutilizados | CODIGO | `src/middlewares/auth.middleware.ts` |
| FDD-INT-11 | `docs/FDD.md` | Integração | `validate` reutilizado com schemas do módulo | CODIGO | `src/middlewares/validate.middleware.ts` |
| FDD-INT-12 | `docs/FDD.md` | Integração | Instância própria do Prisma no worker | CODIGO | `src/config/database.ts` |
| FDD-INT-13 | `docs/FDD.md` | Integração | Modelo de inicialização do worker | CODIGO | `src/server.ts` |
| FDD-INT-14 | `docs/FDD.md` | Integração | Validação de ambiente compartilhada | CODIGO | `src/config/env.ts` |
| FDD-INT-15 | `docs/FDD.md` | Integração | Paginação padrão na listagem | CODIGO | `src/shared/http/response.ts` |
| FDD-DEP-01 | `docs/FDD.md` | Dependência | Mesmo MySQL, mesmo Prisma e mesma `DATABASE_URL` | TRANSCRICAO | `[09:11] Diego`, `[09:30] Bruno` |
| FDD-DEP-02 | `docs/FDD.md` | Derivado: Dependência | APIs nativas do Node 20 | CODIGO | `package.json` |
| FDD-DEP-03 | `docs/FDD.md` | Derivado: Compatibilidade | Migration apenas aditiva | CODIGO | `prisma/schema.prisma` |
| FDD-DEP-04 | `docs/FDD.md` | Derivado: Compatibilidade | Rotas existentes sem mudança de contrato | CODIGO | `src/modules/orders/order.routes.ts` |
| FDD-DEP-05 | `docs/FDD.md` | Derivado: Compatibilidade | Ordem de deploy: migration, API, worker | TRANSCRICAO | `[09:06] Diego`, `[09:11] Diego` |
| FDD-DEP-06 | `docs/FDD.md` | Dependência | Revisão de segurança antes do deploy | TRANSCRICAO | `[09:46] Sofia` |
| FDD-AC-01 | `docs/FDD.md` | Critério de aceite | Falha na outbox desfaz a transação | TRANSCRICAO | `[09:40] Bruno` |
| FDD-AC-02 | `docs/FDD.md` | Critério de aceite | Sem inscrito, nenhuma linha na outbox | TRANSCRICAO | `[09:34] Bruno` |
| FDD-AC-03 | `docs/FDD.md` | Critério de aceite | 6 envios nos intervalos definidos e uma linha na DLQ | TRANSCRICAO | `[09:17] Diego`, `[09:17] Larissa` |
| FDD-AC-04 | `docs/FDD.md` | Critério de aceite | Mais de 10 segundos conta como falha | TRANSCRICAO | `[09:42] Diego` |
| FDD-AC-05 | `docs/FDD.md` | Critério de aceite | Assinatura confere sobre o corpo | TRANSCRICAO | `[09:22] Sofia` |
| FDD-AC-06 | `docs/FDD.md` | Critério de aceite | Duas secrets válidas por 24 horas | TRANSCRICAO | `[09:21] Sofia` |
| FDD-AC-07 | `docs/FDD.md` | Critério de aceite | URL sem HTTPS recusada | TRANSCRICAO | `[09:23] Sofia` |
| FDD-AC-08 | `docs/FDD.md` | Critério de aceite | Payload acima de 64KB não é enviado; o destino na DLQ é derivado | TRANSCRICAO | `[09:23] Sofia`, `[09:24] Larissa` |
| FDD-AC-09 | `docs/FDD.md` | Critério de aceite | Replay restrito a ADMIN e auditado | TRANSCRICAO | `[09:36] Sofia`, `[09:36] Larissa` |
| FDD-AC-10 | `docs/FDD.md` | Critério de aceite | Payload não muda depois do evento | TRANSCRICAO | `[09:52] Larissa` |
| FDD-AC-11 | `docs/FDD.md` | Derivado: Critério de aceite | Encerrar o worker não perde evento | TRANSCRICAO | `[09:11] Diego`, `[09:24] Diego` |
| FDD-AC-12 | `docs/FDD.md` | Derivado: Critério de aceite | Cliente lento não atrasa outro cliente | TRANSCRICAO | `[09:02] Marcos`, `[09:04] Bruno` |
| FDD-AC-13 | `docs/FDD.md` | Derivado: Critério de aceite | Replays simultâneos reenfileiram uma só vez | TRANSCRICAO | `[09:18] Diego` |
| FDD-AC-14 | `docs/FDD.md` | Derivado: Critério de aceite | Testes atuais de pedidos continuam passando | CODIGO | `tests/orders.test.ts` |
| FDD-RISK-01 | `docs/FDD.md` | Derivado: Risco | Duas instâncias do worker por engano | TRANSCRICAO | `[09:12] Diego` |
| FDD-RISK-02 | `docs/FDD.md` | Derivado: Risco | Mudanças simultâneas no mesmo pedido, sem lock | CODIGO | `src/modules/orders/order.service.ts` |
| FDD-RISK-03 | `docs/FDD.md` | Risco | Transação do `changeStatus` mais longa | TRANSCRICAO | `[09:04] Bruno` |
| FDD-RISK-04 | `docs/FDD.md` | Derivado: Risco | Cliente lento acumula fila | TRANSCRICAO | `[09:07] Bruno`, `[09:42] Diego` |
| FDD-RISK-05 | `docs/FDD.md` | Derivado: Risco | Registro público com papel ADMIN | CODIGO | `src/modules/auth/auth.schemas.ts` |
| FDD-RISK-06 | `docs/FDD.md` | Risco | Vazamento de secret | TRANSCRICAO | `[09:21] Sofia`, `[09:22] Diego` |
| FDD-RISK-07 | `docs/FDD.md` | Risco | Crescimento da outbox sem arquivamento | TRANSCRICAO | `[09:07] Bruno`, `[09:08] Diego` |
| PRD-OBJ-01 | `docs/PRD.md` | Objetivo | Entrega em menos de 10 segundos | TRANSCRICAO | `[09:02] Marcos` |
| PRD-OBJ-02 | `docs/PRD.md` | Objetivo | Zero mudanças sem evento registrado | TRANSCRICAO | `[09:40] Bruno` |
| PRD-OBJ-03 | `docs/PRD.md` | Derivado: Objetivo | Os três clientes solicitantes com webhook ativo | TRANSCRICAO | `[09:00] Marcos` |
| PRD-OBJ-04 | `docs/PRD.md` | Objetivo | Entrega em três sprints | TRANSCRICAO | `[09:46] Larissa` |
| PRD-OUT-01 | `docs/PRD.md` | Fora de escopo | Alerta por e-mail | TRANSCRICAO | `[09:37] Larissa` |
| PRD-OUT-02 | `docs/PRD.md` | Fora de escopo | Dashboard visual | TRANSCRICAO | `[09:40] Larissa` |
| PRD-OUT-03 | `docs/PRD.md` | Fora de escopo | Rate limiting de saída | TRANSCRICAO | `[09:39] Larissa` |
| PRD-OUT-04 | `docs/PRD.md` | Fora de escopo | Webhooks de entrada | TRANSCRICAO | `[09:02] Marcos` |
| PRD-OUT-05 | `docs/PRD.md` | Fora de escopo | Ordem global entre pedidos | TRANSCRICAO | `[09:13] Larissa`, `[09:14] Marcos` |
| PRD-OUT-06 | `docs/PRD.md` | Fora de escopo | Arquivamento de eventos entregues | TRANSCRICAO | `[09:08] Diego` |
| PRD-FR-01 | `docs/PRD.md` | Requisito Funcional | Cadastrar webhook com URL, cliente e status | TRANSCRICAO | `[09:31] Marcos`, `[09:32] Larissa` |
| PRD-FR-02 | `docs/PRD.md` | Requisito Funcional | Secret gerada pela plataforma e devolvida no cadastro | TRANSCRICAO | `[09:31] Marcos` |
| PRD-FR-03 | `docs/PRD.md` | Requisito Funcional | Listar webhooks de um cliente | TRANSCRICAO | `[09:33] Bruno` |
| PRD-FR-04 | `docs/PRD.md` | Requisito Funcional | Editar webhook | TRANSCRICAO | `[09:33] Bruno` |
| PRD-FR-05 | `docs/PRD.md` | Requisito Funcional | Remover webhook | TRANSCRICAO | `[09:33] Bruno` |
| PRD-FR-06 | `docs/PRD.md` | Requisito Funcional | Filtro de status por webhook | TRANSCRICAO | `[09:33] Marcos` |
| PRD-FR-07 | `docs/PRD.md` | Requisito Funcional | Notificar cada mudança de status inscrita | TRANSCRICAO | `[09:00] Marcos`, `[09:40] Bruno` |
| PRD-FR-08 | `docs/PRD.md` | Requisito Funcional | Conteúdo da notificação, sem itens | TRANSCRICAO | `[09:43] Diego` |
| PRD-FR-09 | `docs/PRD.md` | Requisito Funcional | Notificação reflete o momento da mudança | TRANSCRICAO | `[09:52] Larissa` |
| PRD-FR-10 | `docs/PRD.md` | Requisito Funcional | Até 5 retentativas automáticas | TRANSCRICAO | `[09:17] Diego`, `[09:17] Larissa` |
| PRD-FR-11 | `docs/PRD.md` | Requisito Funcional | Guardar falha definitiva com o motivo | TRANSCRICAO | `[09:18] Diego` |
| PRD-FR-12 | `docs/PRD.md` | Requisito Funcional | Reenvio manual por ADMIN | TRANSCRICAO | `[09:18] Diego`, `[09:36] Larissa` |
| PRD-FR-13 | `docs/PRD.md` | Requisito Funcional | Histórico das últimas 100 entregas | TRANSCRICAO | `[09:34] Marcos` |
| PRD-FR-14 | `docs/PRD.md` | Requisito Funcional | Troca de secret com 24 horas de convivência | TRANSCRICAO | `[09:21] Sofia` |
| PRD-FR-15 | `docs/PRD.md` | Requisito Funcional | Identificar evento e webhook em cada envio | TRANSCRICAO | `[09:25] Diego`, `[09:44] Sofia` |
| PRD-NFR-01 | `docs/PRD.md` | Requisito Não Funcional | Latência menor que 10 segundos | TRANSCRICAO | `[09:02] Marcos` |
| PRD-NFR-02 | `docs/PRD.md` | Requisito Não Funcional | Status e evento atômicos | TRANSCRICAO | `[09:06] Diego`, `[09:40] Bruno` |
| PRD-NFR-03 | `docs/PRD.md` | Requisito Não Funcional | Cliente lento não atrasa pedidos | TRANSCRICAO | `[09:04] Bruno` |
| PRD-NFR-04 | `docs/PRD.md` | Requisito Não Funcional | Garantia at-least-once | TRANSCRICAO | `[09:24] Diego` |
| PRD-NFR-05 | `docs/PRD.md` | Requisito Não Funcional | Assinatura HMAC-SHA256 com secret única | TRANSCRICAO | `[09:22] Sofia` |
| PRD-NFR-06 | `docs/PRD.md` | Restrição | Somente HTTPS | TRANSCRICAO | `[09:23] Sofia` |
| PRD-NFR-07 | `docs/PRD.md` | Restrição | Máximo de 64KB, com erro acima disso | TRANSCRICAO | `[09:24] Larissa` |
| PRD-NFR-08 | `docs/PRD.md` | Restrição | 10 segundos para o cliente responder | TRANSCRICAO | `[09:42] Diego` |
| PRD-NFR-09 | `docs/PRD.md` | Requisito Não Funcional | Configuração autenticada; reenvio só por ADMIN | TRANSCRICAO | `[09:36] Sofia`, `[09:37] Sofia` |
| PRD-NFR-10 | `docs/PRD.md` | Requisito Não Funcional | Auditoria do reenvio manual | TRANSCRICAO | `[09:36] Sofia` |
| PRD-NFR-11 | `docs/PRD.md` | Restrição | Ordem por pedido, com um só worker | TRANSCRICAO | `[09:12] Diego`, `[09:13] Larissa` |
| PRD-DEC-01 | `docs/PRD.md` | Trade-off | Registrar o evento junto com o status | TRANSCRICAO | `[09:06] Diego`, `[09:40] Bruno` |
| PRD-DEC-02 | `docs/PRD.md` | Trade-off | Envio em segundo plano a cada 2 segundos | TRANSCRICAO | `[09:10] Larissa` |
| PRD-DEC-03 | `docs/PRD.md` | Trade-off | Parar após 5 retentativas | TRANSCRICAO | `[09:17] Diego`, `[09:17] Marcos` |
| PRD-DEC-04 | `docs/PRD.md` | Trade-off | Aceitar repetições | TRANSCRICAO | `[09:25] Diego`, `[09:26] Larissa` |
| PRD-DEP-01 | `docs/PRD.md` | Dependência | Revisão de segurança com dois dias úteis | TRANSCRICAO | `[09:46] Sofia` |
| PRD-DEP-02 | `docs/PRD.md` | Dependência | Documentação no portal do desenvolvedor | TRANSCRICAO | `[09:26] Marcos`, `[09:40] Marcos` |
| PRD-DEP-03 | `docs/PRD.md` | Dependência | Usuários que representem cada cliente | TRANSCRICAO | `[09:32] Marcos` |
| PRD-DEP-04 | `docs/PRD.md` | Dependência | Confirmação do prazo com a Atlas | TRANSCRICAO | `[09:47] Marcos` |
| PRD-RISK-01 | `docs/PRD.md` | Risco | Atraso e perda da Atlas | TRANSCRICAO | `[09:00] Marcos` |
| PRD-RISK-02 | `docs/PRD.md` | Risco | Cliente não descarta repetições | TRANSCRICAO | `[09:25] Sofia`, `[09:26] Marcos` |
| PRD-RISK-03 | `docs/PRD.md` | Risco | Vazamento de secret no cliente | TRANSCRICAO | `[09:22] Diego` |
| PRD-RISK-04 | `docs/PRD.md` | Risco | Pico de envios sobrecarrega o cliente | TRANSCRICAO | `[09:38] Diego` |
| PRD-RISK-05 | `docs/PRD.md` | Derivado: Risco | Acesso indevido a webhooks de outro cliente | CODIGO | `src/modules/auth/auth.schemas.ts`, `prisma/schema.prisma` |
| PRD-RISK-06 | `docs/PRD.md` | Risco | Cliente percebe tarde a falha do webhook | TRANSCRICAO | `[09:37] Marcos` |
| PRD-AC-01 | `docs/PRD.md` | Critério de aceite | Webhook recebe só os status escolhidos | TRANSCRICAO | `[09:33] Marcos` |
| PRD-AC-02 | `docs/PRD.md` | Critério de aceite | Chegada em menos de 10 segundos | TRANSCRICAO | `[09:02] Marcos` |
| PRD-AC-03 | `docs/PRD.md` | Critério de aceite | Entrega após duas horas fora do ar | TRANSCRICAO | `[09:16] Diego` |
| PRD-AC-04 | `docs/PRD.md` | Critério de aceite | Reenvio só por ADMIN | TRANSCRICAO | `[09:36] Larissa` |
| PRD-AC-05 | `docs/PRD.md` | Critério de aceite | Cliente confere a assinatura | TRANSCRICAO | `[09:20] Sofia` |
| PRD-AC-06 | `docs/PRD.md` | Critério de aceite | Secret antiga vale por 24 horas | TRANSCRICAO | `[09:21] Sofia` |
| PRD-AC-07 | `docs/PRD.md` | Critério de aceite | Histórico das últimas 100 entregas | TRANSCRICAO | `[09:34] Marcos` |
| PRD-AC-08 | `docs/PRD.md` | Critério de aceite | URL sem HTTPS recusada | TRANSCRICAO | `[09:23] Sofia` |
