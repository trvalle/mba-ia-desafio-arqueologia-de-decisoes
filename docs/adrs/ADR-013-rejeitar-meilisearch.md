# ADR-013 — Rejeitar a adoção de Scout e Meilisearch após o experimento

- status: Rejected
- date: 2023-06-06

## Contexto

Clínicas grandes reclamavam da busca por nome com erros ou sem acento. Em 09/05 o CTO autorizou experimento de duas semanas, não uma adoção definitiva. A PoC indexou pacientes, mas houve índice desatualizado após reinício.

## Opções consideradas

- Adotar Scout + Meilisearch: experimentado e rejeitado.
- Permanecer com busca no banco: mantido por atender ao volume atual. Melhorar o filtro no futuro é uma possibilidade citada, não nova decisão implementada nesta ADR.

## Decisão

Não consolidar o buscador como arquitetura do produto; reverter integração, indexação e container. Status Rejected representa o destino da proposta após a PoC, e não Superseded: não foi recuperada uma aceitação definitiva anterior. Não criar ADR separada para cada revert.

## Consequências positivas

Evita manter serviço, índice, reindexação, backup e alertas cujo ganho foi julgado pequeno para o volume (maior clínica com cerca de 30 mil pacientes, segundo Thiago). Esses motivos constam do encerramento do experimento.

## Consequências negativas

A busca tolerante a erros/acento que motivou o experimento deixa de estar disponível por essa integração. As fontes não comprovam solução substituta dessa experiência; não presumimos melhoria posterior do filtro.

## Evidências e data

- Commit [`a9de541185860b5e164fdb14b2c329185673d6e7`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/a9de541185860b5e164fdb14b2c329185673d6e7): reverte indexação em 2023-06-06.
- Arquivo [app/Http/Controllers/PacienteController.php](../../app/Http/Controllers/PacienteController.php): busca atual no banco.
- Rastro e data: [contexto/slack/geral.md](../../contexto/slack/geral.md), **2023-06-06 10:30–10:35**; antecedentes em 09/05 e falha em 24/05.
- Commit [`307e5646c83b09b9c5473f5ad69b03268945080b`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/307e5646c83b09b9c5473f5ad69b03268945080b): remove Meilisearch do compose no mesmo dia.
- Commit [`c99efbbac1a1724a64b197d73d141070b8cf849b`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/c99efbbac1a1724a64b197d73d141070b8cf849b): remove Scout no mesmo dia.
- Commit [`a08461fc0cb50af41cc54b34c174871369376799`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/a08461fc0cb50af41cc54b34c174871369376799): inicia PoC em 2023-05-16.

## Lacunas — Needs Input

Needs Input: números completos do teste, comparação de latência/qualidade e custos não constam dos rastros. Não inventamos benchmarks para sustentar o descarte.
