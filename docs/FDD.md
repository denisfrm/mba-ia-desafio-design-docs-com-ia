# FDD: Sistema de Webhooks de Notificação de Pedidos

Especificação de implementação. O porquê de cada decisão está nos [ADRs](./adrs/README.md), e a proposta geral no [RFC](./RFC.md).

**Como ler este documento.** Itens marcados com "(derivado)" são uma proposta derivada: a reunião não definiu o detalhe, e ele foi deduzido de uma decisão ou do código para o documento ser implementável. A revisão pode alterá-los sem reabrir uma decisão. A origem de cada item está no [Tracker](./TRACKER.md).

## Contexto e motivação técnica

O status de um pedido muda em um único lugar: `OrderService.changeStatus`, em `src/modules/orders/order.service.ts`. O método abre uma transação que valida a transição, ajusta o estoque quando preciso, atualiza o pedido e grava o histórico. Nada disso é comunicado para fora, e os clientes descobrem mudanças consultando a API.

Uma chamada HTTP nessa transação prenderia o banco à latência do cliente. Por isso o evento é gravado na mesma transação e enviado depois, por outro processo ([ADR-001](./adrs/ADR-001-outbox-no-mysql.md), [ADR-002](./adrs/ADR-002-worker-em-processo-separado-com-polling.md)).

A criação do pedido não gera evento: a reunião tratou só do `changeStatus`. Como nenhuma transição leva a `PENDING` (`src/modules/orders/order.status.ts`), quem se inscrever só nesse status não recebe nada.

## Objetivos técnicos

| ID | Objetivo |
| --- | --- |
| FDD-OBJ-01 | Nenhuma mudança de status é confirmada sem o registro do seu evento, quando há webhook inscrito |
| FDD-OBJ-02 | Um evento para endpoint saudável chega em menos de 10 segundos |
| FDD-OBJ-03 | A lentidão ou queda de um cliente não afeta a operação de pedidos |
| FDD-OBJ-04 | O cliente consegue verificar a origem e a integridade de cada requisição |
| FDD-OBJ-05 | Nenhuma dependência nova no `package.json` (derivado) |

## Escopo e exclusões

**Incluído:** gravação do evento na outbox, worker de envio, retentativas, DLQ com replay, assinatura e rotação de secret, CRUD de configuração e histórico de entregas.

**Excluído:** alerta por e-mail, rate limiting de saída, dashboard visual, webhooks de entrada, arquivamento da outbox e múltiplos workers. Os motivos estão no [PRD](./PRD.md) e no [RFC](./RFC.md).

## Modelo de dados

Os modelos seguem o padrão de `prisma/schema.prisma`: UUID em `Char(36)`, campos em camelCase e nome da tabela por `@@map`.

```prisma
enum WebhookOutboxStatus {
  PENDING
  PROCESSING
  FAILED
  DELIVERED
}

model WebhookEndpoint {
  id                      String    @id @default(uuid()) @db.Char(36)
  customerId              String    @db.Char(36)
  url                     String    @db.VarChar(2048)
  events                  Json      // OrderStatus[]
  secret                  String    @db.VarChar(64)
  previousSecret          String?   @db.VarChar(64)
  previousSecretExpiresAt DateTime?
  active                  Boolean   @default(true)
  createdAt               DateTime  @default(now())
  updatedAt               DateTime  @updatedAt

  customer Customer @relation(fields: [customerId], references: [id], onDelete: Cascade)

  @@index([customerId, active])
  @@map("webhook_endpoints")
}

model WebhookOutbox {
  id            String              @id @default(uuid()) @db.Char(36)
  eventId       String              @db.Char(36)
  webhookId     String              @db.Char(36)
  orderId       String              @db.Char(36)
  eventType     String              @db.VarChar(64)
  payload       String              @db.MediumText
  status        WebhookOutboxStatus @default(PENDING)
  attempts      Int                 @default(0)
  nextAttemptAt DateTime            @default(now())
  deliveredAt   DateTime?
  createdAt     DateTime            @default(now())
  updatedAt     DateTime            @updatedAt

  @@unique([eventId, webhookId])
  @@index([status, nextAttemptAt, createdAt])
  @@map("webhook_outbox")
}

model WebhookDelivery {
  id             String   @id @default(uuid()) @db.Char(36)
  outboxId       String   @db.Char(36)
  webhookId      String   @db.Char(36)
  eventId        String   @db.Char(36)
  attempt        Int
  payload        String   @db.MediumText
  success        Boolean
  responseStatus Int?
  responseBody   String?  @db.Text
  errorCode      String?  @db.VarChar(64)
  durationMs     Int
  createdAt      DateTime @default(now())

  @@index([webhookId, createdAt])
  @@map("webhook_deliveries")
}

model WebhookDeadLetter {
  id           String    @id @default(uuid()) @db.Char(36)
  outboxId     String    @db.Char(36)
  eventId      String    @db.Char(36)
  webhookId    String    @db.Char(36)
  orderId      String    @db.Char(36)
  payload      String    @db.MediumText
  reasonCode   String    @db.VarChar(64)
  reasonDetail String?   @db.Text
  attempts     Int
  failedAt     DateTime  @default(now())
  replayedAt   DateTime?
  replayedById String?   @db.Char(36)

  @@index([webhookId, failedAt])
  @@map("webhook_dead_letter")
}
```

