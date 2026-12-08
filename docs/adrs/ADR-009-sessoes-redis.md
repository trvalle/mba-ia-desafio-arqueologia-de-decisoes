# ADR-009 — Compartilhar sessões do painel em Redis

- status: Accepted
- date: 2021-08-10
- relates to: [ADR-008](ADR-008-anexos-s3.md)

## Contexto

Na mesma ocorrência dos anexos, usuários eram deslogados quando as requisições alternavam entre instâncias. A sessão permanecia em arquivo local. Trata-se de estado de autenticação, distinto do armazenamento de documentos.

## Opções consideradas

- Sessão em arquivo: mecanismo anterior que falhava com alternância de instâncias.
- Sessão Redis: escolhido aproveitando o ElastiCache já existente.
- Needs Input: não há avaliação registrada de sessão em banco, cookie ou afinidade no balanceador.

## Decisão

Configurar SESSION_DRIVER=redis para compartilhar sessões entre instâncias. A escolha não muda a autenticação por tokens do app.

## Consequências positivas

Remove a dependência do arquivo de sessão local. Em 18/08 o Slack confirma sessões no Redis e retorno a duas instâncias.

## Consequências negativas

As sessões passam a depender do Redis, como evidencia config/session.php. Needs Input: não foram documentados incidentes ou trade-offs negativos específicos nem estratégia de indisponibilidade para sessões.

## Evidências e data

- Commit [`4e96d46f731cf5273a2774d0e6f9f52b987d6af6`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/4e96d46f731cf5273a2774d0e6f9f52b987d6af6): altera sessões para Redis em 2021-08-17.
- Arquivo [config/session.php](../../config/session.php): driver padrão Redis.
- Rastro e data da decisão: [contexto/slack/arquitetura.md](../../contexto/slack/arquitetura.md), **2021-08-10 10:46–11:13**; a implementação ocorre depois, em 17/08.

## Lacunas — Needs Input

Needs Input: alternativas avaliadas e critérios de disponibilidade/retenção da infraestrutura de sessões não constam dos rastros.
