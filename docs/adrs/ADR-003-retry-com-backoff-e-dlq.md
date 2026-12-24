# ADR-003: Retry com backoff exponencial e DLQ

## Status

Aceito. Decidido em `[09:17] Larissa`, com a DLQ definida em `[09:18] Diego`.

## Contexto

Clientes ficam fora do ar. Um deles já teve duas horas de indisponibilidade em manutenção planejada (`[09:16] Diego`). O sistema precisa insistir o bastante para cobrir casos assim, sem deixar eventos pendurados para sempre.

## Decisão

Vamos fazer 1 envio inicial e até 5 retentativas, com estes intervalos após cada falha:

| Falha | Próximo envio em | Tempo acumulado |
| --- | --- | --- |
| Envio inicial | 1 minuto | 1min |
| Retentativa 1 | 5 minutos | 6min |
| Retentativa 2 | 30 minutos | 36min |
| Retentativa 3 | 2 horas | 2h36 |
| Retentativa 4 | 12 horas | 14h36 |
| Retentativa 5 | Não há: vai para a DLQ | - |

A reunião registrou "5 tentativas", o que admite duas leituras. Adotamos 5 retentativas além do envio inicial porque Diego calculou "quase 15 horas entre primeira falha e última tentativa" (`[09:17] Diego`), e só a soma dos cinco intervalos chega a esse valor. Com 5 envios no total, o intervalo de 12 horas nunca seria usado.

Esgotadas as retentativas, o evento vai para a tabela `webhook_dead_letter`, com payload, motivo da falha e timestamp (`[09:18] Diego`). O reprocessamento é manual, por um endpoint restrito a ADMIN que devolve o evento à outbox como pendente (`[09:18] Diego`, `[09:36] Larissa`).

## Alternativas Consideradas

### Três tentativas

Desistiria mais cedo. Descartada porque se esgotaria em cerca de 30 minutos, menos que uma manutenção comum de cliente (`[09:16] Diego`).

### Retry indefinido com backoff

Nunca desistiria de um evento. Descartada porque o evento ficaria pendurado para sempre se o cliente sumisse (`[09:15] Diego`).

### Marcar como falho na própria outbox, sem tabela de DLQ

Evitaria uma tabela. Descartada porque a tabela separada mantém a leitura da outbox limpa e preserva a evidência para debug e reprocessamento (`[09:18] Diego`).

## Consequências

**Positivas**

- Uma indisponibilidade de até 14h36 se resolve sem intervenção.
- Toda falha definitiva deixa evidência e pode ser reprocessada.

**Negativas**

- Um evento pode chegar horas depois da mudança de status.
- O replay depende de uma pessoa. O alerta por e-mail ao cliente ficou fora desta fase (`[09:37] Larissa`).

**Trade-off:** aceitamos entregas tardias e reprocessamento manual em troca de um limite claro para cada evento.