Colunas e tipos são uma proposta derivada, salvo o que a tabela abaixo atribui à reunião. São derivados, em especial, a tabela `webhook_deliveries`, que sustenta o histórico pedido em `[09:34] Marcos`, e os campos de controle `attempts`, `nextAttemptAt`, `previousSecret`, `previousSecretExpiresAt`, `replayedAt` e `replayedById`.

| ID | Regra |
| --- | --- |
| FDD-DADOS-01 | A configuração guarda url, secret, cliente e estado ativo, em `webhook_endpoints` |
| FDD-DADOS-02 | A outbox tem os estados pendente, processando, falhou e entregue, com índice por estado e criação. A coluna `nextAttemptAt` no índice é derivada |
| FDD-DADOS-03 | A DLQ é uma tabela separada, com payload, motivo e timestamp |
| FDD-DADOS-04 | Todos os ids são UUID |
| FDD-DADOS-05 | Um evento gera uma linha na outbox por webhook inscrito, todas com o mesmo `eventId` (derivado) |
| FDD-DADOS-06 | `payload` é `MediumText`: `Text` guarda até 65.535 bytes, um a menos que o limite de 64KB, e o tipo texto preserva os bytes exatos (derivado) |
| FDD-DADOS-07 | Outbox, entregas e DLQ não têm chave estrangeira para pedido nem webhook. Apagar um pedido ou webhook não apaga a evidência (derivado) |
| FDD-DADOS-08 | Remover um cliente remove seus webhooks em cascata, para o `DELETE /customers/:id` atual continuar funcionando (derivado) |

## Fluxos detalhados

### FDD-FLUXO-01: Criação do evento na outbox

```mermaid
sequenceDiagram
    participant S as OrderService.changeStatus
    participant P as publishWebhookEvent
    participant DB as MySQL (tx)
    S->>DB: valida transição e ajusta estoque
    S->>DB: update orders, insert order_status_history
    S->>P: (tx, order, from, to)
    P->>DB: webhooks ativos do cliente
    P->>P: filtra por status inscrito
    alt há inscritos
        P->>DB: insert webhook_outbox, uma linha por webhook
    end
    S->>DB: relê o pedido e faz commit
```

1. `changeStatus` chama `publishWebhookEvent(tx, order, from, to)` depois de gravar o histórico e antes de reler o pedido.
2. A função busca os webhooks ativos do cliente e mantém os que incluem `to` em `events`. Sem inscrito, retorna sem gravar.
3. Gera um `eventId` (UUID) e monta o payload uma única vez.
4. Insere uma linha por webhook com `createMany`.
5. Qualquer erro sobe e desfaz a transação inteira, inclusive a mudança de status.

```ts
// src/modules/webhooks/webhook.publisher.ts (novo)
type EventOrder = Pick<Order, 'id' | 'orderNumber' | 'customerId' | 'totalCents'>;

export async function publishWebhookEvent(
  tx: Prisma.TransactionClient,
  order: EventOrder,
  fromStatus: OrderStatus,
  toStatus: OrderStatus,
): Promise<void>;
```

### FDD-FLUXO-02: Processamento pelo worker

```mermaid
stateDiagram-v2
    [*] --> PENDING: inserção
    PENDING --> PROCESSING: worker reserva
    PROCESSING --> DELIVERED: resposta 2xx
    PROCESSING --> PENDING: falha com retentativa restante
    PROCESSING --> FAILED: esgotou, vai para a DLQ
    FAILED --> PENDING: replay
    DELIVERED --> [*]
```

A cada 2 segundos, o worker executa um ciclo:

1. **Recupera.** Linhas em `PROCESSING` de webhooks sem envio em andamento voltam a `PENDING`. Isso cobre queda do processo e falha ao gravar um resultado.
2. **Seleciona.** Lista os webhooks com linhas `PENDING` e `nextAttemptAt` vencido, exceto os que já têm envio em andamento.
3. **Reserva.** Para cada webhook, marca como `PROCESSING` até 50 linhas, das mais antigas para as mais novas por `createdAt`.
4. **Envia.** As linhas de um mesmo webhook vão em série. Webhooks diferentes vão em paralelo, e o próximo ciclo não espera por eles.
5. **Grava.** Numa só transação, insere a entrega em `webhook_deliveries` e atualiza a outbox. Se for a falha final, insere também na DLQ.
6. **Interrompe.** Na primeira falha de envio, as linhas restantes daquele webhook voltam a `PENDING`. Uma linha que vai direto à DLQ pelas verificações abaixo não interrompe as demais.

