# RFC: Sistema de Webhooks de Notificação de Pedidos

## Metadados

| Campo | Valor |
| --- | --- |
| Autor | Denis Guerra |
| Status | Em revisão |
| Data | 2026-12-24 |
| Revisores | Larissa (Tech Lead), Marcos (Product Manager), Bruno (Engenheiro Pleno, Pedidos), Diego (Engenheiro Sênior, Plataforma), Sofia (Engenheira de Segurança) |
| Documentos relacionados | [PRD](./PRD.md), [FDD](./FDD.md), [ADRs](./adrs/README.md), [Tracker](./TRACKER.md) |

## Resumo executivo (TL;DR)

Propomos notificar clientes B2B por webhook quando o status de um pedido muda. O evento é gravado numa outbox no MySQL, dentro da mesma transação que muda o status. Um worker em processo separado consulta a outbox a cada 2 segundos e envia o evento assinado com HMAC-SHA256.

Se o envio falha, o worker faz até 5 retentativas em cerca de 15 horas. Depois disso, o evento vai para uma DLQ com replay manual. A entrega é at-least-once, e o cliente deduplica pelo `X-Event-Id`. Não há infraestrutura nova.

As decisões da reunião estão fechadas nos ADRs. A revisão precisa se concentrar nas [questões em aberto](#questões-em-aberto), em especial nas de segurança, que não foram discutidas na call.

## Contexto e problema

Atlas Comercial, MaxDistribuição e Nova Cargo pediram formalmente para serem avisadas quando seus pedidos mudam de status. Hoje elas consultam `GET /orders` repetidamente, o que deixa a integração lenta e cara. A Atlas indicou que pode migrar para um concorrente se a entrega não sair até o fim do trimestre (`[09:00] Marcos`). Para esses clientes, qualquer atraso abaixo de 10 segundos já é "tempo real" (`[09:02] Marcos`).

A aplicação não tem eventos, filas nem notificação externa. A mudança de status acontece em `src/modules/orders/order.service.ts`, numa transação que já atualiza o pedido, o histórico e, em algumas transições, o estoque. Qualquer solução precisa registrar o evento sem deixar essa transação refém do cliente.

## Proposta técnica

```mermaid
flowchart LR
    A[API de pedidos] -->|mesma transação| B[(MySQL: pedido + outbox)]
    B -->|polling de 2s| C[Worker]
    C -->|POST assinado| D[Endpoint do cliente]
    C -->|retentativas esgotadas| E[(DLQ)]
    F[ADMIN] -->|replay| E
    E --> B
```

1. **Registro.** A mudança de status grava, na mesma transação, um evento para cada webhook do cliente inscrito naquele status. O payload é um retrato do pedido naquele instante. Se não houver inscrito, nada é gravado.
2. **Envio.** Um worker único, em processo próprio, busca os eventos pendentes por ordem de criação e os envia com limite de 10 segundos por chamada.
3. **Falha.** O worker espera 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas entre as retentativas. Esgotadas as 5, o evento vai para uma tabela de DLQ, de onde um ADMIN pode devolvê-lo à fila.
4. **Segurança.** Só aceitamos URLs HTTPS. Cada endpoint tem sua secret, com rotação e 24 horas de convivência entre a antiga e a nova.
5. **Configuração.** Endpoints REST permitem cadastrar, listar, editar e remover webhooks, trocar a secret e consultar o histórico de entregas.

O módulo segue os padrões atuais do projeto: estrutura de `src/modules`, classes de erro, Zod, Pino e `requireRole`. Contratos, tabelas e fluxos estão no [FDD](./FDD.md).

## Alternativas consideradas

| ID | Alternativa | O que ganharíamos | Trade-off que levou ao descarte |
| --- | --- | --- | --- |
| RFC-ALT-01 | Envio síncrono dentro do `changeStatus` | Nenhuma tabela nem worker | Um cliente lento travaria mudanças de status, e a queda dele obrigaria a desfazer o status ou perder o evento (`[09:04] Bruno`) |
| RFC-ALT-02 | Redis Streams como fila | Fila pronta e reativa | Mais infraestrutura para um time pequeno operar (`[09:07] Larissa`, `[09:07] Diego`) |
| RFC-ALT-03 | Trigger do banco para acionar o worker | Reação mais rápida que o polling | O MySQL não avisa processos externos, e a solução exigiria improviso (`[09:09] Diego`) |
| RFC-ALT-04 | Três tentativas em vez de cinco | Desistência mais rápida | Não cobriria uma manutenção de duas horas (`[09:16] Diego`) |
| RFC-ALT-05 | Entrega exactly-once | Cliente livre de deduplicar | Exige coordenação dos dois lados e é muito mais complexa (`[09:25] Diego`) |

## Questões em aberto

### Levantadas na reunião

- **RFC-OPEN-01: rate limiting de saída.** Um cliente com 50 mudanças em um minuto recebe 50 chamadas. Decidimos observar e implementar se virar problema (`[09:38] Diego`, `[09:39] Larissa`). Falta definir que sinal dispara a decisão.
- **RFC-OPEN-02: permissões do CRUD.** Qualquer papel autenticado pode configurar webhooks "por enquanto", com possível endurecimento depois (`[09:37] Sofia`). Veja também RFC-OPEN-05.
- **RFC-OPEN-03: mais de um worker.** Escalar exige particionar por `order_id` ou usar lock pessimista (`[09:13] Diego`). A abordagem não foi escolhida.
- **RFC-OPEN-04: arquivamento da outbox.** Foi citado um prazo de 30 dias "ou assim", fora desta feature (`[09:08] Diego`). Falta dono e prazo definitivo.

### Identificadas na análise

Estes pontos não foram tratados na call. Surgiram do cruzamento das decisões com o código. Os três primeiros precisam de resposta antes do deploy.

- **RFC-OPEN-05: isolamento entre clientes (derivado).** A reunião assume usuários que representam o cliente (`[09:32] Marcos`), mas o modelo `User` em `prisma/schema.prisma` não tem vínculo com `Customer`. Sem ele, qualquer usuário autenticado gerencia os webhooks de qualquer cliente. **Recomendação:** criar o vínculo antes de liberar o acesso direto aos clientes.
- **RFC-OPEN-06: ADMIN por registro público (derivado).** `POST /auth/register` não exige autenticação e aceita `role: ADMIN`, conforme `src/modules/auth/auth.schemas.ts`. Isso anula a restrição do replay (`[09:36] Sofia`). **Recomendação:** corrigir o registro antes do deploy, em tarefa própria.
- **RFC-OPEN-07: proteção da secret e destino das chamadas (derivado).** Assinar exige a secret original, então ela precisa ser recuperável no banco, e não há decisão sobre cifrá-la. O worker também pode ser induzido a chamar endereços internos por uma URL cadastrada. **Recomendação:** tratar os dois pontos na revisão de segurança da Sofia (`[09:46] Sofia`).
- **RFC-OPEN-08: timestamp fora da assinatura (derivado).** A assinatura cobre só o corpo (`[09:22] Sofia`), mas o `X-Timestamp` existe para detectar replay attack (`[09:44] Diego`). Quem intercepta a chamada pode alterar o header sem invalidar a assinatura. **Recomendação:** avaliar assinar o timestamp junto com o corpo antes de publicar o contrato.
- **RFC-OPEN-09: ordem durante retentativas (derivado).** Se o evento PAID falha e o PROCESSING é entregue logo depois, o cliente os recebe fora de ordem, mesmo com um só worker. **Recomendação:** não bloquear a fila do pedido, documentar o caso e orientar o cliente a ordenar pelo `timestamp` do payload.
- **RFC-OPEN-10: consulta à DLQ (derivado).** O replay recebe o id do evento morto (`[09:35] Diego`), mas nenhum endpoint lista esses ids. **Recomendação:** começar pelo log do worker, que registra o id, e avaliar um endpoint de listagem.

## Impacto e riscos

**Impacto**

- **Banco:** quatro tabelas novas, em migration apenas aditiva.
- **Pedidos:** o `changeStatus` passa a depender da outbox. É a única alteração de comportamento em código existente.
- **Operação:** um segundo processo para implantar e monitorar.
- **Prazo:** três sprints, incluindo pelo menos dois dias úteis para a revisão de segurança (`[09:46] Larissa`, `[09:46] Sofia`).

**Riscos**

| ID | Risco | Mitigação |
| --- | --- | --- |
| RFC-RISK-01 | Falha na outbox bloqueia mudanças de status (`[09:40] Bruno`) | Inserção simples, sem chamada externa, com testes de rollback |
| RFC-RISK-02 | Parada do worker interrompe todas as entregas (derivado) | Eventos ficam na outbox; monitorar a idade do pendente mais antigo |
| RFC-RISK-03 | Cliente não deduplica e processa o evento duas vezes (`[09:25] Sofia`) | Destaque no portal do desenvolvedor (`[09:26] Marcos`) |
| RFC-RISK-04 | Brechas de acesso existentes expõem a feature (derivado) | Resolver RFC-OPEN-06 antes do deploy e RFC-OPEN-05 antes de liberar o acesso aos clientes |

## Decisões relacionadas

- [ADR-001: Outbox no MySQL](./adrs/ADR-001-outbox-no-mysql.md)
- [ADR-002: Worker em processo separado com polling](./adrs/ADR-002-worker-em-processo-separado-com-polling.md)
- [ADR-003: Retry com backoff exponencial e DLQ](./adrs/ADR-003-retry-com-backoff-e-dlq.md)
- [ADR-004: HMAC-SHA256 com secret por endpoint](./adrs/ADR-004-hmac-sha256-com-secret-por-endpoint.md)
- [ADR-005: Entrega at-least-once com X-Event-Id](./adrs/ADR-005-at-least-once-com-x-event-id.md)
- [ADR-006: Reuso dos padrões existentes do projeto](./adrs/ADR-006-reuso-dos-padroes-do-projeto.md)
- [ADR-007: Snapshot do payload na inserção](./adrs/ADR-007-snapshot-do-payload-na-insercao.md)
