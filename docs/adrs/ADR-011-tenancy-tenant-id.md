# ADR-011 — Unificar tabelas com tenant_id e escopo global

- status: Accepted
- date: 2022-05-20
- supersedes: [ADR-002](ADR-002-schema-clinica.md)
- depends on: [ADR-010](ADR-010-criptografia-campos.md)

## Contexto

O deploy de 12/04/2022 levou aproximadamente 5h30 para 380 schemas; código novo conviveu com schemas ainda antigos, causando erros. A reunião de 20/05 buscou eliminar crescimento do tempo de migration por clínica e estado misto.

## Opções consideradas

- Migrations paralelas por schema: diminuiriam o tempo, mas preservariam crescimento e estado misto, com risco de carga concorrente no banco.
- Banco por clínica: pioraria migração e gestão de conexões.
- Schema único com RLS: descartado por risco de estado de sessão reaproveitado no pool e falta de domínio do time.
- Schema único com tenant_id e escopo global Eloquent: escolhido.

## Decisão

Unificar as tabelas no schema public, usar tenant_id e BelongsToTenant/TenantScope, identificar clínica pelo usuário ou dono do token e executar migrate uma vez. Só iniciar a migração após a criptografia e conversão da ADR-010. A ata previa tenant_id no payload dos jobs; o HEAD do job envia apenas agendamentoId. Registramos essa diferença, sem corrigir a fonte nem fingir implementação integral da intenção.

**Divergência sobre o motivo:** em #geral, 2023-10-17, Helena atribui a mudança à economia no RDS, e Thiago confirma a redução da conta. A ata de 2022-05-20 afirma explicitamente que a redução era efeito colateral, não motivo. Adotamos a ata por ser contemporânea, registrar alternativas e decisão dos participantes e ser corroborada pelo postmortem. A economia posterior não é negada; a causalidade narrada depois não substitui a evidência da decisão.

## Consequências positivas

A migration passa a acontecer uma vez para todas as clínicas, eliminando a multiplicação por schemas. A ata prevê redução de metadados/conexões como efeito secundário. O Slack de 27/06 relata janela concluída com contagens batendo.

## Consequências negativas

Perde-se a separação física; SQL cru, DB::table ou desativação do escopo podem acessar outra clínica. A ata exige testes e revisão desses usos. O código atual só filtra se houver TenantContext ativo; a análise de risco e dos jobs está no HLD.

## Evidências e data

- Commit [`396964c118618412a1348f5e32f91c7936a3d59d`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/396964c118618412a1348f5e32f91c7936a3d59d): introduz escopo global em 2022-06-07.
- Arquivo [app/Tenancy/TenantScope.php](../../app/Tenancy/TenantScope.php): filtro condicional por tenant.
- Data da decisão e alternativas: [ata de 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md), **2022-05-20**.
- Causa corroborada: [postmortem](../postmortems/2022-04-12-deploy-travado.md).
- Narrativa divergente: [contexto/slack/geral.md](../../contexto/slack/geral.md), **2023-10-17 15:00–15:05**.
- Commit [`08fab1a32bdad056719035be7f9ff32346cc3092`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/08fab1a32bdad056719035be7f9ff32346cc3092): adiciona tenant_id em 09/06.
- Commit [`827b1b71a4f067c7df7db0d2d6683b90d9a07422`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/827b1b71a4f067c7df7db0d2d6683b90d9a07422): remove schemas por clínica em 28/06.
- Commit [`9356b121db7b7a40b395f9a8108f1ccced9e6bb0`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/9356b121db7b7a40b395f9a8108f1ccced9e6bb0): identifica tenant pelo dono do token em 12/07.

## Lacunas — Needs Input

Needs Input: evidência completa do ensaio, plano de volta executável e confirmação da revisão de acessos diretos não estão no repositório. A ausência não autoriza inferir controles implementados.