A reunião definiu o intervalo de 2 segundos, a leitura dos pendentes mais antigos em lote pequeno e a marcação do resultado (`[09:08] Diego`, `[09:09] Diego`). O tamanho do lote (50), a recuperação, a reserva, o envio paralelo e a interrupção são derivados.

Para cada linha, antes do envio, o worker lê o webhook atual e verifica, nesta ordem:

| Verificação | Se falhar |
| --- | --- |
| O webhook existe | DLQ com `WEBHOOK_NOT_FOUND` |
| O webhook está ativo | DLQ com `WEBHOOK_INACTIVE` |
| O payload tem até 65.536 bytes | DLQ com `WEBHOOK_PAYLOAD_TOO_LARGE` |
| Há secret para assinar | DLQ com `WEBHOOK_SECRET_REQUIRED` |

Esses casos não gastam retentativas, porque repetir não resolve. Uma mudança de `url` por `PATCH` vale também para eventos já pendentes. As duas regras e o destino na DLQ são derivados; a reunião só definiu que o payload acima do limite gera erro e não é enviado (`[09:23] Sofia`).

O conjunto de webhooks com envio em andamento fica na memória do worker. Isso só é seguro com **uma única instância**, que é a premissa do [ADR-002](./adrs/ADR-002-worker-em-processo-separado-com-polling.md).

### FDD-FLUXO-03: Retry

`attempts` conta os envios já feitos. Após cada falha, o worker incrementa o contador e agenda o próximo envio a partir daquele momento:

| `attempts` após a falha | Próximo envio em |
| --- | --- |
| 1 (envio inicial) | 1 minuto |
| 2 | 5 minutos |
| 3 | 30 minutos |
| 4 | 2 horas |
| 5 | 12 horas |
| 6 | Não há: DLQ |

Conta como falha: não haver resposta em 10 segundos, erro de rede ou TLS e qualquer status fora de 2xx. Redirecionamentos não são seguidos e contam como falha. A reunião definiu só o caso do timeout (`[09:42] Diego`) e do cliente fora do ar; os demais critérios de falha são derivados. As retentativas enviam o mesmo corpo e o mesmo `X-Event-Id`, com `X-Timestamp` atualizado.

Enquanto um evento espera a retentativa, um evento mais novo do mesmo pedido pode ser entregue antes dele (RFC-OPEN-09).

### FDD-FLUXO-04: DLQ

Na sexta falha, ou nas verificações do FDD-FLUXO-02, o worker insere a linha em `webhook_dead_letter`, muda a outbox para `FAILED` e emite o log `webhook_dead_lettered` com o id da linha morta.

### FDD-FLUXO-05: Replay manual

1. O ADMIN chama o endpoint com o id da linha morta (FDD-CONTRATO-07).
2. O service confere se a linha existe, se já foi reprocessada e se o webhook existe e está ativo.
3. Numa transação, preenche `replayedAt` e `replayedById` com `updateMany` condicionado a `replayedAt` nulo. Zero linhas afetadas significa que outra chamada venceu, e a resposta é 409.
4. Na mesma transação, a linha da outbox volta a `PENDING`, com `attempts` 0 e `nextAttemptAt` agora. O `eventId` não muda, para o cliente continuar deduplicando.
5. O service registra no log quem fez o replay.

Se o evento falhar outra vez até o fim, surge uma nova linha na DLQ.

## Contratos públicos

Todas as rotas ficam sob `/api/v1`, usam JSON em camelCase e exigem `Authorization: Bearer <token>`. Todas podem responder 401 `UNAUTHORIZED` e, em entrada inválida, 400 `VALIDATION_ERROR`, pelos middlewares atuais. Os erros usam o formato existente:

```json
{ "error": { "code": "WEBHOOK_NOT_FOUND", "message": "Webhook not found" } }
```

Rotas, métodos e campos citados na reunião estão no Tracker. São derivados: os status codes, os limites de tamanho, os formatos de resposta e o corte de `responseBody`.

### FDD-CONTRATO-01: `POST /webhooks`

Cadastra um webhook. A secret é gerada pela plataforma e só aparece nesta resposta e na rotação.

| Campo | Regra |
| --- | --- |
| `customerId` | UUID de um cliente existente |
| `url` | HTTPS, até 2048 caracteres; acima disso, `VALIDATION_ERROR` |
| `events` | Lista de `OrderStatus`, ao menos 1 item, sem repetição |

**Request**

