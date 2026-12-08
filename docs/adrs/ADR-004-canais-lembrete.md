# ADR-004 — Introduzir canais de lembrete intercambiáveis para viabilizar SMS

- status: Accepted
- date: 2020-03-10
- amended by: [ADR-014](ADR-014-whatsapp-fallback.md)

## Contexto

Clínicas relatavam que pacientes não liam e-mail; uma clínica registrava 22% de faltas em fevereiro. A demanda por SMS e futura inclusão de WhatsApp motivou retirar o acoplamento do job ao envio específico.

## Opções consideradas

- Melhorar texto/horário mantendo apenas e-mail: descartado, pois a queixa era não abrir e-mail.
- WhatsApp imediato: adiado pela burocracia da integração oficial naquele momento.
- SMS via Twilio por interface CanalLembrete: escolhido. Chamada direta ao Twilio no job foi explicitamente evitada. Outros fornecedores de SMS: Needs Input, não identificados.

## Decisão

Usar CanalLembrete para encapsular o envio; SMS/Twilio e e-mail são implementações na época, com canal global no ambiente. O núcleo desta ADR é o limite de integração por canais. A ADR-014 emenda a seleção global simples com cadeia WhatsApp/SMS; o e-mail foi removido em 2023, mas a abstração permanece.

## Consequências positivas

Permite adicionar um novo canal sem acoplar o job a outro provedor; o Slack de 12/09/2023 relata reaproveitamento da interface com poucas alterações no job. Twilio foi descrito como API simples e com número brasileiro.

## Consequências negativas

Adiciona custo por mensagem e dependência de provedor externo, mencionados na conversa. Na configuração original o canal não era selecionável por clínica; essa limitação foi deliberada.

## Evidências e data

- Commit [`850b301b9730bc3157ab30506e9cbb5809d42bc2`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/850b301b9730bc3157ab30506e9cbb5809d42bc2): introduz CanalLembrete em 2020-03-10.
- Arquivo [app/Lembretes/CanalLembrete.php](../../app/Lembretes/CanalLembrete.php): contrato vigente.
- Rastro e data: [contexto/slack/arquitetura.md](../../contexto/slack/arquitetura.md), **2020-03-10 10:15–10:30**.
- Commit [`8aad430050f5c92105c156df9f0f32b597241d66`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/8aad430050f5c92105c156df9f0f32b597241d66): integra Twilio em 12/03.
- Commit [`5b4aca3d6165cd03e1c2420f945091cd2bd2686f`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/5b4aca3d6165cd03e1c2420f945091cd2bd2686f): remove canal de e-mail em 2023-12-05.

## Lacunas — Needs Input

Needs Input: valores comerciais completos e avaliação de outros provedores SMS não constam das fontes. Não há justificativa recuperada específica para a data da remoção do e-mail.
