# Decisões arquiteturais da Horalis

Este índice reconstrói decisões de 2019 a 2025. O código de referência é o commit base `683762ff17c93179b597bb06c703a80d82d82d06`; os commits posteriores desta entrega alteram somente documentação. Comece pelo [HLD](../HLD.md) para conhecer o sistema atual ou pela linha do tempo para entender como ele chegou lá.

## Método de leitura

Cada ADR separa decisão, motivo documentado, efeito verificável no código e lacuna **Needs Input**. Datas de atas e mensagens são as datas do conteúdo, não as do export em 2026. Quando não há aprovação registrada, usamos um commit ou atestado documental da implantação e declaramos essa limitação. Status são os do curso: `Accepted` não significa que conhecemos o porquê; `Superseded` preserva uma decisão substituída; `Rejected` registra o descarte de uma proposta arquitetural após experimento.

O código confirma mecanismos; os rastros sustentam motivos. O documento [ARQUITETURA.md de 2019](../ARQUITETURA.md) é uma fonte histórica, não o estado atual. Não transformamos previsões em decisões executadas. Consulte [a auditoria e a rastreabilidade](auditoria.md) para os controles de entrega e as limitações da investigação.

## Linha do tempo

| ADR | Decisão | Status | Data |
|---|---|---|---|
| 001 | [Construir o produto como monólito Laravel com Blade](ADR-001-monolito.md) | Accepted | 2019-04-02 |
| 002 | [Isolar cada clínica em um schema PostgreSQL](ADR-002-schema-clinica.md) | Superseded | 2019-04-02 |
| 003 | [Processar lembretes em fila Redis com worker dedicado](ADR-003-filas-redis.md) | Accepted | 2020-02-12 |
| 004 | [Introduzir canais de lembrete intercambiáveis para viabilizar SMS](ADR-004-canais-lembrete.md) | Accepted | 2020-03-10 |
| 005 | [Expor API REST com versão na URL](ADR-005-api-rest-versionada.md) | Accepted | 2021-02-17 |
| 006 | [Autenticar o app com tokens opacos do Sanctum](ADR-006-autenticacao-sanctum.md) | Accepted | 2021-02-17 |
| 007 | [Transferir a infraestrutura da VPS para a AWS](ADR-007-infraestrutura-aws.md) | Accepted | 2021-06-07 |
| 008 | [Armazenar anexos em S3 privado com URLs temporárias](ADR-008-anexos-s3.md) | Accepted | 2021-08-10 |
| 009 | [Compartilhar sessões do painel em Redis](ADR-009-sessoes-redis.md) | Accepted | 2021-08-10 |
| 010 | [Criptografar CPF e notas clínicas com busca por hash de CPF](ADR-010-criptografia-campos.md) | Accepted | 2022-05-04 |
| 011 | [Unificar tabelas com tenant_id e escopo global](ADR-011-tenancy-tenant-id.md) | Accepted | 2022-05-20 |
| 012 | [Publicar mudanças de status como eventos internos](ADR-012-eventos-agendamento.md) | Accepted | 2022-10-04 |
| 013 | [Rejeitar a adoção de Scout e Meilisearch após o experimento](ADR-013-rejeitar-meilisearch.md) | Rejected | 2023-06-06 |
| 014 | [Priorizar WhatsApp direto com fallback para SMS](ADR-014-whatsapp-fallback.md) | Accepted | 2023-09-12 |

## Relações

As setas usam o sentido do termo indicado. Uma seta representa cada par, incluindo a relação inversa quando presente nos metadados. A dependência 011 → 010 é condição de migração explicitamente registrada na ata; não adicionamos dependências apenas por proximidade temporal.

```mermaid
flowchart TD
    A001["001 · Monólito Laravel/Blade"]
    A002["002 · Schema por clínica · Superseded"]
    A003["003 · Filas Redis"]
    A004["004 · Canais de lembrete"]
    A005["005 · API REST versionada"]
    A006["006 · Sanctum"]
    A007["007 · Infraestrutura AWS"]
    A008["008 · Anexos S3"]
    A009["009 · Sessões Redis"]
    A010["010 · Criptografia de campos"]
    A011["011 · tenant_id e escopo global"]
    A012["012 · Eventos internos"]
    A013["013 · Meilisearch · Rejected"]
    A014["014 · WhatsApp com fallback"]
    A011 -->|supersedes| A002
    A011 -->|depends on| A010
    A014 -->|amends| A004
    A006 ---|relates to| A005
    A008 ---|relates to| A009
```

