# ADR-008 — Armazenar anexos em S3 privado com URLs temporárias

- status: Accepted
- date: 2021-08-10
- relates to: [ADR-009](ADR-009-sessoes-redis.md)

## Contexto

Após a segunda instância entrar atrás do balanceador, uploads locais retornavam 404 quando o download caía na outra instância. O problema foi reproduzido e a segunda instância retirada temporariamente.

## Opções consideradas

- Disco local: mecanismo anterior, inadequado para alternância de instâncias observada.
- S3 privado com URL pré-assinada: escolha explícita.
- Needs Input: NFS, replicação de disco ou sticky sessions não aparecem como alternativas debatidas.

## Decisão

Guardar anexos no S3 e entregar download por URL temporária; copiar os arquivos existentes. O Slack registra bucket sem acesso público, criptografia e role put/get. O HEAD gera URLs válidas por dez minutos, sem comprovar políticas reais do bucket de produção.

## Consequências positivas

O Slack de 18/08 relata uploads/downloads funcionando ao alternar instâncias e aproximadamente 41 mil arquivos copiados. O armazenamento deixa de depender do disco de uma instância.

## Consequências negativas

Passa a exigir bucket, permissões e migração dos arquivos, tarefas explícitas na conversa. URLs expiram e dependem de acesso ao serviço. Outros custos operacionais não foram quantificados nas fontes.

## Evidências e data

- Commit [`72295a38d27795c98bbb8ef6b4d4945ca217c90e`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/72295a38d27795c98bbb8ef6b4d4945ca217c90e): adiciona disco S3 e serviço local em 2021-08-10.
- Arquivo [app/Anexos/ArmazenamentoAnexos.php](../../app/Anexos/ArmazenamentoAnexos.php): upload e URL temporária.
- Rastro e data: [contexto/slack/arquitetura.md](../../contexto/slack/arquitetura.md), **2021-08-10 10:40–11:12**; validação posterior em 18/08.
- Commit [`1eec607b7224b31120340e53d9a06d750b6213fa`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/1eec607b7224b31120340e53d9a06d750b6213fa): implementa anexos e URL temporária em 11/08.

## Lacunas — Needs Input

Needs Input: comparação de alternativas, políticas atuais da AWS e custos não foram recuperados. O Slack menciona MinIO em desenvolvimento; o compose do HEAD usa adobe/s3mock, distinção preservada no HLD.
