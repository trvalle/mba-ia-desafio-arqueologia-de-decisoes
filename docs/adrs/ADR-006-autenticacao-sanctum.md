# ADR-006 — Autenticar o app com tokens opacos do Sanctum

- status: Accepted
- date: 2021-02-17
- relates to: [ADR-005](ADR-005-api-rest-versionada.md)

## Contexto

A autenticação do app precisava permitir revogação após perda do aparelho ou bloqueio do paciente. A discussão ocorre junto da API, mas escolhe um mecanismo de segurança distinto do contrato REST.

## Opções consideradas

- JWT stateless com tymon/jwt-auth: proposto pela experiência anterior de Beatriz.
- JWT com blacklist ou refresh/vida curta: discutido, mas considerado reinvenção de sessão para resolver revogação.
- Sanctum com token persistido: escolhido por revogação simples e integração oficial Laravel.

## Decisão

Usar Sanctum para tokens por dispositivo, com persistência e possibilidade de revogar removendo o registro. O código cria tokens nomeados pelo dispositivo, mas não garante exclusividade de um token por aparelho nem expõe uma rota de revogação. O painel conserva autenticação de sessão própria.

## Consequências positivas

Revogação por remoção de registro e menos uma dependência de terceiros foram benefícios expressos no Slack.

## Consequências negativas

O mecanismo deixa de ser stateless e depende da tabela de tokens, comprovada na migration. As fontes não quantificam custo de consulta nem registram outros prejuízos de operação.

## Evidências e data

- Commit [`4381c6bdf5612e4cd1f7d14a301e9133456816bc`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/4381c6bdf5612e4cd1f7d14a301e9133456816bc): instala Sanctum em 2021-03-02.
- Arquivo [app/Http/Controllers/Api/V1/AuthController.php](../../app/Http/Controllers/Api/V1/AuthController.php): valida credenciais e cria token.
- Rastro e data: [contexto/slack/arquitetura.md](../../contexto/slack/arquitetura.md), **2021-02-17 10:20–10:30**.
- Arquivo [database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php](../../database/migrations/2019_12_14_000001_create_personal_access_tokens_table.php): persistência de tokens; data do nome da migration não é a data da decisão.

## Lacunas — Needs Input

Needs Input: política operacional de expiração, revogação e limpeza por dispositivo não foi recuperada. Não afirmamos que a capacidade da biblioteca equivale a uma tela ou endpoint implementado.