```json
{
  "customerId": "3f0c1f0e-6a55-4b0e-9a3c-0f3b8f1f5a10",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"]
}
```

**Response** `201`

```json
{
  "id": "b7a1c9de-52a4-4f0b-8f7e-6d2f0c9b1e34",
  "customerId": "3f0c1f0e-6a55-4b0e-9a3c-0f3b8f1f5a10",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "events": ["SHIPPED", "DELIVERED"],
  "active": true,
  "secret": "9f2c...64 caracteres hexadecimais...a1",
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-15T12:00:00.000Z"
}
```

**Status codes:** 201; 400 `WEBHOOK_INVALID_URL`; 404 `WEBHOOK_CUSTOMER_NOT_FOUND`.

### FDD-CONTRATO-02: `GET /webhooks`

Lista os webhooks de um cliente, com a paginação padrão do projeto. Nunca devolve a secret.

**Request**

```http
GET /api/v1/webhooks?customerId=3f0c1f0e-6a55-4b0e-9a3c-0f3b8f1f5a10&page=1&pageSize=20
```

`customerId` é obrigatório.

**Response** `200`

```json
{
  "data": [
    {
      "id": "b7a1c9de-52a4-4f0b-8f7e-6d2f0c9b1e34",
      "customerId": "3f0c1f0e-6a55-4b0e-9a3c-0f3b8f1f5a10",
      "url": "https://integracao.cliente.example/webhooks/pedidos",
      "events": ["SHIPPED", "DELIVERED"],
      "active": true,
      "createdAt": "2026-01-15T12:00:00.000Z",
      "updatedAt": "2026-01-15T12:00:00.000Z"
    }
  ],
  "pagination": { "page": 1, "pageSize": 20, "total": 1, "totalPages": 1 }
}
```

**Status codes:** 200. Cliente inexistente devolve lista vazia, como a listagem de pedidos.

### FDD-CONTRATO-03: `PATCH /webhooks/:id`

Altera `url`, `events` ou `active`. Os campos são opcionais, com ao menos um presente e as mesmas regras do cadastro. `customerId` não pode ser alterado. Com `active: false`, nenhum evento novo é gravado, e os pendentes que vencerem nesse período vão para a DLQ com `WEBHOOK_INACTIVE` (derivado).

**Request**

```json
{ "events": ["PAID", "SHIPPED", "DELIVERED"], "active": true }
```

**Response** `200`

```json
{
  "id": "b7a1c9de-52a4-4f0b-8f7e-6d2f0c9b1e34",
  "customerId": "3f0c1f0e-6a55-4b0e-9a3c-0f3b8f1f5a10",
  "url": "https://integracao.cliente.example/webhooks/pedidos",
  "events": ["PAID", "SHIPPED", "DELIVERED"],
  "active": true,
  "createdAt": "2026-01-15T12:00:00.000Z",
  "updatedAt": "2026-01-16T09:30:00.000Z"
}
```

**Status codes:** 200; 400 `WEBHOOK_INVALID_URL`; 404 `WEBHOOK_NOT_FOUND`.

### FDD-CONTRATO-04: `DELETE /webhooks/:id`

Remove o webhook. Cada evento ainda pendente vai para a DLQ, com `WEBHOOK_NOT_FOUND`, quando vencer o seu próximo envio (derivado).

**Request**

```http
DELETE /api/v1/webhooks/b7a1c9de-52a4-4f0b-8f7e-6d2f0c9b1e34
```

**Response** `204`, sem corpo.

**Status codes:** 204; 404 `WEBHOOK_NOT_FOUND`.

### FDD-CONTRATO-05: `POST /webhooks/:id/rotate-secret`

Gera uma nova secret. A antiga continua válida por 24 horas. A capacidade foi decidida na reunião; o caminho e o corpo são derivados. A troca é um `updateMany` condicionado a não haver secret anterior ainda válida, para que duas chamadas simultâneas não rotacionem duas vezes.

**Request**

```http
POST /api/v1/webhooks/b7a1c9de-52a4-4f0b-8f7e-6d2f0c9b1e34/rotate-secret
```

Sem corpo.

**Response** `200`

```json
{
  "id": "b7a1c9de-52a4-4f0b-8f7e-6d2f0c9b1e34",
  "secret": "41be...64 caracteres hexadecimais...7c",
  "previousSecretExpiresAt": "2026-01-17T09:30:00.000Z"
}
```

**Status codes:** 200; 404 `WEBHOOK_NOT_FOUND`; 409 `WEBHOOK_ROTATION_IN_PROGRESS` enquanto a secret anterior ainda valer.

### FDD-CONTRATO-06: `GET /webhooks/:id/deliveries`

Devolve as últimas 100 entregas do webhook, da mais recente para a mais antiga. Cada envio é um item, inclusive as retentativas.

**Request**