## Candidatos que não pediram ADR

Aplicamos os **3 Es: estrutural, evidente e estável**. Uma alteração evidente e duradoura ainda pode ser manutenção local; uma proposta rejeitada pode ser arquitetural, como a ADR-013. Volume do diff não determina relevância arquitetural.

| Candidato e evidência | Estrutural? | Evidente? | Estável? | Por que ficou de fora |
|---|---|---|---|---|
| Troca de php-cs-fixer por Pint e formatação — `d179407`, `97ab0bf`; [Slack geral, 2023-01-10](../../contexto/slack/geral.md) | Não muda fronteiras, dados ou comportamento do produto | Sim, commits e configuração | A ferramenta pode permanecer; isso não a torna arquitetura | Convenção/ferramenta de estilo; o tamanho do diff não constitui decisão arquitetural |
| Hotfix do fuso dos lembretes — `81c9949`; [Slack geral, 2022-11-08](../../contexto/slack/geral.md) | Não estabelece nova estrutura; corrige cálculo no mecanismo existente | Sim, causa e hotfix explícitos | Correção duradoura do comportamento esperado | Bugfix, não escolha de arquitetura; os fusos reais são descritos no HLD |
| Timeout, tries e backoff — `83763e2`; [Slack arquitetura, 2024-03-12](../../contexto/slack/arquitetura.md) | Não muda fila, worker ou canais | Sim, valores e incidente descritos | Parâmetros são ajustáveis conforme operação | Tuning operacional da ADR-003, sem nova fronteira ou tecnologia |
| Upgrade Laravel 10/PHP 8.2 — `40d1dc9`; [Slack arquitetura, 2023-07-05](../../contexto/slack/arquitetura.md) | Não altera a arquitetura/contrato segundo o rastro | Sim, dependências e Dockerfile | Versões permanecem até próximo upgrade | Atualização de dependências; o próprio rastro diz que não muda a API |
| Validação do horário de fim — `bb17563` | Não, corrige validação de domínio local | Sim, diff do commit | Regra corrigida persiste | Correção funcional, não decisão estrutural |
| Cores/layout do painel — `9a0c509`, `034da54` | Não, apresentação visual | Sim, views/CSS | Visual pode ser duradouro, mas não define arquitetura | Ajuste de UI sem mudança de fronteiras/integrações |
| Campo de convênio — `bc6e413` | Campo funcional isolado, não novo modelo de isolamento | Sim, migration | Dado persistente | O incidente causado por seu deploy motiva a ADR-011; a inclusão do campo em si não é essa decisão |
| Extração da disponibilidade para classe compartilhada — `e3b2252`, `a09664a`, `8cd4f7d`; [serviço atual](../../app/Agenda/Disponibilidade.php) | Altera organização interna; não há evidência suficiente de uma escolha arquitetural autônoma além da refatoração/reutilização | Sim, extração, consumidores e testes no Git | Sim, permanece no HEAD | Após reavaliação, tratamos como refatoração interna. O compartilhamento é relevante para o HLD/C3, mas não basta, neste caso, para afirmar uma decisão arquitetural histórica separada |

A extração de disponibilidade de 2025 foi inicialmente registrada como ADR-015 e reclassificada nesta reauditoria. Há uma leitura defensável de mudança de estrutura em nível de componente, mas faltam evidências para distinguir essa intenção arquitetural de uma extração local de código. Preferimos documentar o fato no HLD/C3 e a triagem aqui; isso não afirma conhecer a classificação privada do professor. O histórico de 2024–2025 foi examinado mesmo sem gerar uma ADR para cada ano.

## Limites do levantamento

As 14 ADRs não equivalem a uma promessa de inventário completo de toda decisão possível. Sentry (`2bc64ae`) é uma integração estrutural comprovada e aparece no HLD; ficou fora da seleção desta entrega, **não** foi classificado como caso proibido pelos 3 Es. Lembretes síncronos e armazenamento local são antecedentes documentados nas respectivas ADRs. GraphQL e microsserviço de agenda constam somente como planos de 2019, sem implementação encontrada no HEAD; push notification mencionada no chat tampouco comprova uma integração atual.

A lista interna do avaliador não foi disponibilizada. A cobertura foi conferida contra código, histórico, rastros e critérios públicos, sem alegar acesso a essa lista.
