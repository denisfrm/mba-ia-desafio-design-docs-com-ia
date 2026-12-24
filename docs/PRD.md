# PRD: Sistema de Webhooks de Notificação de Pedidos

## Resumo e contexto da feature

O OMS vai avisar os clientes B2B, por webhook, sempre que o status de um pedido deles mudar. O cliente cadastra uma URL, escolhe os status que quer acompanhar e passa a receber cada mudança em segundos, sem consultar a API.

A feature é só de saída: a plataforma envia, o cliente recebe. A proposta técnica está no [RFC](./RFC.md), e a especificação de implementação, no [FDD](./FDD.md).

## Problema e motivação

Hoje, para saber se um pedido mudou, o cliente consulta `GET /orders` de tempos em tempos. Isso deixa a integração lenta e cara para ele (`[09:00] Marcos`).

Três clientes fizeram um pedido formal: Atlas Comercial, MaxDistribuição e Nova Cargo. A Atlas indicou que pode migrar para um concorrente se a entrega não sair até o fim do trimestre (`[09:00] Marcos`), e espera a feature para o fim de novembro (`[09:45] Marcos`).

## Público-alvo e cenários de uso

| Público | Necessidade |
| --- | --- |
| Clientes B2B e suas equipes de integração | Saber da mudança de status sem consultar a API |
| Operação interna com papel ADMIN | Reprocessar notificações que falharam |

**Cenários**

1. **Acompanhar só o que importa.** Um cliente quer saber apenas quando o pedido é enviado e entregue. Cadastra a URL com os status SHIPPED e DELIVERED e não recebe os demais.
2. **Manutenção planejada.** O sistema do cliente fica duas horas fora do ar. As notificações são reenviadas sozinhas quando ele volta.
3. **Investigar uma falha.** O cliente consulta o histórico e vê o que foi enviado, o que o sistema dele respondeu e em quanto tempo.
4. **Trocar uma secret vazada.** O cliente gera uma nova e tem 24 horas para atualizar os sistemas dele, sem perder notificações.
5. **Recuperar uma falha definitiva.** Um ADMIN reenvia o evento depois que o cliente corrige o problema.

## Objetivos e métricas de sucesso

| ID | Objetivo | Métrica | Meta |
| --- | --- | --- | --- |
| PRD-OBJ-01 | Notificar em "tempo real" | Tempo entre a mudança de status e a entrega, para endpoint disponível | Menos de 10 segundos (`[09:02] Marcos`) |
| PRD-OBJ-02 | Não perder mudanças | Mudanças de status com webhook inscrito e sem evento registrado | Zero (`[09:40] Bruno`) |
| PRD-OBJ-03 | Atender quem pediu | Clientes solicitantes com webhook ativo | 3 de 3 (derivado) |
| PRD-OBJ-04 | Cumprir o prazo | Duração do desenvolvimento, com a revisão de segurança | 3 sprints (`[09:46] Larissa`) |

## Escopo

### Incluído

- Cadastro, listagem, edição e remoção de webhooks por API.
- Escolha dos status que cada webhook recebe.
- Envio assinado, com retentativas automáticas.
- Troca de secret com período de convivência.
- Histórico de entregas.
- Reprocessamento manual de falhas definitivas por ADMIN.

### Fora de escopo

| ID | Item | Situação | Origem |
| --- | --- | --- | --- |
| PRD-OUT-01 | Alerta por e-mail quando o webhook falha repetidamente | Adiado: talvez na próxima fase, depois de medir o impacto | `[09:37] Larissa` |
| PRD-OUT-02 | Dashboard visual para o cliente | Descartado nesta entrega: projeto separado do time de frontend | `[09:40] Larissa` |
| PRD-OUT-03 | Rate limiting de saída | Adiado: observar e decidir depois | `[09:39] Larissa` |
| PRD-OUT-04 | Webhooks de entrada, do cliente para a plataforma | Descartado: os clientes só querem receber | `[09:02] Marcos` |
| PRD-OUT-05 | Garantia de ordem global entre pedidos | Descartado: limitação conhecida, que os clientes não pediram | `[09:13] Larissa` |
| PRD-OUT-06 | Arquivamento de eventos já entregues | Adiado: fora desta feature | `[09:08] Diego` |