```http
GET /api/v1/webhooks/b7a1c9de-52a4-4f0b-8f7e-6d2f0c9b1e34/deliveries
```

**Response** `200`

```json
{
  "data": [
    {
      "id": "5d1f7a52-0c0b-4c5e-9b0e-2f6d1a7c8e90",
      "eventId": "0a4e2b7c-9d13-4c55-8f21-7b6a5c4d3e2f",
      "attempt": 1,
      "success": false,
      "payload": { "event_id": "0a4e2b7c-9d13-4c55-8f21-7b6a5c4d3e2f", "event_type": "order.status_changed" },
      "responseStatus": 503,
      "responseBody": "Service Unavailable",
      "errorCode": "WEBHOOK_DELIVERY_HTTP_ERROR",
      "durationMs": 184,
      "createdAt": "2026-01-15T14:22:03.120Z"
    }
  ]
}
```

O `payload` está abreviado no exemplo; a API devolve o corpo completo do FDD-CONTRATO-08. `responseBody` guarda os primeiros 4KB da resposta.

**Status codes:** 200; 404 `WEBHOOK_NOT_FOUND`.

### FDD-CONTRATO-07: `POST /admin/webhooks/dead-letter/:id/replay`

Devolve um evento morto à outbox. Exige papel ADMIN.

**Request**

```http
POST /api/v1/admin/webhooks/dead-letter/c2d9e8f7-1a2b-4c3d-8e4f-5a6b7c8d9e0f/replay
```

Sem corpo.

**Response** `202`

```json
{
  "id": "c2d9e8f7-1a2b-4c3d-8e4f-5a6b7c8d9e0f",
  "eventId": "0a4e2b7c-9d13-4c55-8f21-7b6a5c4d3e2f",
  "webhookId": "b7a1c9de-52a4-4f0b-8f7e-6d2f0c9b1e34",
  "replayedAt": "2026-01-16T10:00:00.000Z",
  "replayedById": "8b1c2d3e-4f50-4a61-9b72-8c93ad04be15"
}
```

**Status codes:** 202; 403 `FORBIDDEN` para quem não é ADMIN; 404 `WEBHOOK_DEAD_LETTER_NOT_FOUND` ou `WEBHOOK_NOT_FOUND`; 409 `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` ou `WEBHOOK_INACTIVE`.

### FDD-CONTRATO-08: requisição enviada ao cliente

`POST` na URL cadastrada.

| Header | Conteúdo |
| --- | --- |
| `Content-Type` | `application/json` |
| `X-Event-Id` | UUID do evento, igual em todas as retentativas |
| `X-Webhook-Id` | Id do webhook que originou o envio |
| `X-Timestamp` | Momento deste envio, em ISO 8601 |
| `X-Signature` | `sha256=<hex>`, o HMAC-SHA256 do corpo |

```json
{
  "event_id": "0a4e2b7c-9d13-4c55-8f21-7b6a5c4d3e2f",
  "event_type": "order.status_changed",
  "timestamp": "2026-01-15T14:22:01.480Z",
  "order_id": "e4c1b2a3-7d65-4f8e-9a0b-1c2d3e4f5a6b",
  "order_number": "ORD-000123",
  "from_status": "PROCESSING",
  "to_status": "SHIPPED",
  "customer_id": "3f0c1f0e-6a55-4b0e-9a3c-0f3b8f1f5a10",
  "total_cents": 45990
}
```

- `timestamp` é o momento da mudança de status. `X-Timestamp` é o momento do envio.
- Os itens do pedido não vão no payload. O cliente os consulta em `GET /api/v1/orders/:id`.
- Qualquer resposta 2xx confirma o recebimento.

### FDD-CONTRATO-09: formato da assinatura e verificação (derivado)

Durante as 24 horas da rotação, o header leva duas assinaturas separadas por vírgula, a da secret nova e a da antiga:

```http
X-Signature: sha256=<hex com a nova>,sha256=<hex com a antiga>
```

O cliente calcula o HMAC sobre os bytes recebidos, antes de interpretar o JSON, e aceita a requisição se uma das assinaturas conferir. A comparação deve ser em tempo constante. A secret é usada como texto UTF-8, sem decodificar o hexadecimal.

## Matriz de erros previstos

