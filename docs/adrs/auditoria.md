# Auditoria, rastreabilidade e estado da entrega

Data da execução: **2026-12-07**, fuso de referência America/Sao_Paulo. Base: `683762ff17c93179b597bb06c703a80d82d82d06`, confirmado com `git ls-remote` do upstream. Destino: fork público `trvalle/mba-ia-desafio-arqueologia-de-decisoes`, branch `main`. Clone completo, 163 commits no histórico de entrada, sem alterações do usuário na pasta clonada.

## Escopo e interpretação

Esta é uma entrega documental. As 26 linhas abaixo correspondem, na mesma ordem, às caixas de verificação do enunciado original. Todos são requisitos obrigatórios; os demais artefatos de engenharia, execução da aplicação e testes funcionais não são requisitos deste desafio. Não foram alterados código, configuração, testes ou rastros. O relatório HTML complementar foi separado do fork.

Critérios que citam a **lista interna do professor** foram avaliados contra as fontes públicas e por leitura independente, sem alegar acesso à lista privada. `PASS observável` significa evidência pública suficiente na revisão, não confirmação dessa lista. Não há nota atribuída nem garantia de cobertura privada. As conclusões de segurança são inspeção estática, não exploração ou certificação.

## Matriz de rastreabilidade

| ID | Requisito obrigatório | Implementação / evidência obtida | Verificação / critério de aceite | Resultado |
|---|---|---|---|---|
| R01 | ADRs: quantidade, sequência e cronologia | 14 arquivos ADR-001 a ADR-014; datas de 2019-04-02 a 2023-09-12; histórico examinado até 2025 | Contagem, regex de nomes e ordenação das datas | PASS |
| R02 | ADRs: metadados e seções MADR | Status/data e contexto, opções, decisão, consequências positivas/negativas em cada arquivo | Inspeção de formato e revisão independente | PASS |
| R03 | ADRs: uma decisão por registro | REST/Sanctum e S3/sessões separados; unidade das demais revisada | Revisão semântica contra fontes | PASS |
| R04 | ADRs: hashes e arquivos reais | Hashes resolvidos com git cat-file; fontes existentes no HEAD/histórico | Resolução de hashes, caminhos e links | PASS |
| R05 | ADRs: data sustentada e janela | Datas confrontadas com conteúdo dos rastros/commits; ADR-007 explicita data documental | Revisão cronológica; janela privada do professor indisponível | PASS observável |
| R06 | ADRs: cobertura mínima de 8 decisões | 14 decisões estruturais identificadas independentemente nas fontes | Cobertura pública revisada; correspondência à lista privada não verificável | PASS observável |
| R07 | ADRs: ausência de casos não arquiteturais | Oito exclusões justificadas; nenhuma correção/tuning virou ADR | Revisão dos 3 Es; lista privada não acessível | PASS observável |
| R08 | ADRs: relações e ciclo de vida | 002↔011 substituição; 004↔014 emenda; 011→010 dependência | Reciprocidade, links, Superseded e grafo | PASS |
| R09 | ADRs: Needs Input | Lacunas explícitas, especialmente AWS e eventos | Leitura das justificativas contra rastros incompletos | PASS |
| R10 | ADRs: divergência de motivo | ADR-011 preserva narrativa de economia e adota ata por contemporaneidade/postmortem | Comparação ata 2022-05-20 versus Slack 2023-10-17 | PASS |
| R11 | Índice: linha do tempo completa | 14 linhas com número, título, status, data e link | Comparação com metadados de cada ADR | PASS |
| R12 | Índice: Mermaid e correspondência | 5 pares, sem relação extra/ausente; renderização CLI exit 0 | Mermaid CLI 12.2.0, comparação do grafo e inspeção no GitHub | PASS |
| R13 | Índice: no mínimo 4 exclusões | 8 candidatos, cada um com hash/rastro e 3 Es | Revisão independente e resolução dos hashes | PASS |
| R14 | HLD: dez seções | Objetivo, arquitetura, componentes, fluxo, dados, interfaces, escala, segurança, observabilidade, riscos | Inspeção do HLD | PASS |
| R15 | HLD: estado atual | 7 serviços Compose; retirados não apresentados como atuais | Comparação com compose, rotas, models, serviços e configuração | PASS |
| R16 | HLD: links às ADRs vigentes | Escolhas atuais remetem às ADRs correspondentes | Verificação de links e semântica | PASS |
| R17 | C4: três níveis em PlantUML | horalis-c1.puml, horalis-c2.puml, horalis-c3.puml; biblioteca C4 | Inspeção dos includes/nomes | PASS |
| R18 | C4: compilação | 3 diagramas com checkonly exit 0 | PlantUML 1.2026.10 / Java 21.0.13.1; render PNG/SVG | PASS |
| R19 | C4: conteúdo e protocolos | Pessoas/externos C1, 7 serviços C2 com tecnologias, componentes app C3 | Revisão com código e inspeção visual dos três renders | PASS |
| R20 | README: ferramentas e papéis | Codex e sessões de subagentes; validadores separados de fontes | Leitura do README | PASS |
| R21 | README: ordem de investigação | Oito passos reais, fontes e revisão independente | Leitura e confronto com execução | PASS |
| R22 | README: pelo menos 2 prompts | 3 trechos de prompts utilizados, com caminhos locais omitidos | Confronto com instruções enviadas | PASS |
| R23 | README: pelo menos 2 erros de IA | Payload de job presumido pela ata; consequência negativa inventada no rascunho ADR-001 | Registro de revisão, evidência e correção descritos | PASS |
| R24 | README: navegação | Ordem sugerida, links para índice/HLD/C4/auditoria | Inspeção e resolução de links | PASS |
| R25 | Restrições: histórico preservado | Base 683762ff17c93179b597bb06c703a80d82d82d06 ancestral; clone completo | git merge-base --is-ancestor e rev-parse --is-shallow-repository | PASS |
| R26 | Restrições: alterações só nos caminhos autorizados | README.md, docs/adrs/, docs/HLD.md, docs/c4/ | git diff com exclusões do enunciado; inspeção dos novos arquivos | PASS |