## Requisitos funcionais

| ID | Requisito |
| --- | --- |
| PRD-FR-01 | O cliente cadastra um webhook informando a URL, o cliente dono e os status que quer receber |
| PRD-FR-02 | A plataforma gera a secret e a devolve no cadastro |
| PRD-FR-03 | O cliente lista os webhooks de um cliente |
| PRD-FR-04 | O cliente edita um webhook |
| PRD-FR-05 | O cliente remove um webhook |
| PRD-FR-06 | Cada webhook recebe só os status que escolheu |
| PRD-FR-07 | Toda mudança de status de um pedido gera uma notificação para cada webhook inscrito naquele status |
| PRD-FR-08 | A notificação traz o identificador do evento, o tipo, o momento, o pedido, o status anterior, o novo, o cliente e o valor total, sem os itens |
| PRD-FR-09 | A notificação reflete o pedido no momento da mudança, mesmo que ele mude depois |
| PRD-FR-10 | Se a entrega falha, a plataforma tenta de novo até 5 vezes, em 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas |
| PRD-FR-11 | Esgotadas as retentativas, o evento é guardado com o motivo da falha |
| PRD-FR-12 | Um ADMIN reenvia manualmente um evento guardado |
| PRD-FR-13 | O cliente consulta as últimas 100 entregas de um webhook, com resultado, conteúdo enviado, resposta e tempo de resposta |
| PRD-FR-14 | O cliente troca a secret pela API, e a antiga continua válida por 24 horas |
| PRD-FR-15 | Cada notificação identifica o evento e o webhook de origem, para o cliente descartar repetições e distinguir cadastros |

## Requisitos não funcionais

| ID | Requisito |
| --- | --- |
| PRD-NFR-01 | **Latência:** a notificação sai em menos de 10 segundos para endpoint disponível |
| PRD-NFR-02 | **Consistência:** o status e o evento são gravados juntos ou nenhum dos dois é |
| PRD-NFR-03 | **Isolamento:** um cliente lento ou fora do ar não atrasa mudanças de status |
| PRD-NFR-04 | **Garantia de entrega:** at-least-once; o cliente pode receber o mesmo evento mais de uma vez |
| PRD-NFR-05 | **Autenticidade:** cada notificação é assinada com HMAC-SHA256, com secret única por webhook |
| PRD-NFR-06 | **Transporte:** só são aceitas URLs HTTPS |
| PRD-NFR-07 | **Tamanho:** uma notificação tem no máximo 64KB; acima disso, é registrada como erro e não é enviada |
| PRD-NFR-08 | **Tempo limite:** o cliente tem 10 segundos para responder |
| PRD-NFR-09 | **Acesso:** a configuração exige usuário autenticado; o reenvio manual exige ADMIN |
| PRD-NFR-10 | **Auditoria:** todo reenvio manual registra quem o fez |
| PRD-NFR-11 | **Ordem:** os eventos de um mesmo pedido saem na ordem em que ocorreram, enquanto houver um só worker. Durante retentativas a ordem pode mudar (RFC-OPEN-09) |

## Decisões e trade-offs principais

| ID | Decisão | O que ganhamos | O que aceitamos |
| --- | --- | --- | --- |
| PRD-DEC-01 | Registrar o evento junto com o status ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md)) | Nenhuma mudança sem notificação registrada | Uma falha no registro impede a mudança de status |
| PRD-DEC-02 | Enviar em segundo plano, a cada 2 segundos ([ADR-002](./adrs/ADR-002-worker-em-processo-separado-com-polling.md)) | A operação de pedidos não depende do cliente | Até 2 segundos a mais no envio |
| PRD-DEC-03 | Parar após 5 retentativas ([ADR-003](./adrs/ADR-003-retry-com-backoff-e-dlq.md)) | Cobertura de quase 15 horas de indisponibilidade | Depois disso, o reenvio é manual |
| PRD-DEC-04 | Aceitar repetições ([ADR-005](./adrs/ADR-005-at-least-once-com-x-event-id.md)) | Entrega confiável com um sistema simples | O cliente precisa descartar repetidos |

