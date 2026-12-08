# ADR-002 — Isolar cada clínica em um schema PostgreSQL

- status: Superseded
- date: 2019-04-02
- superseded by: [ADR-011](ADR-011-tenancy-tenant-id.md)

## Contexto

A ata do kickoff registra orientação jurídica para isolamento forte dos dados sensíveis de saúde. A arquitetura de 2019 descreve public para dados comuns e clinica_<slug> para tabelas clínicas.

## Opções consideradas

- Um schema por clínica: escolhido.
- Tabelas compartilhadas com clinica_id: descartadas porque uma consulta sem filtro poderia expor outra clínica.

## Decisão

Identificar a clínica pelo usuário e ajustar o search_path; executar migrations em cada schema. Esta é a decisão histórica, substituída pela ADR-011 em 2022. Não constitui recomendação jurídica nem arquitetura vigente.

## Consequências positivas

A separação de tabelas reduz o risco específico de uma consulta comum esquecer o filtro de clínica, motivo registrado no kickoff.

## Consequências negativas

Exige provisionar schemas e repetir migrations. O postmortem de 12/04/2022 registra 380 schemas, aproximadamente 5h30 e versões de schema coexistindo com código novo. Isso é consequência observada depois, não justificativa conhecida no kickoff.

## Evidências e data

- Commit [`7a4da6ad5a62eb8a38caf923518d32ca734cfd84`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/7a4da6ad5a62eb8a38caf923518d32ca734cfd84): implementa migrations separadas e search_path em 2019-05-08.
- Arquivo [docs/ARQUITETURA.md](../../docs/ARQUITETURA.md): descrição histórica do middleware e dos schemas.
- Rastro e data da decisão: [ata de 2019-04-02](../../contexto/atas/2019-04-02-kickoff-tecnico.md), seção 3, **2019-04-02**.
- Consequência posterior: [postmortem](../postmortems/2022-04-12-deploy-travado.md).

## Lacunas — Needs Input

Needs Input: não há parecer jurídico original anexado; registramos a orientação relatada na ata, sem afirmar que a LGPD impunha tecnicamente schemas separados.
