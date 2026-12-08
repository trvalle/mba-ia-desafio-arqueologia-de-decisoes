# Horalis — High Level Design do estado atual

Inspeção em 2026-12-07. Referência de código: `683762ff17c93179b597bb06c703a80d82d82d06` (HEAD do base; esta entrega só acrescenta documentação). Este documento descreve o código e o ambiente de desenvolvimento versionados. Não comprova a topologia de produção em 2026. [ARQUITETURA.md](ARQUITETURA.md) é uma fonte histórica de 2019, não uma especificação vigente.

## Objetivo técnico

Atender clínicas em uma aplicação compartilhada: painel web para a equipe, API para o app do paciente, agenda, cadastro de pacientes, anexos e lembretes de consultas. A aplicação deve distinguir a clínica e o paciente autenticado. O funcionamento interno do aplicativo móvel não está disponível e não é inferido.

## Arquitetura geral

O sistema permanece um [monólito Laravel com Blade](adrs/ADR-001-monolito.md), em PHP 8.2/Laravel 10 conforme [composer.json](../composer.json) e [Dockerfile](../docker/Dockerfile). Painel e [API REST versionada](adrs/ADR-005-api-rest-versionada.md) compartilham modelos Eloquent e serviços. PostgreSQL usa `search_path=public`, com [isolamento lógico por tenant_id](adrs/ADR-011-tenancy-tenant-id.md). Redis atende filas, cache e [sessões](adrs/ADR-009-sessoes-redis.md). Anexos usam explicitamente [o disco S3](adrs/ADR-008-anexos-s3.md), mesmo com `FILESYSTEM_DISK=local` no exemplo de ambiente.

A [migração para AWS](adrs/ADR-007-infraestrutura-aws.md) consta dos rastros de 2021 (RDS, ElastiCache e balanceador), mas não há IaC ou inventário atual de produção. Os diagramas representam os processos e integrações comprovados no HEAD; o C1 trata a Horalis como a fronteira de software que inclui o armazenamento de anexos, e o C2 detalha os sete serviços do Compose de desenvolvimento dentro dessa mesma fronteira. O download direto do navegador para o serviço `s3` aparece explicitamente no C2; não significa que os bytes atravessem o PHP. Não se presume número atual de réplicas nem garantias de disponibilidade da AWS.

Consulte [C1 — contexto](c4/horalis-c1.puml), [C2 — containers](c4/horalis-c2.puml) e [C3 — componentes da aplicação](c4/horalis-c3.puml).

## Componentes

### Containers e dependências executáveis

Os sete serviços de [docker-compose.yml](../docker-compose.yml) são:

| Serviço | Tecnologia no HEAD | Responsabilidade e comunicação |
|---|---|---|
| `nginx` | Nginx 1.27.5 Alpine | HTTP em `localhost:8080`, arquivos estáticos e FastCGI para `app:9000`. |
| `app` | PHP-FPM 8.2.34 / Laravel 10 | Painel Blade e API JSON; PostgreSQL via PDO, Redis via Predis, anexos via API S3. |
| `worker` | Mesma imagem PHP/Laravel | `queue:work redis --queue=notificacoes,default --tries=3 --timeout=60`; executa jobs fora da requisição web. |
| `scheduler` | Mesma imagem PHP/Laravel | `schedule:work`; executa `lembretes:enfileirar` a cada dez minutos. |
| `postgres` | PostgreSQL 16.15 Alpine | Dados relacionais, tokens e jobs que falharam; volume `postgres-data`; script cria também banco de testes. |
| `redis` | Redis 7.2.16 Alpine | Filas, sessões, cache e travas temporárias. Sem volume persistente declarado no Compose. |
| `s3` | Adobe S3Mock 4.7.0 | Serviço local compatível com S3, bucket `horalis-anexos`, porta 9090. Sem volume persistente declarado. |

`app` aguarda a disponibilidade do banco, executa migrations e seed e cria `/tmp/horalis-pronto`. Worker e scheduler dependem desse healthcheck. O [entrypoint](../docker/entrypoint.sh) executa migrations/seed **em toda inicialização com `php-fpm`**, e não apenas na primeira. São mecanismos do ambiente local, não prova de um pipeline de produção.

### Módulos de aplicação

