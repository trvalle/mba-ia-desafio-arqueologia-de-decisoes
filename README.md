# Horalis — arqueologia de decisões arquiteturais

Entrega do módulo **Design Docs com IA**: reconstrução de decisões entre 2019 e 2025 e documentação do estado atual, a partir de código, histórico Git e rastros incompletos. Não foram feitas correções no sistema. O [enunciado original](https://github.com/devfullcycle/mba-ia-desafio-arqueologia-de-decisoes/blob/683762ff17c93179b597bb06c703a80d82d82d06/README.md) permanece consultável no base.

## Como navegar

1. [Índice das 14 ADRs](docs/adrs/README.md): linha do tempo, status, grafo de relações e oito candidatos descartados pelos 3 Es.
2. [HLD atual](docs/HLD.md): arquitetura, interfaces, dados, operação e riscos conferidos no código.
3. C4 em PlantUML: [C1 — contexto](docs/c4/horalis-c1.puml), [C2 — containers](docs/c4/horalis-c2.puml) e [C3 — componentes](docs/c4/horalis-c3.puml).
4. [Auditoria e rastreabilidade](docs/adrs/auditoria.md): critérios, método de validação e limites da evidência.
5. As ADRs individuais, seguindo os links do índice; especialmente 002 → 011, 010 → 011 e 004 → 014 para entender substituição, dependência e emenda.

A referência de código é `683762ff17c93179b597bb06c703a80d82d82d06`, HEAD do base recebido. O fork foi clonado completo e o histórico original preservado. Os commits de entrega entram por cima na `main`; o código documentado permanece idêntico ao base.

## Ferramentas e autoria

O trabalho foi produzido com **OpenAI Codex**, a pedido do responsável pelo fork, seguindo o enunciado e as orientações complementares fornecidas. Houve um agente principal para investigação, ADRs, índice e integração; um subagente para HLD/C4; um para revisão independente das fontes e dos artefatos; e um para validações mecânicas/diagramas. São sessões de agentes da mesma ferramenta, não ferramentas/modelos diferentes nem uma banca humana. Não foram usados plugins do professor, Claude Code, Cursor ou Copilot nesta execução.

Git/PowerShell/Python foram usados para ler arquivos, examinar commits, comparar estados e verificar evidências. PlantUML com Java portátil compilou os diagramas; Mermaid CLI validou o grafo. Essas ferramentas são validadores, não fontes das decisões. Não houve envio de mensagens aos personagens dos rastros nem confirmação com os autores históricos. As fontes são o material ficcional do desafio.

O usuário delegou a execução e definiu as restrições. A redação e a revisão técnica descritas aqui foram feitas pelos agentes; não atribuímos ao aluno uma investigação manual que não foi observada. Esta documentação oferece evidências para sua leitura crítica e defesa acadêmica.

## Ordem da investigação

1. Leitura do enunciado anexado e do prompt mestre, identificando que a tarefa é documental. As proibições de alterar código e de produzir PRD/RFC/FDD/LLD prevalecem sobre orientações genéricas de engenharia.
2. Clone sem `--depth`, inspeção de `main`, remotes e commit base; confirmação de que o fork é público e corresponde ao upstream. A pasta local estava vazia antes do clone.
3. Leitura de `contexto/LEIA-ME.md` para entender perdas e confiabilidade do export; depois atas, e-mail, Slack, arquitetura de 2019 e postmortem.
4. `git log --reverse` para mapear mudanças; `git show` nos commits relevantes para distinguir implementação, intenção, reversão e manutenção. Datas de export não foram usadas como datas de decisão.
5. Investigação independente dos candidatos. Foram separados REST/Sanctum e anexos/sessões para evitar misturar decisões; correções e tuning foram mantidos fora das ADRs.
6. Escrita de ADRs com uma decisão por arquivo, datas ancoradas, relações e `Needs Input`. O HLD e o C4 foram construídos contra o HEAD, sem copiar a arquitetura antiga.
7. Revisão cruzada e correções: cada afirmação de intenção exigiu rastro; cada mecanismo atual exigiu código. Construção do índice e comparação dos pares do grafo com os metadados.
8. Verificação mecânica de hashes, arquivos, links, sequência, datas e escopo; compilação/renderização de diagramas, inspeção visual e revisão independente. A aplicação não foi iniciada: rodá-la é opcional e não comprova os motivos históricos.

## Prompts utilizados

Os trechos abaixo foram enviados aos subagentes durante esta execução (caminho local omitido por portabilidade).

```text
Revisão independente somente leitura. Leia README enunciado, contexto começando
LEIA-ME, docs/ARQUITETURA e postmortem, histórico. Extraia decisões candidatas
(8-16), datas/commits, relações mandatórias, divergências, lacunas Needs Input
e exclusões 3 Es. Não escreva arquivos. Depois revisará entregas.
Relate erros concretos de hipóteses suas corrigidas por fonte se ocorrerem,
sem inventar.
```

```text
Implemente somente docs/HLD.md e docs/c4/horalis-c{1,2,3}.puml com estado atual
fiel ao código, C4 PlantUML. Não altere outros arquivos. Inspecione código
integral pertinente, containers inclusive auxiliares, riscos. Links ADR
poderão ser ajustados depois; reporte escolhas a linkar. Relate erros
concretos de suas próprias hipóteses/rascunhos encontrados na conferência,
sem inventar. Não commit.
```

```text
15 ADRs escritas em docs/adrs agora. Faça auditoria independente dos arquivos
contra enunciado e fontes, procurando erros factuais, datas fora janela,
relações, uso de Needs Input e decisões indevidas. Não editar.
```

Não aceitamos a IA como fonte: um hash só prova a mudança que o diff mostra; a explicação de por que foi escolhida precisa de rastro. Se ele não existe, a resposta continua sendo `Needs Input`.

## Erros concretos da IA detectados e corrigidos

### 1. Tratar a intenção da ata como implementação atual dos jobs

O agente revisor inicialmente assumiu que os jobs atuais carregavam `tenant_id` no payload, pois a [ata de 2022-05-20](contexto/atas/2022-05-20-reuniao-tenancy.md) o especifica. Ao confrontar com [EnviarLembreteAgendamento.php](app/Jobs/EnviarLembreteAgendamento.php), encontrou somente `agendamentoId` no construtor, sem definição de contexto. [TenantScope.php](app/Tenancy/TenantScope.php) só filtra quando há contexto ativo.

**Correção:** ADR-011 e HLD distinguem intenção histórica e implementação; a discrepância entra nos riscos e em `Needs Input`. Não alteramos o job para fazê-lo corresponder à ata. O erro foi uma inferência durante a revisão, corrigida antes da versão entregue, não um incidente de produção.

### 2. Inventar uma consequência negativa do monólito/Blade

O primeiro rascunho da ADR-001 dizia, nas consequências negativas, que o MVP não atenderia uma interface muito dinâmica e que uma unidade única era um limite da escolha. O auditor confrontou isso com a [ata do kickoff, seção 2](contexto/atas/2019-04-02-kickoff-tecnico.md): ela diz que os formulários e listagens **não precisavam** de interface muito dinâmica. Não afirma incapacidade do Blade nem registra esse prejuízo.

**Correção:** o texto da [ADR-001](docs/adrs/ADR-001-monolito.md) agora marca consequências negativas como `Needs Input` e explicita que ausência de necessidade não prova incapacidade técnica. A versão equivocada não foi incluída no histórico do fork; ocorreu no rascunho local desta sessão.

Também corrigimos caminhos relativos gerados com um nível a mais. Já a divergência entre economia e deploy na unificação não é um erro inventado da IA: é um conflito real entre rastros, preservado e analisado na ADR-011.

## Validação e reprodução

A [auditoria](docs/adrs/auditoria.md) detalha os resultados. A contagem de verificações mecânicas não equivale a cobertura semântica nem a nota. As 14 ADRs foram revisadas nas fontes públicas; a lista privada do professor não está disponível.

Em um clone completo, estes comandos reproduzem os gates essenciais (Git e Java necessários; obtenha `plantuml.jar` das [releases oficiais](https://github.com/plantuml/plantuml/releases)):

```sh
git rev-parse --is-shallow-repository
git merge-base --is-ancestor 683762ff17c93179b597bb06c703a80d82d82d06 main
git diff --stat 683762ff17c93179b597bb06c703a80d82d82d06 main -- . ':!docs/adrs' ':!docs/HLD.md' ':!docs/c4' ':!README.md'
java -jar plantuml.jar -checkonly "docs/c4/*.puml"
```

Resultados esperados: `false` para clone raso; código 0 para ancestralidade; diff vazio fora dos caminhos permitidos; código 0 na compilação. Para cada hash e caminho de fonte citado nas ADRs:

```sh
git cat-file -e 7a4da6a
git log main --oneline -- app/Tenancy/TenantScope.php
```

A numeração das migrations antigas não é prova da data de adoção de uma biblioteca. Da mesma forma, testes existentes são evidência de intenção/contratos, não resultados de execução desta entrega. Não foram executados testes PHP nem testes de carga, pois o escopo é documentação e o código foi preservado.

## Reauditoria antes da submissão

A pedido do usuário, o enunciado completo foi relido e a entrega foi novamente confrontada com fontes, diffs e código. A revisão anterior não foi tomada como prova. Esta rodada corrigiu consequências inferidas nas ADRs 003/007, a fronteira do armazenamento entre C1/C2 e a afirmação abrangente sobre ausência de métricas no HLD: o código possui relatório de faltas e resumo por status, embora não prove uma plataforma de monitoramento.

A antiga ADR-015 foi reclassificada como refatoração interna e incluída na triagem pelos 3 Es; o serviço de disponibilidade continua descrito no HLD/C3. O conjunto final tem 14 ADRs e oito exclusões, sem lacunas na numeração. A revisão também abriu o índice no próprio GitHub e confirmou o Mermaid renderizado. Os validadores foram reforçados para campos/seções exatos, datas ligadas à decisão e comparação completa do índice/grafo, além dos testes já executados.

## Entrega e limitações

A entrega oficial está neste fork público, branch `main`. Para submissão, envie [o link do fork](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes). Nenhuma entrega foi enviada automaticamente ao professor.

O relatório HTML didático solicitado como complemento foi preparado separadamente do repositório para respeitar os caminhos permitidos. Ele não substitui ADRs, HLD ou C4. As lacunas históricas, a produção atual não inspecionada e a lista privada do avaliador limitam o que podemos afirmar; nenhuma nota é garantida.
