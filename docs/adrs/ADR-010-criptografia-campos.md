# ADR-010 — Criptografar CPF e notas clínicas com busca por hash de CPF

- status: Accepted
- date: 2022-05-04

## Contexto

A DPO condicionou a possível unificação de dados à criptografia em nível de campo. Criptografia de disco do RDS não impede consultas ou acesso pela aplicação a texto claro. A busca por CPF precisava permanecer disponível.

## Opções consideradas

- Apenas criptografia de disco: insuficiente para o risco descrito pela DPO.
- Unificar e criptografar depois: desaconselhado explicitamente.
- Criptografar campos previamente e manter hash com chave para busca: aceito pelo CTO.

## Decisão

Aplicar casts encrypted a CPF e notas clínicas; calcular cpf_hash por HMAC-SHA256 com chave própria para igualdade. Converter dados existentes antes de unificar schemas. No HEAD, CPF fica em Paciente e notas_clinicas em Agendamento; não atribuímos ambas as colunas ao paciente.

## Consequências positivas

A leitura direta da tabela deixa de revelar o conteúdo desses campos e a busca exata por CPF continua via hash. São os objetivos expressos pela DPO, sem alegar que isso substitui autorização ou elimina vazamento pela aplicação.

## Consequências negativas

CPF criptografado não é pesquisável diretamente, exigindo coluna e chave adicionais. Converter o acervo é pré-condição operacional; ambas as exigências estão no e-mail e na ata. Needs Input: estratégia de rotação e recuperação de chaves não registrada.

## Evidências e data

- Commit [`1be1d2263713a962e87f4fadc2d13e584cc94b6c`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/1be1d2263713a962e87f4fadc2d13e584cc94b6c): adiciona criptografia de campos em 2022-05-10.
- Arquivo [app/Models/Paciente.php](../../app/Models/Paciente.php): cast encrypted do CPF.
- Rastro e data: [e-mail da DPO e resposta do CTO](../../contexto/emails/2022-05-03-dpo-criptografia.md), resposta de Rafael em **2022-05-04 09:15**, aceitando a orientação de 03/05.
- [ata de 2022-05-20](../../contexto/atas/2022-05-20-reuniao-tenancy.md), condição para migração, registra implantação desde 17/05 e conversão ainda a confirmar.
- Commit [`98ff77d5258c648f8b977eb64405bfd9fa09739f`](https://github.com/trvalle/mba-ia-desafio-arqueologia-de-decisoes/commit/98ff77d5258c648f8b977eb64405bfd9fa09739f): adiciona cpf_hash em 12/05.
- Arquivo [app/Criptografia/HashCpf.php](../../app/Criptografia/HashCpf.php): HMAC-SHA256.
- Arquivo [app/Models/Agendamento.php](../../app/Models/Agendamento.php): cast encrypted de notas_clinicas.

## Lacunas — Needs Input

Needs Input: confirmação documental individual da conversão de todos os schemas, política de chaves e RIPD atualizado não foram recuperados. O aceite da DPO é uma fonte histórica, não certificação de conformidade atual.