## Dependências

| ID | Dependência |
| --- | --- |
| PRD-DEP-01 | Revisão de segurança da Sofia antes do deploy, com pelo menos dois dias úteis |
| PRD-DEP-02 | Documentação de integração no portal do desenvolvedor, sob responsabilidade do Marcos |
| PRD-DEP-03 | Usuários da plataforma que representem cada cliente. O modelo atual não tem esse vínculo (RFC-OPEN-05) |
| PRD-DEP-04 | Confirmação do prazo com a Atlas pelo Marcos |

## Riscos e mitigação

| ID | Risco | Probabilidade | Impacto | Mitigação |
| --- | --- | --- | --- | --- |
| PRD-RISK-01 | A entrega atrasa e a Atlas migra para o concorrente | Média | Alto | Escopo enxuto, três sprints já com a revisão de segurança e prazo confirmado com o cliente |
| PRD-RISK-02 | O cliente não descarta repetições e processa a mesma mudança duas vezes | Média | Médio | Destaque no portal do desenvolvedor e identificador único por evento |
| PRD-RISK-03 | Uma secret vaza do lado do cliente | Média | Alto | Secret única por webhook e troca com 24 horas de convivência |
| PRD-RISK-04 | Um pico de mudanças sobrecarrega o sistema do cliente | Baixa | Médio | Acompanhar o volume por webhook e decidir sobre o limite de saída (RFC-OPEN-01) |
| PRD-RISK-05 | Um usuário acessa webhooks de outro cliente, ou se registra como ADMIN (derivado) | Alta | Alto | Resolver RFC-OPEN-06 antes do deploy e RFC-OPEN-05 antes de liberar o acesso aos clientes |
| PRD-RISK-06 | O cliente só percebe tarde que o webhook dele está falhando | Média | Médio | Histórico de entregas pela API; o alerta ativo ficou para outra fase |

Probabilidade e impacto são avaliação do autor, para discussão na revisão. A reunião levantou os riscos, mas não os classificou.

## Critérios de aceitação

| ID | Critério |
| --- | --- |
| PRD-AC-01 | Um cliente cadastra um webhook só para SHIPPED e DELIVERED e recebe apenas essas duas mudanças |
| PRD-AC-02 | Com o endpoint disponível, a notificação chega em menos de 10 segundos |
| PRD-AC-03 | Com o endpoint fora do ar por duas horas, a notificação chega depois que ele volta, sem ação manual |
| PRD-AC-04 | Após a última retentativa, o evento pode ser reenviado por um ADMIN e por mais ninguém |
| PRD-AC-05 | O cliente confere a assinatura com a secret recebida no cadastro |
| PRD-AC-06 | Após a troca, a secret antiga vale por 24 horas e depois deixa de valer |
| PRD-AC-07 | O histórico mostra resultado, conteúdo, resposta e tempo das últimas 100 entregas |
| PRD-AC-08 | O cadastro com URL sem HTTPS é recusado |

## Estratégia de testes e validação

- **Testes de integração** no padrão atual do projeto, com Vitest e banco real (`tests/orders.test.ts`): mudança de status com registro do evento, rollback, filtro por status e permissões.
- **Testes de ponta a ponta**, previstos na estimativa (`[09:46] Larissa`): um servidor de teste faz o papel do cliente e responde com sucesso, erro ou demora.
- **Testes de tempo** com relógio controlado, para as retentativas e a troca de secret.
- **Revisão de segurança** da assinatura e da geração de secret pela Sofia (`[09:46] Sofia`).
- **Validação com clientes:** a Atlas, a MaxDistribuição e a Nova Cargo confirmam o recebimento dos primeiros eventos (derivado).

Os critérios técnicos detalhados estão no [FDD](./FDD.md#critérios-de-aceite-técnicos).