| Componente | Código e responsabilidade |
|---|---|
| Entrada HTTP | [routes/web.php](../routes/web.php), [routes/api.php](../routes/api.php), [Kernel](../app/Http/Kernel.php): roteamento, sessão, CSRF no painel, autenticação e throttle da API. |
| Autenticação e tenancy | [LoginController](../app/Http/Controllers/Auth/LoginController.php), [AuthController da API](../app/Http/Controllers/Api/V1/AuthController.php), [IdentificarTenant](../app/Http/Middleware/IdentificarTenant.php) e [TenantScope](../app/Tenancy/TenantScope.php). |
| Painel | Controllers em `app/Http/Controllers/` e views em `resources/views/`: agenda, pacientes, profissionais, anexos e visualização da lista de espera. |
| API V1 | Controllers em `app/Http/Controllers/Api/V1/` e [AgendamentoResource](../app/Http/Resources/AgendamentoResource.php): horários, agendamentos, cancelamento e reagendamento. |
| Disponibilidade | [app/Agenda/Disponibilidade.php](../app/Agenda/Disponibilidade.php): horários livres, conflitos e dias bloqueados; componente interno compartilhado entre painel e API. |
| Persistência e proteção de campos | [Models](../app/Models/), `BelongsToTenant`, casts `encrypted` e [HashCpf](../app/Criptografia/HashCpf.php); [ADR-010](adrs/ADR-010-criptografia-campos.md). |
| Anexos | [ArmazenamentoAnexos](../app/Anexos/ArmazenamentoAnexos.php): objetos em S3 e URLs temporárias; metadados no banco. |
| Eventos internos | [AgendamentoStatusAlterado](../app/Events/AgendamentoStatusAlterado.php), [RegistrarMudancaDeStatus](../app/Listeners/RegistrarMudancaDeStatus.php) e [AvisarListaEspera](../app/Listeners/AvisarListaEspera.php); [ADR-012](adrs/ADR-012-eventos-agendamento.md). |
| Lembretes | [EnfileirarLembretes](../app/Console/Commands/EnfileirarLembretes.php), [job](../app/Jobs/EnviarLembreteAgendamento.php), [FabricaDeCanais](../app/Lembretes/FabricaDeCanais.php) e [CanalComFallback](../app/Lembretes/CanalComFallback.php); executados por scheduler/worker, não por chamada HTTP interna ao `app`. |

## Fluxo de requisição e processamento

**Painel:** navegador → Nginx → PHP-FPM → middleware `web` → autenticação por sessão → `IdentificarTenant` → controller → serviços/modelos → PostgreSQL → Blade/HTML. O tenant vem do `tenant_id` do usuário autenticado, não de um parâmetro livre da tela. O escopo global limita as consultas quando o contexto está ativo.

**API:** cliente móvel → `/api/v1/...` → camada de middleware (throttle e, nas rotas protegidas, autenticação [Sanctum](adrs/ADR-006-autenticacao-sanctum.md) e identificação do tenant do autenticado) → controller → modelos/serviço de disponibilidade → JSON. Esse fluxo agrupa as responsabilidades, sem presumir a prioridade interna de execução dos middlewares do framework. O login recebe o slug `clinica` para localizar o paciente. As chamadas protegidas não exigem o antigo `X-Clinica`. Na criação, a API abre transação e bloqueia a linha do profissional com `lockForUpdate`; retorna 409 para conflito e 422 para horário fora da agenda. Com `reagendar_de`, cria o novo agendamento e cancela o anterior na mesma transação. O painel consulta conflitos, mas não usa a mesma transação/trava (ver riscos).

**Mudança de status:** `Agendamento::alterarStatus` salva a mudança e dispara um evento PHP interno, somente se o status mudou. Os listeners são síncronos, sem `ShouldQueue`: um grava log; outro, no cancelamento, seleciona entradas da lista de espera, preenche `avisado_em` e grava log. Apesar do nome `AvisarListaEspera`, **não há envio de SMS/WhatsApp nem push nessa implementação**. Não é um barramento externo nem event sourcing.