| ID | Código | HTTP | Quando ocorre | Classe base ou destino |
| --- | --- | --- | --- | --- |
| FDD-ERRO-01 | `WEBHOOK_NOT_FOUND` | 404 | Webhook inexistente na API; no worker, webhook removido com evento pendente | `AppError`; no worker, DLQ |
| FDD-ERRO-02 | `WEBHOOK_INVALID_URL` | 400 | URL malformada ou sem HTTPS | `BadRequestError` |
| FDD-ERRO-03 | `WEBHOOK_SECRET_REQUIRED` | - | Webhook sem secret no momento de assinar | DLQ |
| FDD-ERRO-04 | `WEBHOOK_CUSTOMER_NOT_FOUND` | 404 | `customerId` inexistente no cadastro (derivado) | `AppError` |
| FDD-ERRO-05 | `WEBHOOK_ROTATION_IN_PROGRESS` | 409 | Nova rotação com a secret anterior ainda válida (derivado) | `ConflictError` |
| FDD-ERRO-06 | `WEBHOOK_INACTIVE` | 409 | Replay de webhook inativo; no worker, evento pendente de webhook inativo (derivado) | `ConflictError`; no worker, DLQ |
| FDD-ERRO-07 | `WEBHOOK_DEAD_LETTER_NOT_FOUND` | 404 | Id inexistente na DLQ (derivado) | `AppError` |
| FDD-ERRO-08 | `WEBHOOK_DEAD_LETTER_ALREADY_REPLAYED` | 409 | Linha da DLQ já reprocessada (derivado) | `ConflictError` |
| FDD-ERRO-09 | `WEBHOOK_PAYLOAD_TOO_LARGE` | - | Payload acima de 64KB. Nome do código e destino derivados | DLQ, sem envio |
| FDD-ERRO-10 | `WEBHOOK_DELIVERY_TIMEOUT` | - | Cliente não respondeu em 10 segundos. Nome do código derivado | Retry |
| FDD-ERRO-11 | `WEBHOOK_DELIVERY_HTTP_ERROR` | - | Resposta fora de 2xx (derivado) | Retry |
| FDD-ERRO-12 | `WEBHOOK_DELIVERY_NETWORK_ERROR` | - | Falha de DNS, conexão ou TLS (derivado) | Retry |

Os códigos sem HTTP não chegam à API como erro. Eles aparecem em `errorCode` da entrega, em `reasonCode` da DLQ e nos logs.

`WEBHOOK_SECRET_REQUIRED` foi citado antes de ficar definido que a plataforma gera a secret (`[09:28] Bruno`, `[09:31] Marcos`). Como o cliente nunca a envia, o código fica como proteção interna do assinador.

## Estratégias de resiliência

| ID | Estratégia | Comportamento |
| --- | --- | --- |
| FDD-RES-01 | Timeout | 10 segundos por chamada, com `AbortSignal.timeout` no `fetch` nativo do Node 20 |
| FDD-RES-02 | Retries e backoff | 1 envio e 5 retentativas, em 1 minuto, 5 minutos, 30 minutos, 2 horas e 12 horas |
| FDD-RES-03 | Fallback | Evento sem entrega vai para a DLQ, com replay manual |
| FDD-RES-04 | Idempotência | `X-Event-Id` constante em retentativas e replay |
| FDD-RES-05 | Isolamento entre clientes | Envio paralelo entre webhooks: um cliente lento atrasa só a própria fila (derivado) |
| FDD-RES-06 | Recuperação de queda | Linhas em `PROCESSING` sem envio em andamento voltam a `PENDING` a cada ciclo; pode haver reenvio (derivado) |
| FDD-RES-07 | Encerramento | Em SIGINT ou SIGTERM, o worker para de reservar, espera os envios em andamento e desconecta o Prisma (derivado) |

## Observabilidade

O projeto não tem biblioteca de métricas nem de tracing, e a decisão é não introduzir ferramentas novas ([ADR-006](./adrs/ADR-006-reuso-dos-padroes-do-projeto.md)). As métricas saem de consultas SQL e dos logs estruturados.

### Métricas

| ID | Métrica | Fonte | Para quê |
| --- | --- | --- | --- |
| FDD-OBS-01 | Latência entre `createdAt` e `deliveredAt` da outbox (derivado) | SQL | Verificar o limite de 10 segundos |
| FDD-OBS-02 | Quantidade e idade do pendente mais antigo, no total e por webhook (derivado) | SQL | Detectar worker parado ou cliente lento |
| FDD-OBS-03 | Taxa de sucesso e duração dos envios, por webhook (derivado) | `webhook_deliveries` | Localizar cliente com problema |
| FDD-OBS-04 | Entradas na DLQ, por motivo (derivado) | `webhook_dead_letter` | Acionar análise e replay |
| FDD-OBS-05 | Envios por minuto, por webhook (derivado) | `webhook_deliveries` | Embasar a questão de limite de saída, em aberto no RFC |

### Logs

O worker usa o logger Pino do projeto, com o campo fixo `component: "webhook-worker"`.

