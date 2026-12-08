# ADR-012 — Publicar mudanças de status como eventos internos

- status: Accepted
- date: 2022-10-04

## Contexto

O histórico introduz AgendamentoStatusAlterado e faz controladores chamarem alterarStatus. Dois dias depois, um listener registra a mudança. Não há discussão correspondente nos rastros fornecidos.

## Opções consideradas

- Evento Laravel interno: implementação comprovada.
- Needs Input: não há registro de comparação com chamadas diretas, observers, broker ou outros padrões; não apresentamos essas possibilidades como alternativas historicamente consideradas.

## Decisão

Centralizar a alteração de status no model e despachar AgendamentoStatusAlterado, com consumidores registrados no EventServiceProvider. O escopo é evento interno síncrono; não há broker de eventos, event sourcing ou listener de domínio em fila comprovado. AvisarListaEspera foi adicionado em 2023 como outro consumidor.

## Consequências positivas

O código evidencia que os dois controladores usam o mesmo ponto de emissão e que consumidores podem reagir ao evento. Esses são efeitos estruturais observáveis; Needs Input: não há motivo ou benefício pretendido registrado para a escolha original.

## Consequências negativas

Os listeners passam a participar da chamada síncrona; o despacho ocorre depois do save. Isso é observável no código, não evidência de um trade-off deliberado. Needs Input: avaliação histórica de falhas, consistência e custos dessa escolha.

## Evidências e data

- Commit [`8aad4ed19f20dd9810bcc786988511cd9442b0ff`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/8aad4ed19f20dd9810bcc786988511cd9442b0ff): introduz evento em 2022-10-04, data adotada como primeiro registro técnico.
- Arquivo [app/Models/Agendamento.php](../../app/Models/Agendamento.php): método alterarStatus e despacho.
- Rastros: nenhuma explicação da motivação localizada no material exportado.
- Commit [`9c5c3ab1cb193d5c8adb19698500904d81600284`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/9c5c3ab1cb193d5c8adb19698500904d81600284): adiciona listener de log em 06/10.
- Arquivo [app/Providers/EventServiceProvider.php](../../app/Providers/EventServiceProvider.php): mapeamento dos consumidores.
- Commit [`3f249420ac7606110f1b7816dbcbea99f174ee0b`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/3f249420ac7606110f1b7816dbcbea99f174ee0b): acrescenta consumidor da lista de espera em 2023-11-14.

## Lacunas — Needs Input

Needs Input: por que escolher eventos neste momento, alternativas efetivamente avaliadas e consequências esperadas. O nome AvisarListaEspera não prova entrega de mensagem: a implementação apenas marca avisado_em e registra log.