**Lembretes:** scheduler → seleção por clínica e fuso, janela das próximas 24 horas → `Cache::add` por agendamento com duração de uma hora → job na fila Redis `notificacoes` → worker → [interface de canais](adrs/ADR-004-canais-lembrete.md) → [WhatsApp com fallback SMS](adrs/ADR-014-whatsapp-fallback.md). A seleção aceita `agendado` e `confirmado`; o job revalida atividade e ausência de `lembrete_enviado_em`. WhatsApp exige telefone e opt-in; sem aceite ou em falha, tenta SMS. O envio concluído precede a gravação da marca no banco. `withoutOverlapping` protege a execução do comando; não garante entrega exatamente uma vez. A decisão de [fila Redis e worker](adrs/ADR-003-filas-redis.md) separa envio e seleção.

No ambiente de exemplo, ambos os canais usam driver `log`, sem chamar provedores. Quando habilitados, [WhatsAppCloud](../app/Lembretes/Canais/WhatsAppCloud.php) chama a Cloud API da Meta por HTTPS/JSON com bearer token e [SmsTwilio](../app/Lembretes/Canais/SmsTwilio.php) chama Twilio por HTTPS/form com Basic Auth. Cada chamada tem timeout de 10 segundos. O job tem timeout 30 s, três tentativas e backoff `[30,120,300]`; worker 60 s e Redis `retry_after=90` em [config/queue.php](../config/queue.php).

**Anexos:** upload autenticado → validação de arquivo (até 10 MiB, PDF/JPG/JPEG/PNG/TXT) → objeto sob `tenants/{tenant}/agendamentos/{id}/{uuid}` → metadados no PostgreSQL. Download autenticado e limitado pelo tenant → redirecionamento para URL assinada de dez minutos → navegador acessa o serviço de objetos diretamente. `AWS_PUBLIC_ENDPOINT` permite gerar URL alcançável fora da rede Docker. Não há proxy de bytes pelo PHP no download atual.

## Modelo de dados

Fonte: [migrations](../database/migrations/), [models](../app/Models/) e [config/database.php](../config/database.php). Tabelas de negócio ficam em `public`; `tenant_id` é a chave de isolamento lógico. `tenants.schema` é removida pela migration de 2022-06-28.

| Entidade | Ligações e dados principais |
|---|---|
| `tenants` | Clínica: nome, slug único e timezone. Uma clínica tem usuários e registros de negócio. |
| `users` | Equipe vinculada a tenant; email, senha com hash, papel (`admin`, `recepcao`, `profissional`). |
| `pacientes` | Tenant, identificação, telefone/email, CPF criptografado, `cpf_hash` HMAC para busca, senha com hash e `aceita_whatsapp`. Unicidade de email por tenant. |
| `profissionais`, `servicos` | Tenant; profissional ativo, especialidade/registro; serviço com duração em minutos. |
| `disponibilidades`, `bloqueios` | Faixas semanais por profissional; bloqueios por data ou intervalo, para profissional ou clínica inteira. |
| `agendamentos` | Tenant, paciente, profissional, serviço, início/fim, status, convênio, link de teleconsulta, notas clínicas criptografadas, `lembrete_enviado_em`. |
| `anexos` | Pertencem a agendamento e tenant; caminho do objeto, nome original, MIME e tamanho. Conteúdo fica em S3. |
| `lista_espera` | Tenant/paciente, profissional e serviço opcionais, data desejada, observação e `avisado_em`. |
| `personal_access_tokens` | Tokens Sanctum com vínculo polimórfico ao autenticável, abilities e datas. |
| Infraestrutura | `migrations`, `failed_jobs`, `password_resets`; a existência da tabela de reset não demonstra fluxo público de recuperação de senha. |

Estados de agendamento: `agendado`, `confirmado`, `cancelado`, `faltou`, `realizado`. O modelo não impõe uma máquina de transições entre todos eles. O serviço calcula a duração a partir do serviço e ignora cancelados ao verificar ocupação. `Tenant::agora()` aplica o fuso da clínica; não se presume que todos os horários persistidos estejam normalizados em UTC.

## Interfaces públicas

Contrato conferido em [rotas web](../routes/web.php), [rotas API](../routes/api.php) e seus controllers. Base local: HTTP `localhost:8080`; HTTPS de produção não é configurado no Nginx versionado.

