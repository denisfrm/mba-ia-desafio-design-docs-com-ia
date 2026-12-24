# ADR-004: HMAC-SHA256 com secret por endpoint

## Status

Aceito. Decidido em `[09:22] Sofia`. A implementação passa por revisão de segurança antes do deploy (`[09:46] Sofia`).

## Contexto

O sistema envia dados de pedidos para endpoints fora da nossa infraestrutura. O cliente precisa confirmar que a requisição veio de nós e que o conteúdo não foi alterado (`[09:19] Sofia`). Um cliente já vazou uma secret em log da própria aplicação (`[09:22] Diego`), portanto trocar a secret tem que ser parte do desenho.

## Decisão

Vamos assinar o corpo de cada requisição com HMAC-SHA256 e enviar o resultado no header `X-Signature`.

- Cada endpoint de webhook tem uma secret única (`[09:21] Sofia`).
- A plataforma gera a secret e a devolve na criação (`[09:31] Marcos`).
- O cliente pode pedir uma nova secret pela API. A antiga continua válida por 24 horas em paralelo (`[09:21] Sofia`).

Dois detalhes não foram definidos na reunião e são propostas derivadas, especificadas no [FDD](../FDD.md):

- Durante as 24 horas, `X-Signature` leva duas assinaturas, uma com cada secret. O cliente aceita a requisição se qualquer uma conferir.
- Uma nova rotação dentro dessa janela é recusada, para que a secret antiga cumpra o prazo inteiro.

## Alternativas Consideradas

### Secret global da plataforma

Seria mais simples de guardar e operar. Descartada porque um único vazamento comprometeria todos os clientes (`[09:21] Sofia`).

### Assinatura assimétrica

Alternativa plausível, não discutida na reunião. A plataforma assinaria com chave privada e publicaria a chave pública, sem segredo compartilhado. O HMAC-SHA256 prevalece por ser o padrão de mercado, com biblioteca disponível para os clientes (`[09:20] Sofia`).

## Consequências

**Positivas**

- O cliente verifica a origem e a integridade do corpo.
- Um vazamento afeta um só endpoint.
- A rotação não interrompe a integração.

**Negativas**

- A plataforma precisa da secret original para assinar, então guardar só um hash não serve. A proteção dela no banco não foi discutida e está em aberto no [RFC](../RFC.md).
- A assinatura cobre só o corpo. O header `X-Timestamp` pode ser alterado sem invalidá-la, o que também está em aberto no RFC.
- Se a secret nova vazar durante a janela de 24 horas, a recusa de nova rotação impede a troca imediata.

**Trade-off:** aceitamos guardar uma secret recuperável por endpoint em troca de uma verificação que o cliente implementa com facilidade.
