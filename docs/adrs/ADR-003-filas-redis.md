# ADR-003 — Processar lembretes em fila Redis com worker dedicado

- status: Accepted
- date: 2020-02-12

## Contexto

No Slack de 11/02, o comando síncrono levava 14 minutos e o cron o chamava a cada 10 minutos, causando sobreposição e duplicação. SMTP lento e crescimento além das três clínicas tornaram o processamento síncrono insuficiente.

## Opções consideradas

- Apenas withoutOverlapping no envio síncrono: paliativo que evitaria sobreposição, mas atrasaria lembretes.
- Driver database: rejeitado por polling/locks no Postgres já pressionado e dúvida sobre schema da tabela jobs.
- SQS: rejeitado porque a empresa ainda não estava na AWS.
- Redis com worker dedicado: escolhido.

## Decisão

O comando lembretes:enfileirar seleciona agendamentos e despacha EnviarLembreteAgendamento para notificacoes. O worker processa fora do scheduler. Adotar também proteção contra reenfileiramento e sobreposição. Os ajustes de timeout de 2024 são tuning dessa decisão, não outra arquitetura.

## Consequências positivas

O Slack de 17/02 relata seleção em três segundos e o de 18/02 ausência de reclamações de duplicidade desde a entrada. São relatos históricos, não medições realizadas nesta investigação. O envio deixa de bloquear a seleção de todos os lembretes.

## Consequências negativas

A decisão acrescenta um container Redis e um worker dedicado, explicitamente acordados no Slack de 12/02/2020. Needs Input: não foram recuperados custos operacionais ou desvantagens avaliadas para a alternativa escolhida. A análise atual de entrega duplicada fica exclusivamente na seção de riscos do [HLD](../HLD.md).

## Evidências e data

- Commit [`e4cf1d529e4d30ee85d420fffeab644f8dae13a1`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/e4cf1d529e4d30ee85d420fffeab644f8dae13a1): adiciona Redis e worker em 2020-02-12.
- Arquivo [app/Console/Commands/EnfileirarLembretes.php](../../app/Console/Commands/EnfileirarLembretes.php): seleção e cache de enfileiramento.
- Rastro e data: [contexto/slack/arquitetura.md](../../contexto/slack/arquitetura.md), **2020-02-12 10:25–10:29**, fechamento da decisão.
- Commit [`2fb26b9ebbc342e65fed1f6393d6ac6b0b666f3d`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/2fb26b9ebbc342e65fed1f6393d6ac6b0b666f3d): job em 13/02.
- Commit [`d79772dcc23b7b2158cfb6e051cba7285b812311`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/d79772dcc23b7b2158cfb6e051cba7285b812311): comando passa a enfileirar em 17/02.
- Commit [`8142e75d0b2ee1555c2af49408d22b04ab9c85ae`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/8142e75d0b2ee1555c2af49408d22b04ab9c85ae): proteção de duplicados em 27/02.

## Lacunas — Needs Input

Needs Input: não há benchmark comparativo completo dos drivers nem evidência de uma revisão do SQS depois da migração AWS. Não presumimos que ocorreu.