| Método e caminho | Acesso e comportamento |
|---|---|
| `GET /health` | Público; responde `{"status":"ok"}`; não consulta dependências. |
| `GET/POST /login`, `POST /logout` | Login/logout da equipe; sessão Redis e proteção CSRF do grupo web. |
| `/` | Redireciona para `/agenda` no grupo autenticado e identificado por tenant. |
| `GET /agenda`, `GET /agendamentos/novo`, `POST /agendamentos`, `PATCH /agendamentos/{id}/status` | Painel autenticado e tenant: consulta, criação e mudança de status. |
| `GET /pacientes`, `GET /pacientes/busca`, `GET /pacientes/{id}`, `POST /pacientes` | Painel: listagem/busca nominal, busca por CPF, ficha e cadastro. |
| `GET /profissionais`, `GET /lista-espera` | Listagens do painel. |
| `POST /agendamentos/{id}/anexos`, `GET /anexos/{id}` | Upload e redirecionamento para download assinado. |
| `POST /api/v1/auth/token` | Email, senha, slug `clinica`, dispositivo opcional; emite token bearer (201), credenciais inválidas (422). |
| `GET /api/v1/horarios` | Bearer; profissional, serviço e data; lista horários livres. Data passada rejeitada. |
| `GET /api/v1/agendamentos` | Bearer; apenas agendamentos do paciente, paginação de 20. |
| `POST /api/v1/agendamentos` | Bearer; cria ou reagenda com `reagendar_de` opcional; resposta 201. |
| `DELETE /api/v1/agendamentos/{id}` | Bearer; cancela agendamento do paciente e responde 204; de outro paciente retorna 404. |

Não existe rota separada de reagendamento. A API serializa dados do agendamento, profissional e serviço; não expõe CPF e notas clínicas em `AgendamentoResource`. Os comandos operacionais incluem `lembretes:enfileirar`, `relatorios:faltas {clinica} --mes=AAAA-MM` e `pacientes:criptografar` (assinatura conferida no comando); não são endpoints HTTP.

## Escalabilidade

Sessões em Redis e anexos em S3 removem as dependências de disco por instância para esses dados; worker e aplicação podem ser dimensionados separadamente. A fila amortiza o envio, mas depende de Redis e do throughput dos provedores. O Compose contém uma instância de cada serviço, sem autoscaling, réplica de banco, cluster Redis ou balanceador configurado. O relato histórico de duas instâncias não é um inventário atual.

PostgreSQL é compartilhado entre clínicas e o isolamento depende das consultas. O cálculo de disponibilidade consulta agendamentos e faixas; não há cache de disponibilidade ou mecanismo externo de busca ativo. A busca de pacientes usa `ILIKE` no PostgreSQL. Não há benchmark, SLO ou capacidade máxima medida nesta entrega. Ampliação do scheduler exige conferir a semântica das travas compartilhadas; a configuração não usa `onOneServer`.

## Segurança

O painel autentica `User`, regenera a sessão no login e invalida no logout. A API usa tokens opacos Sanctum associados a `Paciente`; a clínica é obtida do autenticado depois do login. O throttle da API é de 60 requisições/minuto por usuário autenticado ou IP, em [RouteServiceProvider](../app/Providers/RouteServiceProvider.php). O painel inclui CSRF e cookies HTTP-only/SameSite lax conforme [config/session.php](../config/session.php).

O CPF e as notas clínicas usam casts `encrypted`; o índice de CPF é HMAC-SHA256 sobre dígitos com chave própria, não um hash simples nem texto em claro. A proteção depende das chaves configuradas. Anexos têm URLs temporárias, sem autorização adicional no acesso à URL já emitida durante sua validade. A autorização de acesso ao endpoint ocorre antes de emiti-la.

Há papéis no modelo `User`, mas [AuthServiceProvider](../app/Providers/AuthServiceProvider.php) não cadastra policies e as rotas do painel não aplicam autorização por papel. O Compose e `.env.example` são de desenvolvimento: debug habilitado, chaves de exemplo, tráfego HTTP e credenciais locais; não comprovam endurecimento de produção. A descrição histórica de bloqueio público/IAM/criptografia do bucket não é validável por configuração de nuvem neste repositório.

## Observabilidade

