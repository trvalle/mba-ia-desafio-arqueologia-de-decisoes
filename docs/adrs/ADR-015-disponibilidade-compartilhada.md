# ADR-015 — Compartilhar regras de disponibilidade em serviço interno

- status: Accepted
- date: 2025-01-21

## Contexto

Em janeiro o histórico extrai cálculos da agenda para App\Agenda\Disponibilidade; em fevereiro a API passa a usá-lo. O serviço reúne horários livres, conflitos e bloqueios. Não há rastro explicando a motivação dessa extração.

## Opções consideradas

- Serviço interno compartilhado no monólito: comprovado pelo diff.
- Código nos controladores: estado anterior comprovado.
- Needs Input: não há alternativas debatidas nem prova de que microsserviço tenha sido considerado nesta decisão.

## Decisão

Concentrar cálculo de horários/conflitos/bloqueios em App\Agenda\Disponibilidade, consumido pelo painel e API. A data é o primeiro commit da extração; a adoção pela API se completa em 18/02. Não se trata do microsserviço previsto para 2020 na documentação antiga.

## Consequências positivas

O HEAD comprova compartilhamento do componente entre controladores e uma suíte específica para ele. Needs Input: intenção de reduzir duplicação, melhorar testes ou corrigir divergências é plausível, mas não está documentada como motivo da decisão.

## Consequências negativas

A alteração passa a afetar consumidores de uma regra compartilhada; essa dependência é verificável pelas chamadas. Needs Input: não há trade-offs discutidos, consequências negativas medidas ou relato de incidente motivador.

## Evidências e data

- Commit [`e3b22522a2d372e212768e44a73b79c11eb419ce`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/e3b22522a2d372e212768e44a73b79c11eb419ce): extrai serviço em 2025-01-21, primeiro registro técnico e data adotada.
- Arquivo [app/Agenda/Disponibilidade.php](../../app/Agenda/Disponibilidade.php): implementação compartilhada.
- Rastros: nenhuma discussão correspondente encontrada nos exports fornecidos.
- Commit [`a09664adfd87a37aa3a48698bb234e40134a7632`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/a09664adfd87a37aa3a48698bb234e40134a7632): testa serviço em 23/01.
- Commit [`8cd4f7d229c8e4a459e66ae8e84114a991e2b167`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/8cd4f7d229c8e4a459e66ae8e84114a991e2b167): API passa a consumir serviço em 18/02.
- Arquivo [app/Http/Controllers/Api/V1/HorarioController.php](../../app/Http/Controllers/Api/V1/HorarioController.php): consumidor da API.

## Lacunas — Needs Input

Needs Input: data da aprovação humana, objetivo original, alternativas e trade-offs não foram recuperados. Código prova mudança e dependência, não a intenção de quem a fez.
