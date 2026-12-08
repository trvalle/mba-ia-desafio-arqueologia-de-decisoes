# ADR-007 — Transferir a infraestrutura da VPS para a AWS

- status: Accepted
- date: 2021-06-07

## Contexto

O documento de 2019 descreve uma VPS. No Slack de 07/06/2021 Rafael informa que a migração para AWS terminou na sexta anterior, com RDS, ElastiCache, aplicação e worker. Não foi recuperada a discussão que a decidiu.

## Opções consideradas

- VPS: estado anterior documentado.
- AWS: destino efetivamente implantado.
- Needs Input: não há registro de quais provedores ou alternativas de topologia foram avaliados, nem dos critérios comparativos.

## Decisão

Reconstruir a decisão de mover a operação para AWS com banco e Redis gerenciados. A data **2021-06-07** é a data documental que atesta a decisão já executada, não a data exata de aprovação nem a sexta de conclusão inferida. O commit de remoção do deploy VPS em 08/06 confirma a transição.

## Consequências positivas

RDS e ElastiCache passam a compor a operação relatada. Needs Input: disponibilidade, redução de trabalho ou desempenho como benefícios pretendidos não foram registrados; não os transformamos em motivos.

## Consequências negativas

Needs Input: custos, impactos negativos e trade-offs da migração não foram recuperados. A remoção dos scripts da VPS prova uma mudança de implantação, mas não prova que falta de infraestrutura reproduzível tenha sido consequência discutida ou causada pela migração. As limitações atuais da documentação de produção ficam no [HLD](../HLD.md).

## Evidências e data

- Commit [`cad4e262aea79e3908d6ed40c086e6c8707fd116`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/cad4e262aea79e3908d6ed40c086e6c8707fd116): remove scripts do deploy VPS em 2021-06-08.
- Arquivo [app/Http/Middleware/TrustProxies.php](../../app/Http/Middleware/TrustProxies.php): suporte a execução atrás de proxy.
- Rastro que sustenta a data: [contexto/slack/arquitetura.md](../../contexto/slack/arquitetura.md), **2021-06-07 09:35**.
- [Postmortem de 2022](../postmortems/2022-04-12-deploy-travado.md), contexto de infraestrutura, confirma RDS, ElastiCache e duas instâncias naquele momento.
- Commit [`69b2887b6af87ae28086a233c1d35914f7a477fa`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/69b2887b6af87ae28086a233c1d35914f7a477fa): prepara proxy/balanceador em 2021-05-11.

## Lacunas — Needs Input

Needs Input: data original de aprovação, motivação, alternativas, configuração atual da AWS e evidência de IaC não estão disponíveis. O compose é desenvolvimento e não comprova por si só a produção atual.