[config/logging.php](../config/logging.php) oferece vários canais; `.env.example` seleciona `stderr`. Portanto, rotação diária não é o canal ativo do ambiente de exemplo. Há logs de mudanças de status, avisos da lista de espera, fallback e envio no driver local; este último registra telefone e mensagem. [Handler](../app/Exceptions/Handler.php) integra exceções não tratadas ao Sentry; [config/sentry.php](../config/sentry.php) depende de DSN. O exemplo deixa DSN vazio e amostragem de traces em zero, logo não comprova envio de telemetria.

Jobs esgotados usam `failed_jobs` via `database-uuids`. O comando de lembretes informa quantos jobs enfileirou. Há indicadores de negócio no código: [RelatorioFaltas](../app/Console/Commands/RelatorioFaltas.php) calcula contagens e taxa de faltas por profissional, e [AgendaController](../app/Http/Controllers/AgendaController.php) gera o resumo de agendamentos por status. Esses relatórios não demonstram um pipeline de monitoramento contínuo. `/health` é liveness superficial; o healthcheck do `app` testa arquivo de prontidão, enquanto PostgreSQL e Redis têm probes próprias. Não há exportador de métricas, dashboard de monitoramento, alertas, tracing ativo ou logs centralizados comprovados pela configuração local do HEAD.

## Riscos e lacunas

Estes são achados de inspeção estática, não novas decisões históricas nem testes de exploração executados. O código foi preservado conforme o enunciado.

| Risco | Evidência e limite da conclusão |
|---|---|
| Isolamento depende do contexto | `TenantScope::apply` não filtra quando não há contexto; SQL direto e jobs precisam explicitar seu escopo. `tenant_id` é nullable na migration de unificação. Não há RLS nem FK composta por tenant no código inspecionado. A [ata de 2022-05-20](../contexto/atas/2022-05-20-reuniao-tenancy.md) previa tenant no payload, mas `EnviarLembreteAgendamento` recebe somente `agendamentoId` e não define `TenantContext`: a consulta do worker usa o ID global. **Needs Input:** por que o contrato implementado divergiu da ata e como se avalia o isolamento dos jobs. |
| Concorrência no painel | `AgendamentoController::store` testa conflito e grava sem transação/trava, diferentemente da API. Requisições concorrentes podem passar pela verificação antes da gravação. Não foi reproduzido sob carga. |
| Entrega duplicada de lembrete | Envio externo precede `lembrete_enviado_em`; falha nesse intervalo ou execução simultânea pode repetir o envio. Cache e retries não constituem idempotência do provedor. |
| Aviso da espera incompleto | `AvisarListaEspera` marca a entrada como avisada e registra log sem enviar notificação externa. O nome do componente não prova entrega ao paciente. |
| Autorização e tokens | Papéis não impõem políticas no painel; `config/sanctum.php` tem `expiration=null` e a emissão não passa expiração. Não há rota de revogação no contrato atual. |
| Dados sensíveis em logs/sessão | Driver de lembretes `log` grava telefone/mensagem; `Handler::$dontFlash` não inclui o campo português `senha` usado no cadastro. Exposição efetiva depende do caminho de erro e destino dos logs. |
| Persistência e recuperação locais | Redis e S3Mock não têm volume declarado; não há comprovação de backup/restauração ou durabilidade de fila neste Compose. PostgreSQL tem volume, mas isso não equivale a backup. |
| Arquivo e metadados não atômicos | `ArmazenamentoAnexos` grava o objeto antes da linha; falha no banco pode deixar objeto órfão. Não há compensação no método. |
| Inicialização não é deploy de produção | O entrypoint roda migration/seed em cada início PHP-FPM; múltiplas réplicas/uso fora do ambiente local exigem avaliação. O HEAD não fornece política de rollout. |
| Fontes incompletas | **Needs Input:** inventário atual da AWS, SLOs, retenção/rotação de chaves, backup, configuração real de TLS e telemetria. Não preencher essas lacunas a partir do Compose ou das intenções de 2019. |

O estado atual não contém GraphQL, microsserviço de agenda, Meilisearch/Scout, MailHog, envio de lembretes por e-mail ou schema por clínica. A existência de configuração genérica de mail/broadcast no Laravel não demonstra esses mecanismos de negócio ativos.
