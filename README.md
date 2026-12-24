# Da Reunião ao Documento: Design Docs de Webhooks

## Sobre o desafio

Uma empresa que opera um sistema de gestão de pedidos (OMS) decidiu, em uma reunião de cerca de 55 minutos, construir um Sistema de Webhooks de Notificação de Pedidos. A decisão técnica foi tomada, mas o único registro era a transcrição da call. A tarefa foi transformar essa conversa, junto com o código existente, em documentação que o time consiga usar para começar a implementar.

O difícil não é gerar texto, é filtrar. A reunião mistura decisões fechadas, ideias descartadas, assuntos adiados e lacunas que ninguém percebeu. Por isso todo item documentado aponta para uma fala ou para um arquivo do código, e o que foi deduzido aparece rotulado como derivado. O código da aplicação e a transcrição não foram alterados. O enunciado original está no [repositório base](https://github.com/devfullcycle/mba-ia-desafio-design-docs-com-ia).

## Ferramentas de IA utilizadas

| Ferramenta | Papel |
| --- | --- |
| Claude Code | Leitura do código e da transcrição, perguntas sobre os pontos ambíguos, redação dos documentos e verificação automática dos critérios |
| Agentes do Claude Code sem acesso à conversa | Revisão independente do plano antes da escrita e do pacote pronto |

## Workflow adotado

1. **Leitura antes da escrita.** O Claude Code leu a transcrição inteira, o enunciado e o código: módulo de pedidos, erros, middlewares, schema do banco e testes.
2. **Perguntas ao autor.** Os pontos que dependiam de decisão foram perguntados, com uma recomendação para cada um: como tratar lacunas, como contar as retentativas, quem assina o RFC, onde vai o `customer_id` e o que fazer com eventos acima de 64KB.
3. **Critérios verificáveis.** O enunciado virou uma lista de critérios, aprovada antes de qualquer documento.
4. **Plano e revisão independente.** O desenho técnico comum a todos os documentos foi escrito primeiro. Um segundo agente, que não viu a conversa, o revisou contra o código e a transcrição.
5. **Escrita em ordem, com um commit por etapa.** ADRs, RFC, FDD, PRD, Tracker e README. As decisões vieram primeiro porque os outros documentos dependem delas.
6. **Verificação por script a cada etapa.** Um script local conferia seções, mínimos, links, caminhos de arquivo, valores fechados na reunião e a presença indevida de itens descartados.
7. **Auditoria do Tracker.** O script imprimiu cada uma das 184 linhas ao lado da fala citada, e o Claude Code leu uma a uma. Existir a fala não basta: ela precisa sustentar o item.
8. **Revisão final independente** do pacote contra a transcrição e o código.

## Prompts customizados

Os dois prompts abaixo foram redigidos com o Claude Code durante o processo e enviados aos agentes revisores.

**1. Revisão do plano antes da escrita** (trecho, no idioma original)

```text
You review a plan before anyone builds it. You did not see the conversation behind it.
Read only the files you were given and the repository. Fix nothing.

1. Paraphrase first: "What this builds" and "How the system works today, per these files".
   A part you cannot paraphrase is a Blocker. Do not smooth over a gap.

2. Then look for, in this order:
   a. The plan contradicts the code, or cites a file, symbol or behaviour that is not there.
      Open every one it cites. Blocker.
   b. A failure it opens and nothing handles: input bounds, partial failure, retries and
      duplicates, concurrency and ordering, a state change between two steps, auth, a failing
      third party. Major; Blocker when it loses data or money.
   c. A decision left to whoever writes the code: a schema, a signature, an error strategy,
      where a rule runs. Major.
   d. It contradicts a criterion or a quoted answer. Blocker.
   e. It builds what the code already has, or what no criterion needs. Major.

3. Report Blocker and Major only: no style, no praise, no questions. Each finding names where,
   its evidence (file:line) and the smallest change that closes it.
   A finding you cannot evidence is not reported.
```

**2. Revisão final do pacote** (trecho)

```text
Você verifica um pacote de design docs que não escreveu. Não corrija nada.
Leia TRANSCRICAO.md inteira antes de abrir qualquer documento.

Procure o que está errado, não o que poderia ser mais bonito:
1. Contradição com a transcrição: valor, responsável, decisão ou escopo diferente do que foi dito.
2. Contradição com o código: abra cada arquivo citado e confira se ele faz o que o documento afirma.
3. Contradição entre documentos: o mesmo fato descrito de duas formas.
4. Item descartado ou adiado na reunião apresentado como requisito.
5. Item sem origem que não está rotulado como derivado, ou fala citada que não sustenta o item.
6. Decisão da reunião que nenhum documento registra.
7. Fluxo do FDD que falha se for implementado como está escrito.

Para cada problema, dê o arquivo e a seção, a fala ou o arquivo:linha que prova o erro
e a menor correção possível. Sem prova, não reporte como problema: registre como nota.
```

## Iterações e ajustes

O pacote passou por três ciclos principais: definição dos critérios, revisão do plano e revisão final. Os ajustes mais relevantes foram estes:

1. **"5 tentativas" tinha duas leituras.** A reunião fechou cinco tentativas e cinco intervalos. Contando o envio inicial como tentativa, o intervalo de 12 horas nunca seria usado e a janela cairia para 2h36. A fala do Diego, "quase 15 horas entre primeira falha e última tentativa", só fecha com um envio e cinco retentativas. A leitura foi confirmada pelo autor e está explicada no [ADR-003](./docs/adrs/ADR-003-retry-com-backoff-e-dlq.md).
2. **A rotação de secret quebrava uma decisão da reunião.** No primeiro desenho da IA, uma segunda rotação dentro de 24 horas descartava a secret antiga antes do prazo definido pela Sofia. A revisão do plano apontou o erro, e a segunda rotação passou a ser recusada enquanto a janela estiver aberta.
3. **Um cliente lento atrasava todos os outros.** O plano inicial processava um lote por vez. Um endpoint que respondesse com sucesso em 9 segundos, com 50 eventos na fila, seguraria o ciclo por mais de sete minutos. O envio passou a ser isolado por webhook.
4. **O histórico de entregas não guardava o payload**, embora o Marcos o tenha pedido explicitamente. A coluna foi incluída.
5. **Um evento podia ficar preso.** O plano só recuperava eventos em processamento quando o worker reiniciava. Agora a recuperação acontece a cada ciclo.
6. **`WEBHOOK_INVALID_URL` não sairia da API.** A reunião pediu a validação no schema Zod e também esse código de erro, mas o middleware atual converte todo erro do Zod em `VALIDATION_ERROR`. Um teste isolado com a versão do Zod usada no projeto mostrou como atender às duas coisas sem alterar o middleware.
7. **O código contradizia premissas da reunião.** O registro público aceita o papel ADMIN, e os usuários não têm vínculo com um cliente. Esses pontos não foram discutidos na call e entraram no [RFC](./docs/RFC.md) como questões em aberto, sem virar requisito.
8. **O FDD tinha detalhes sem o rótulo de derivado.** A revisão final apontou itens como o tamanho do lote, o status 202 do replay e o corte da resposta em 4KB, que apareciam como se viessem da reunião. Também achou uma contradição: o texto da remoção de webhook prometia mover os pendentes no ciclo seguinte, mas o fluxo só os alcança quando o próximo envio vence. Os dois pontos foram corrigidos.

## Como navegar a entrega

Ordem sugerida de leitura:

| # | Documento | Responde |
| --- | --- | --- |
| 1 | [docs/PRD.md](./docs/PRD.md) | Por que e o quê |
| 2 | [docs/RFC.md](./docs/RFC.md) | Como pretendemos resolver e o que falta decidir |
| 3 | [docs/adrs/](./docs/adrs/README.md) | Por que cada decisão foi tomada |
| 4 | [docs/FDD.md](./docs/FDD.md) | Como construir |
| 5 | [docs/TRACKER.md](./docs/TRACKER.md) | De onde veio cada item |

A fonte de tudo é a [TRANSCRICAO.md](./TRANSCRICAO.md). Quem for implementar pode ir direto ao FDD, em especial à seção "Integração com o sistema existente". Quem for revisar pode começar pelas questões em aberto do RFC.
