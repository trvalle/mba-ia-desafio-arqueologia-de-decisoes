# ADR-001 — Construir o produto como monólito Laravel com Blade

- status: Accepted
- date: 2019-04-02

## Contexto

O MVP precisava atender três clínicas em três meses. Rafael e Juliana já dominavam PHP/Laravel; as telas previstas eram formulários e listagens. A ata registra a escolha, embora o skeleton e a remoção do frontend já tenham commits em 01/04.

## Opções consideradas

- Monólito PHP/Laravel e renderização Blade: escolhido.
- Backend Node e SPA React: descartados pela falta de experiência real da equipe e pela curva de aprendizado incompatível com o prazo.

## Decisão

Construir painel e regras no mesmo projeto Laravel, com views Blade no servidor, sem frontend separado. A API acrescentada em 2021 permanece no monólito. A previsão de um microsserviço de agenda em docs/ARQUITETURA.md era futuro possível; o HEAD não a implementa.

## Consequências positivas

Conforme a ata, aproveita experiência existente e evita manter dois projetos no MVP. O HEAD conserva views e controladores no mesmo projeto.

## Consequências negativas

Needs Input: a ata não registra consequências negativas específicas da escolha. Ela afirma que as telas do MVP não precisavam ser muito dinâmicas; isso não prova incapacidade técnica do Blade nem um prejuízo da decisão. Uma eventual revisão para front mais rico é apenas possibilidade mencionada.

## Evidências e data

- Commit [`92b00f0e34422d1bbdec3530c7f7677bfaa929cc`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/92b00f0e34422d1bbdec3530c7f7677bfaa929cc): remove frontend do skeleton em 2019-04-01.
- Arquivo [resources/views/layouts/painel.blade.php](../../resources/views/layouts/painel.blade.php): layout renderizado pelo servidor.
- Rastro: [ata de 2019-04-02](../../contexto/atas/2019-04-02-kickoff-tecnico.md), seção 2, decisão explícita em **2019-04-02**, data adotada; o início da implementação em 01/04 não é usado como prova do motivo.

## Lacunas — Needs Input

Needs Input: impactos negativos medidos posteriormente, critérios de uma eventual revisão e avaliação posterior da alternativa React não foram recuperados. Não atribuímos uma decisão de microsserviços à previsão do documento antigo.