| ID | Evento | Nível | Campos |
| --- | --- | --- | --- |
| FDD-OBS-06 | `webhook_worker_started` e `webhook_worker_stopped` (derivado) | info | - |
| FDD-OBS-07 | `webhook_delivery_succeeded` (derivado) | info | eventId, webhookId, orderId, attempt, statusCode, durationMs |
| FDD-OBS-08 | `webhook_delivery_failed` (derivado) | warn | os anteriores, errorCode, nextAttemptAt |
| FDD-OBS-09 | `webhook_dead_lettered` (derivado) | error | deadLetterId, eventId, webhookId, reasonCode, attempts |
| FDD-OBS-10 | `webhook_dead_letter_replayed` | info | deadLetterId, eventId, userId |

Secrets, assinaturas e payloads não vão para o log.

### Tracing

- **FDD-OBS-11:** `eventId` é o identificador de correlação de ponta a ponta. Está na outbox, em cada entrega, na DLQ, nos logs e no `X-Event-Id` recebido pelo cliente (derivado).
- **FDD-OBS-12:** a ligação com a requisição de origem é feita por `orderId`. O log `http_request` atual já registra o caminho `/api/v1/orders/:id/status`, junto com `requestId` e `userId` (derivado).

Tracing distribuído com spans exigiria uma biblioteca nova e não faz parte desta entrega.

## Integração com o sistema existente

### Arquivos alterados

| ID | Arquivo | Mudança |
| --- | --- | --- |
| FDD-INT-01 | `src/modules/orders/order.service.ts` | `changeStatus` chama `publishWebhookEvent` com o `tx` da transação, após o `orderStatusHistory.create`. Construtor e assinatura do método não mudam |
| FDD-INT-02 | `src/shared/errors/http-errors.ts` | Novas subclasses `WEBHOOK_*`, exportadas em `src/shared/errors/index.ts`. As de 404 estendem `AppError`, porque `NotFoundError` fixa o código `NOT_FOUND` |
| FDD-INT-03 | `src/app.ts` | `buildControllers` instancia repository, service e controller de webhooks |
| FDD-INT-04 | `src/routes/index.ts` | Registra `/webhooks` e `/admin/webhooks` e inclui o controller no tipo `Controllers` |
| FDD-INT-05 | `src/shared/logger/index.ts` | Acrescenta `secret`, `previousSecret`, `*.secret` e `*.previousSecret` a `redactPaths`, que hoje não os cobre. O curinga só alcança campos aninhados, por isso os nomes na raiz também entram (derivado) |
| FDD-INT-06 | `prisma/schema.prisma` | Quatro modelos, um enum e a relação inversa em `Customer` |
| FDD-INT-07 | `package.json` | Script `worker`, no modelo de `start`, e `worker:dev`, no modelo de `dev` |
| FDD-INT-08 | `tests/setup.ts` | Limpa as tabelas novas antes de `customer.deleteMany` (derivado) |

### Arquivos reutilizados sem alteração

| ID | Arquivo | Uso |
| --- | --- | --- |
| FDD-INT-09 | `src/middlewares/error.middleware.ts` | Já converte `AppError` na resposta padrão. Não trata a violação de chave estrangeira do Prisma (P2003), por isso o service confere o cliente antes de gravar |
| FDD-INT-10 | `src/middlewares/auth.middleware.ts` | `authenticate` em todas as rotas e `requireRole('ADMIN')` no replay |
| FDD-INT-11 | `src/middlewares/validate.middleware.ts` | Valida body, query e params. Ver a nota sobre HTTPS abaixo |
| FDD-INT-12 | `src/config/database.ts` | O worker importa o mesmo módulo e recebe instância própria, por ser outro processo |
| FDD-INT-13 | `src/server.ts` | Modelo de inicialização e encerramento do worker |
| FDD-INT-14 | `src/config/env.ts` | O worker usa a mesma validação de ambiente, então também precisa de `JWT_SECRET` definido |
| FDD-INT-15 | `src/shared/http/response.ts` | `paginated` na listagem de webhooks |

**HTTPS no schema Zod.** A validação de HTTPS fica no schema (`[09:23] Sofia`), mas o middleware `validate` transforma todo `ZodError` em `VALIDATION_ERROR`. Para responder `WEBHOOK_INVALID_URL`, o refinamento da `url` lança a própria `WebhookInvalidUrlError`. Com o Zod 3.23.8 do projeto, uma exceção lançada no refinamento atravessa o `parse`, e o middleware a repassa por `next(err)`. Campo ausente ou de tipo errado continua como `VALIDATION_ERROR`.

### Arquivos novos

