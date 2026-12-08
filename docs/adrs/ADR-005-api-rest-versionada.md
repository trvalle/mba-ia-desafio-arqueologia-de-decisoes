# ADR-005 — Expor API REST com versão na URL

- status: Accepted
- date: 2021-02-17

## Contexto

O app do paciente precisava consultar horários, marcar, listar e cancelar agendamentos. Aplicativos de loja podem ficar meses sem atualização, exigindo preservar contratos.

## Opções consideradas

- REST com /api/v1 na URL: escolhido.
- Versão em header: discutida e preterida pela facilidade de identificar versão nos logs e rotear por URL.
- GraphQL: aparece como intenção futura no documento de 2019, não como alternativa comprovadamente debatida na reunião de 2021.

## Decisão

Publicar REST versionado no mesmo monólito. Mudanças incompatíveis deveriam usar nova versão mantendo a anterior durante a transição. O HEAD contém apenas v1; não inventamos v2 ou endpoint de reagendamento separado.

## Consequências positivas

A URL torna a versão visível e facilita roteamento e configuração da base URL do app, conforme o Slack. Preserva espaço para contratos de versões antigas.

## Consequências negativas

A política requer sustentar contratos antigos enquanto clientes não migram; esta necessidade é explícita na conversa. Não há evidência de custo efetivo de manter v2 porque ela não foi implementada.

## Evidências e data

- Commit [`e75f6080ff8b83a1ecdb9754a02260f4eaa3c467`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/e75f6080ff8b83a1ecdb9754a02260f4eaa3c467): inicia login REST em 2021-03-04.
- Arquivo [routes/api.php](../../routes/api.php): rotas efetivas sob v1.
- Rastro e data: [contexto/slack/arquitetura.md](../../contexto/slack/arquitetura.md), **2021-02-17 10:10–10:16 e 10:30**; em 2023-08-01 o app ainda usa v1.
- Commit [`5d1b376bcff091eec242a19917bb923bbaf79abc`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/5d1b376bcff091eec242a19917bb923bbaf79abc): agendamentos do paciente em 2021-03-11.

## Lacunas — Needs Input

Needs Input: política de descontinuação e critérios formais de incompatibilidade não foram recuperados. O workspace Postman citado não está disponível; usamos as rotas reais.
