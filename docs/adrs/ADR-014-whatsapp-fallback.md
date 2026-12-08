# ADR-014 — Priorizar WhatsApp direto com fallback para SMS

- status: Accepted
- date: 2023-09-12
- amends: [ADR-004](ADR-004-canais-lembrete.md)

## Contexto

O piloto de julho/agosto em 40 clínicas relatou queda de faltas de 18% para 11%. O time decidiu tornar WhatsApp principal, mantendo SMS para falta de consentimento ou falha. A abstração de canais de 2020 foi reaproveitada.

## Opções consideradas

- Manter apenas SMS: preterido pelo custo por mensagem e menor leitura relatados.
- WhatsApp por BSP: dois foram avaliados, mas adicionavam cobrança e intermediário com dados de paciente; nomes não recuperados.
- Cloud API direta da Meta com SMS como fallback: escolhida pela integração simples com template aprovado e HTTP.

## Decisão

Ordenar canais WhatsApp/SMS em CanalComFallback; somente usar WhatsApp para paciente com aceita_whatsapp, caindo para SMS se o canal não aceitar ou lançar erro. Emenda a política de seleção da ADR-004 sem substituir sua interface. O HEAD permite drivers log para desenvolvimento e não envia externamente nesse modo.

## Consequências positivas

Reaproveita CanalLembrete e mantém alternativa de entrega quando WhatsApp não é elegível ou falha. A redução de faltas é um resultado relatado do piloto, restrito às clínicas participantes, não medição nossa nem promessa geral.

## Consequências negativas

Exige aceite no cadastro, template e integração com a Meta, além de manter Twilio. Os BSPs introduziriam custo/intermediário adicionais, razão do descarte. Needs Input: custos efetivos e taxa de sucesso do fallback em produção não foram recuperados.

## Evidências e data

- Commit [`16d93d2f5ca9cd398f70e06a17c8811a35c29fab`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/16d93d2f5ca9cd398f70e06a17c8811a35c29fab): introduz cadeia e WhatsApp principal em 2023-09-12.
- Arquivo [app/Lembretes/CanalComFallback.php](../../app/Lembretes/CanalComFallback.php): seleção e fallback.
- Rastro e data: [contexto/slack/geral.md](../../contexto/slack/geral.md), **2023-09-12 10:00–10:32**.
- Commit [`174d1ba2171ab50deb1b0486cb7c47b5e2623919`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/174d1ba2171ab50deb1b0486cb7c47b5e2623919): adiciona Cloud API em 05/09.
- Commit [`e1dc55ffc4ed867224f84cf2c1d29d423871706f`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/e1dc55ffc4ed867224f84cf2c1d29d423871706f): adiciona aceite em 06/09.
- Arquivo [app/Lembretes/Canais/WhatsAppCloud.php](../../app/Lembretes/Canais/WhatsAppCloud.php): condição de aceite e chamada HTTP.

## Lacunas — Needs Input

Needs Input: nomes e preços dos dois BSPs, estatística completa do piloto e decisão específica da remoção de e-mail em dezembro não aparecem nos rastros.