**Síntese:** 26 critérios públicos examinados, 23 com PASS e 3 com PASS observável condicionado ao limite da lista privada. Isso representa 26/26 verificações públicas realizadas e **não** 100% de comprovação da lista interna. Não há falha pública conhecida após as correções. O veredito interno é **APPROVED — READY FOR SUBMISSION**, estritamente para os critérios observáveis; a avaliação acadêmica pertence ao professor.

## Gates reproduzíveis

Os comandos foram executados no ambiente Windows/PowerShell. Java e ferramentas de validação foram instalados fora do fork. A localização local dos executáveis não é dependência da documentação: em outro ambiente basta Java e o JAR oficial.

```sh
git rev-parse --is-shallow-repository
git merge-base --is-ancestor 683762ff17c93179b597bb06c703a80d82d82d06 main
git diff --stat 683762ff17c93179b597bb06c703a80d82d82d06 main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

| Gate | Resultado observado | Limite |
|---|---|---|
| Clone completo | `false` para shallow | Não confundir com shallow=true |
| Ancestralidade do base | exit 0 | Sem rebase/squash/force push |
| Escopo documental | Diff vazio fora dos quatro caminhos | Conferido também nos arquivos novos antes do commit |
| ADRs | 14 arquivos, sequência contínua, datas ordenadas, status/seções presentes | Mecânica não substitui revisão de motivos |
| Evidências | Hashes resolvidos e links de arquivos conferidos | Hash válido sozinho não prova a interpretação |
| Grafo | 5 pares coerentes, Mermaid CLI exit 0 | Renderização também conferida no próprio GitHub na reauditoria |
| C4 | checkonly exit 0; PNG/SVG gerados; três renders inspecionados | Não demonstra que a aplicação foi executada |
| Aplicação/PHP | **NOT RUN**, opcional no enunciado | Não reivindicamos testes funcionais, carga ou produção |

Para verificar caminhos de fontes históricas, use `git log main --oneline -- caminho`; para hashes, `git cat-file -e hash`. Caminhos das fontes citadas nas ADRs existem no HEAD e/ou no histórico preservado. Artefatos novos não são apresentados como provas da história antiga.

## Revisão independente e correções

Um subagente leu enunciado, fontes e histórico sem receber uma lista de conclusões a aprovar; produziu sua própria seleção. Depois revisou ADRs, HLD, C4 e índice sem editar a entrega. Um terceiro agente executou gates e renderizadores. Essa é independência entre sessões da mesma ferramenta, não auditoria humana externa.

- **Achado factual na investigação:** o revisor assumiu a intenção da ata (`tenant_id` no payload) como realidade do job. O construtor apenas com `agendamentoId` e o escopo condicional refutaram a inferência. ADR-011 e HLD preservam a diferença.
- **Achado na revisão do rascunho:** ADR-001 convertia ausência de necessidade de telas dinâmicas em consequência negativa do Blade. A ata não sustenta essa inferência. Corrigido para `Needs Input`; revisor conferiu a nova redação.
- **Achado mecânico local:** links inicialmente subiam um diretório a mais. Corrigidos e novamente verificados antes da entrega.
- A revisão final das ADRs não encontrou outro erro factual bloqueante. Índice conferido: 14 linhas, 5 pares, 8 exclusões com evidência. O serviço local atual é S3Mock, e não o MinIO mencionado no passado; lista de espera apenas registra log, e não entrega mensagem. Esses dois últimos foram cuidados de leitura, não erros de IA inventados para cumprir o README.

## Pegadinhas controladas

| Armadilha | Prevenção / evidência |
|---|---|
| Usar o documento de 2019 como arquitetura atual | Comparar compose, rotas e componentes no HEAD; HLD e C4 distinguem passado e presente |
| Inventar motivos para AWS, eventos ou extração de serviço | Needs Input nas ADRs 007/012; extração de serviço registrada apenas como fato no HLD e triagem no índice |
| Misturar REST/Sanctum ou anexos/sessões | Decisões em arquivos separados, com relações quando úteis |
| Contar três reverts como três decisões | Uma ADR Rejected para a adoção de busca externa |
| Registrar hotfix/Pint/tuning como arquitetura | Oito exclusões fundamentadas pelos 3 Es no índice |
| Datar decisão pelo export de 2026 ou nome da migration | Usar data do conteúdo original/commit de adoção e explicar incertezas |
| Repetir a narrativa posterior de economia | ADR-011 expõe divergência e prioriza ata contemporânea + postmortem |
| Apresentar controles planejados como implementados | HLD distingue intenção, código e configuração de produção desconhecida |
| Corrigir código para combinar com a documentação | Nenhuma alteração fora dos caminhos permitidos |

## Segunda auditoria solicitada pelo usuário

A releitura integral encontrou limites da primeira revisão, que são corrigidos aqui em vez de repetir seu veredito:

| Achado | Correção / evidência |
|---|---|
| ADR-003 incluía análise atual de duplicação como consequência histórica | Consequências limitadas ao que o Slack de 12/02/2020 registra; riscos de entrega permanecem no HLD |
| ADR-007 atribuía ausência de IaC à migração | Consequências negativas passam a Needs Input; remoção de scripts é fato, não prova causal de um prejuízo |
| Antiga ADR-015 tinha classificação arquitetural discutível | Reclassificada como refatoração interna; índice registra os 3 Es e a incerteza; HLD/C3 preservam o componente atual |
| C1 tratava S3 como externo, mas C2 o incluía na Horalis | Fronteira alinhada: C1 abstrai armazenamento dentro da Horalis; C2 detalha o serviço S3Mock |
| HLD negava métricas de negócio de modo abrangente | RelatorioFaltas e resumo por status reconhecidos; ausência limitada a pipeline/monitoramento de métricas |
| Validador aceitava palavras/datas fora dos campos relevantes | Verificação complementar exige metadados/seções exatos, evidência datada da decisão, tabela e grafo completos; revisão semântica continua indispensável |

A revisão da ADR-015 teve interpretações divergentes entre os agentes: um viu estrutura compartilhada de componente; outro considerou refatoração interna sem escolha arquitetural autônoma demonstrada. A integração adotou a segunda leitura de forma conservadora e documentou a primeira como limite da classificação, sem alegar conhecimento da lista privada. Nenhuma evidência de código foi removida ou alterada.

O índice publicado foi aberto no GitHub em 07/12/2026: o frame de Mermaid exibiu os nós e as cinco relações, sem erro de sintaxe. Compilação local continua sendo verificação adicional, não substituto dessa observação.

## Estado e continuidade

Entregáveis: 14 ADRs, índice, HLD, três fontes C4 e README de processo. A revisão de conteúdo e os gates documentais estão concluídos. Para identificar a revisão publicada, use `git log -1 --format=%H` em `main` e confira que coincide com `origin/main`; a SHA final também consta do relatório externo de entrega. Evitamos um identificador autorreferente que mudaria ao gravar este arquivo.

O material complementar HTML, JAR, JRE, validadores e renders ficam fora do repositório; nenhuma automação de manutenção documental foi adicionada. O sistema não foi iniciado e nenhuma dependência de produção foi acessada. Pendências de conhecimento ficam em Needs Input e nos riscos do HLD; não são preenchidas com suposições.

Submissão: link público do fork, branch `main`. Não há PR obrigatório nem envio automático ao professor. A lista privada e o julgamento acadêmico final permanecem externos a esta auditoria.