| Arquivo | Responsabilidade |
| --- | --- |
| `src/worker.ts` (novo) | Entry-point: inicia o ciclo e trata o encerramento |
| `src/modules/webhooks/webhook.routes.ts` (novo) | Routers público e admin |
| `src/modules/webhooks/webhook.controller.ts` (novo) | Handlers HTTP |
| `src/modules/webhooks/webhook.service.ts` (novo) | CRUD, rotação, entregas e replay |
| `src/modules/webhooks/webhook.repository.ts` (novo) | Acesso às quatro tabelas |
| `src/modules/webhooks/webhook.schemas.ts` (novo) | Schemas Zod e tipos |
| `src/modules/webhooks/webhook.publisher.ts` (novo) | `publishWebhookEvent` |
| `src/modules/webhooks/webhook.processor.ts` (novo) | Ciclo de envio, retry e DLQ |
| `src/modules/webhooks/webhook.signature.ts` (novo) | Geração de secret com `crypto.randomBytes(32)` e assinatura HMAC |

## Dependências e compatibilidade

| ID | Item |
| --- | --- |
| FDD-DEP-01 | Usa o MySQL e o Prisma atuais, com a mesma `DATABASE_URL` |
| FDD-DEP-02 | `fetch`, `AbortSignal.timeout` e `crypto` são nativos do Node 20, versão mínima do `package.json` (derivado) |
| FDD-DEP-03 | A migration só cria tabelas. A API atual continua funcionando antes e depois dela (derivado) |
| FDD-DEP-04 | As rotas existentes mantêm contrato e respostas. Sem webhook cadastrado, `changeStatus` só ganha uma consulta (derivado) |
| FDD-DEP-05 | Ordem de deploy: migration, API, worker. Se o worker subir depois, os eventos esperam na outbox (derivado) |
| FDD-DEP-06 | O deploy depende da revisão de segurança, com pelo menos dois dias úteis reservados |

## Critérios de aceite técnicos

| ID | Critério |
| --- | --- |
| FDD-AC-01 | Uma falha forçada na inserção da outbox desfaz status, histórico e estoque |
| FDD-AC-02 | Status sem webhook inscrito não grava linha na outbox |
| FDD-AC-03 | Com o cliente sempre em falha, ocorrem 6 envios nos intervalos definidos e uma linha na DLQ |
| FDD-AC-04 | Cliente que demora mais de 10 segundos gera falha e agenda retentativa |
| FDD-AC-05 | A assinatura confere com um HMAC-SHA256 calculado à parte sobre o corpo recebido |
| FDD-AC-06 | Após a rotação, as duas secrets validam os envios por 24 horas; depois, só a nova |
| FDD-AC-07 | URL `http://` é recusada com `WEBHOOK_INVALID_URL` |
| FDD-AC-08 | Payload acima de 64KB não é enviado e vai para a DLQ, sem impedir a mudança de status. O destino é derivado |
| FDD-AC-09 | Replay por OPERATOR devolve 403; por ADMIN, reenfileira com o mesmo `eventId` e registra o usuário |
| FDD-AC-10 | Alterar o pedido depois do evento não altera o payload enviado |
| FDD-AC-11 | Encerrar o worker no meio de um envio não perde o evento (derivado) |
| FDD-AC-12 | Um cliente lento não atrasa a entrega para outro cliente (derivado) |
| FDD-AC-13 | Dois replays simultâneos da mesma linha reenfileiram o evento uma só vez (derivado) |
| FDD-AC-14 | Os testes atuais em `tests/orders.test.ts` continuam passando sem mudança de asserção (derivado) |

## Riscos e mitigação

| ID | Risco | Impacto | Mitigação |
| --- | --- | --- | --- |
| FDD-RISK-01 | Duas instâncias do worker no ar por engano (derivado) | Envios duplicados e perda da ordem por pedido | Fixar uma réplica no deploy; detectar por dois `webhook_worker_started` sem parada entre eles |
| FDD-RISK-02 | Duas mudanças de status simultâneas no mesmo pedido: `changeStatus` lê o pedido sem lock (derivado) | Dois eventos para a mesma transição, com ids diferentes | Comportamento anterior à feature; tratar em tarefa própria, com update condicionado ao status lido |
| FDD-RISK-03 | A transação do `changeStatus` fica mais longa | Mais contenção e risco de atingir o limite padrão do Prisma para transações interativas, de 5 segundos | Uma consulta indexada e um `createMany`; medir a duração antes e depois |
| FDD-RISK-04 | Cliente lento acumula fila (derivado) | Os eventos dele passam de 10 segundos | Isolamento por webhook e FDD-OBS-02 |
| FDD-RISK-05 | `POST /auth/register` aceita `role: ADMIN` sem autenticação (derivado) | Qualquer pessoa consegue fazer replay | Corrigir antes do deploy (RFC-OPEN-06) |
| FDD-RISK-06 | Vazamento de secret por log ou banco | Terceiros forjam eventos para o cliente | Redação no logger, secret única por endpoint, rotação e definição da RFC-OPEN-07 |
| FDD-RISK-07 | A outbox cresce sem arquivamento | Consultas mais lentas com o tempo | Índice por estado; acompanhar o tamanho até haver arquivamento |
