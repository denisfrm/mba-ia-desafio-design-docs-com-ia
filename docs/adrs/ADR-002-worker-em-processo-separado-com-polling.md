# ADR-002: Worker em processo separado com polling

## Status

Aceito. Decidido em `[09:10] Larissa`, com o processo separado definido em `[09:11] Diego`.

## Contexto

A outbox ([ADR-001](./ADR-001-outbox-no-mysql.md)) precisa de alguém que a leia e envie os eventos. Para os clientes, qualquer atraso abaixo de 10 segundos já é "tempo real" (`[09:02] Marcos`). O MySQL não tem um mecanismo nativo para avisar um processo externo (`[09:09] Diego`).

## Decisão

Vamos rodar um worker em processo Node próprio, que consulta a outbox a cada 2 segundos.

- A entry-point é `src/worker.ts` (novo), iniciada por `npm run worker`, no modelo de `src/server.ts` (`[09:11] Larissa`).
- O worker usa o mesmo banco e a mesma `DATABASE_URL`, com instância própria do `PrismaClient` (`[09:30] Bruno`).
- Roda uma única instância. Os eventos são lidos por ordem de `created_at` (`[09:12] Diego`).

## Alternativas Consideradas

### Worker dentro do processo da API

Evitaria um segundo processo no deploy. Descartada porque reiniciar a API derrubaria também as entregas (`[09:11] Diego`).

### Trigger no banco

Reagiria mais rápido que o polling. Descartada porque o trigger do MySQL só executa SQL. Avisar o worker exigiria improviso, como escrever em arquivo ou chamar um endpoint (`[09:09] Diego`).

### Vários workers em paralelo

Daria mais vazão. Adiada porque perde a ordem por pedido. Particionar por `order_id` ou usar lock pessimista fica para quando houver necessidade (`[09:13] Diego`).

## Consequências

**Positivas**

- A API e as entregas reiniciam de forma independente.
- O intervalo de 2 segundos cabe com folga no limite de 10.
- O worker reaproveita a stack e as configurações do projeto.

**Negativas**

- Há um segundo processo para implantar e monitorar.
- O polling acrescenta até 2 segundos ao envio e consulta o banco mesmo sem eventos.
- A instância única limita a vazão e é um ponto único de falha das entregas. Os eventos ficam na outbox enquanto ela estiver parada.
- A ordem vale só por pedido e só com um worker (`[09:13] Larissa`). Durante um retry, um evento mais novo do mesmo pedido pode chegar antes. Esse caso não foi discutido na reunião e está em aberto no [RFC](../RFC.md).

**Trade-off:** aceitamos até 2 segundos de atraso e vazão limitada em troca de uma operação simples e ordem previsível.
