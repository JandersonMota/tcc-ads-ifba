# Backlog do Produto

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 28/11/2026

Formato das histórias: *Como [perfil], quero [ação] para [benefício].* Critérios de aceitação em Dado/Quando/Então. Estimativas em pontos (1, 2, 3, 5, 8) são **propostas** para planejamento.

## 1. Épicos

| Épico | Descrição | Requisitos | Prioridade | Fase |
|---|---|---|---|---|
| EP01 – Fundação | Projeto Maven, módulos, Flyway, Docker, CI, multi-tenancy base | RNF01, RNF06–RNF09 | Obrigatória | 0 |
| EP02 – Identidade e escritório | Cadastro de escritório, login, usuários | RF01–RF04 | Obrigatória | 1 |
| EP03 – Autorização | Grupos, permissões, controle de acesso | RF05–RF08 | Obrigatória | 1 |
| EP04 – Auditoria | Registro e consulta de auditoria | RF10 | Obrigatória | 1 |
| EP05 – Clientes | Cadastro de clientes PF/PJ | RF11 | Obrigatória | 2 |
| EP06 – Processos | Processos, partes, movimentações | RF12–RF15 | Obrigatória | 2 |
| EP07 – Prazos e audiências | Prazos e audiências do processo | RF16, RF17 | A classificar | 2 |
| EP08 – Atividades | Atividades, delegação, status | RF18–RF20 | Obrigatória | 3 |
| EP09 – Colaboração | Equipes, comentários, histórico | RF21–RF23 | Desejável | 5 |
| EP10 – Financeiro núcleo | Honorários, receitas, despesas, contas, pagamentos | RF25–RF30 | Obrigatória | 4 |
| EP11 – Financeiro complementar | Contratos, categorias, centros de custo, relatórios, parcelas | RF31–RF35 | Desejável | 5 |
| EP12 – Dashboard | Indicadores | RF24 | Obrigatória | 4 |
| EP13 – Documentos e notificações | Upload de documentos, central de notificações | RF36, RF37 | Desejável | 5 |
| EP14 – Portabilidade de dados | Backup e exportação do escritório | RF38, RF39 | Desejável | 5 |

## 2. Histórias de usuário (obrigatórias)

### EP01 – Fundação

| ID | História | Pontos |
|---|---|---|
| HU01 | Como desenvolvedor, quero o projeto Maven com Java 25, Spring Boot e Spring Modulith configurados para iniciar os módulos com fronteiras verificadas. | 3 |
| HU02 | Como desenvolvedor, quero PostgreSQL em Docker e Flyway configurados para versionar o schema. | 2 |
| HU03 | Como desenvolvedor, quero a infraestrutura de tenant (`TenantContext`, `@TenantId`, `set_config` + RLS) para isolar os dados desde a primeira tabela. | 8 |
| HU04 | Como desenvolvedor, quero um pipeline de CI que execute `mvn verify` a cada push para garantir que testes e verificação de módulos passem. | 2 |

**HU01 – Critérios de aceitação**
- Dado o repositório clonado com JDK 25, quando executo `./mvnw verify`, então o build compila e os testes passam (Maven Wrapper 3.10.0, Spring Boot 4.1.2, Spring Modulith 2.1.1).
- Dado os 12 módulos previstos (`compartilhado` e os módulos de negócio), quando o `ModularidadeTest` executa `ApplicationModules.verify()`, então todos são detectados e não há ciclos nem acesso a pacotes internos de outro módulo.
- Dado as regras de camadas do ADR de verificação de arquitetura, quando o teste ArchUnit executa, então o domínio não depende de adaptadores e controllers existem apenas em `adaptador.entrada.web`.

**HU02 – Critérios de aceitação**
- Dado o Docker em execução, quando executo `docker compose -f docker/docker-compose.yml up -d`, então o contêiner `juridora-postgres` (PostgreSQL 18) fica saudável, com os usuários `app_owner` e `app_user` criados (ambos sem `SUPERUSER` e sem `BYPASSRLS`).
- Dado a aplicação iniciada com o perfil `local`, quando ela sobe, então o Flyway aplica as migrações como `app_owner`, a aplicação conecta como `app_user` e o Hibernate apenas valida o schema (`ddl-auto: validate`).
- Dado o usuário `app_user`, quando tenta criar ou alterar tabelas, então recebe erro de permissão.

**HU03 – Critérios de aceitação**
- Dado dois escritórios com dados, quando o usuário do escritório A consulta pela aplicação, então só recebe dados de A.
- Dado `app.tenant_id` de A, quando uma consulta SQL nativa sem `WHERE tenant_id` é executada, então só retorna linhas de A.
- Dado nenhum tenant definido, quando uma consulta é executada, então nenhuma linha é retornada.

**HU04 – Critérios de aceitação**
- Dado um push ou pull request, quando o GitHub Actions executa, então roda `./mvnw verify` com JDK 25 (incluindo Testcontainers e `ApplicationModules.verify()`).
- Dado um teste falhando, quando o CI executa, então o workflow falha e o pull request indica a falha.
- Dado o CI concluído, então os relatórios de testes e de cobertura (JaCoCo) ficam disponíveis como artefatos.
- O Dependabot verifica semanalmente as dependências Maven e as actions do GitHub.

### EP02 – Identidade e escritório

| ID | História | Pontos |
|---|---|---|
| HU05 | Como advogado, quero cadastrar meu escritório para começar a usar o sistema como proprietário. | 5 |
| HU06 | Como usuário, quero entrar com e-mail e senha para acessar os dados do meu escritório. | 5 |
| HU07 | Como usuário, quero sair do sistema para encerrar minha sessão. | 1 |
| HU08 | Como proprietário, quero cadastrar, editar e desativar usuários para montar minha equipe. | 5 |

**HU05 – Critérios de aceitação**
- Dado um e-mail não cadastrado, quando informo nome do escritório, meu nome, e-mail e senha válidos, então o escritório é criado no plano Free e eu sou seu Proprietário.
- Dado um e-mail já cadastrado, quando tento cadastrar, então recebo erro de validação.
- Os grupos padrão são criados automaticamente para o novo escritório.

**HU06 – Critérios de aceitação**
- Dado credenciais válidas, quando faço login, então recebo um token contendo meu `tenant_id`.
- Dado senha incorreta ou usuário desativado, então o acesso é negado sem indicar qual dado está errado.
- Dado várias tentativas falhas seguidas, então novas tentativas são bloqueadas temporariamente.

**HU07 – Critérios de aceitação**
- Dado um token válido, quando saio do sistema, então o token deixa de ser aceito em qualquer rota, mesmo antes de expirar.
- Dado que saí em um dispositivo, então meus outros logins continuam valendo.
- Dado um token já encerrado ou ausente, quando tento sair, então recebo `401`.

**HU08 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; aprovados em 23/11/2026)*
- Dado que tenho `USUARIO_GERENCIAR`, quando cadastro um usuário com nome, e-mail, senha inicial e um grupo do meu escritório, então ele é criado ativo, nunca como proprietário, e já consegue entrar.
- Dado que o plano está no limite de usuários ativos (Free: 2, RN09), quando tento cadastrar ou reativar um usuário, então recebo erro e nada muda.
- Dado um usuário, quando edito nome ou e-mail, então os dados mudam e o login passa a ser o e-mail novo; e-mail já usado → `409`.
- Dado um usuário ativo, quando o desativo, então ele não entra mais, os tokens que ele já tinha deixam de valer na hora, e os registros dele permanecem (RN08). Quando o reativo, ele volta a entrar. O proprietário não pode ser desativado.
- Sem `USUARIO_GERENCIAR` → `403`; usuário de outro escritório → `404`.

### EP03 – Autorização

| ID | História | Pontos |
|---|---|---|
| HU09 | Como proprietário, quero criar grupos personalizados e editar as permissões dos grupos para controlar o que cada perfil pode fazer. | 5 |
| HU10 | Como proprietário, quero atribuir um grupo a cada usuário para definir suas permissões. | 2 |
| HU11 | Como proprietário, quero que toda ação verifique as permissões do usuário para proteger os dados do escritório. | 5 |

**HU09 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; aprovados pelo autor em 24/11/2026, com grupos padrão renomeáveis e excluíveis)*
- Dado que sou o proprietário, quando crio um grupo com nome e permissões do catálogo, então ele passa a existir no meu escritório e quem for colocado nele recebe essas permissões ao entrar; nome repetido no escritório (sem diferenciar maiúsculas) → `409`; permissão fora do catálogo → `400`.
- Dado um grupo padrão ou personalizado, quando substituo as suas permissões, então os usuários do grupo recebem as novas no próximo login; o grupo Proprietário mantém todas as permissões (`422`). Grupos padrão e personalizados podem ser renomeados, menos o Proprietário (`422`).
- Dado um grupo padrão ou personalizado sem usuários, quando o excluo, então ele deixa de existir; grupo com usuários, inclusive desativados, não é excluído (`422`, RN07), e o Proprietário nunca é excluído (`422`).
- Usuário que não é o proprietário, mesmo com todas as permissões, recebe `403` ao gerenciar grupos (RN04, RN05); grupo de outro escritório → `404`.

**HU10 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; decisões do autor em 26/11/2026: troca com `USUARIO_GERENCIAR`, efeito no próximo login e grupo Proprietário reservado ao dono)*
- Dado um usuário do meu escritório, quando o coloco em outro grupo, então ele recebe as permissões desse grupo a partir do próximo login. Escolher o grupo atual não é erro.
- Grupo que não é do escritório, ou ausente → `400`; usuário de outro escritório → `404`.
- O grupo Proprietário é reservado ao dono: o proprietário não sai dele, e nenhum outro usuário entra nele, nem na troca nem no cadastro (`422`).
- Quem tem `USUARIO_GERENCIAR` troca o grupo dos outros, mas não o próprio (`422`); sem a permissão → `403`.

**HU11 – Critérios de aceitação** *(detalhados na implementação, 28/11/2026: toda rota declara a sua regra, cobrada por teste de arquitetura; ver o plano da HU11)*
- Usuário com a permissão → ação permitida.
- Usuário sem a permissão → HTTP 403 (também para recurso de outro escritório, sem revelar se existe).
- Recurso de outro escritório, com a permissão → HTTP 404.
- Usuário com todas as permissões funcionais, mas que não é proprietário → não acessa operações exclusivas do proprietário.

### EP04 – Auditoria

| ID | História | Pontos |
|---|---|---|
| HU12 | Como proprietário, quero consultar o registro de auditoria (quem, quando, o quê, valores antes/depois) para acompanhar as alterações. | 5 |

**HU12 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; decisões do autor em 28/11/2026: consulta com `AUDITORIA_VISUALIZAR` e auditoria das alterações de dados, sem login/logout)*
- Dado que altero dados do escritório (usuários, grupos e permissões, troca de grupo, cadastro do escritório), então a operação fica registrada com quem fez, quando, o quê e os valores antes e depois. Operação sem mudança ou recusada não gera registro.
- Dado que tenho `AUDITORIA_VISUALIZAR`, quando consulto a auditoria, então vejo os registros do meu escritório, do mais recente para o mais antigo, com filtros por entidade, usuário, ação e período; sem a permissão → `403`.
- Registros de outro escritório nunca aparecem.
- Registros não podem ser alterados nem excluídos, nem pela API nem no banco (RN23).

### EP05 e EP06 – Jurídico

| ID | História | Pontos |
|---|---|---|
| HU13 | Como advogado, quero cadastrar clientes PF e PJ para centralizar os dados de quem atendo. | 3 |
| HU14 | Como advogado, quero cadastrar um processo com seus dados (número CNJ, tribunal, vara etc.) para acompanhá-lo. | 5 |
| HU15 | Como advogado, quero vincular clientes, partes e advogados responsáveis a um processo para refletir todos os envolvidos. | 5 |
| HU16 | Como advogado, quero registrar movimentações e vê-las em linha do tempo para acompanhar o andamento. | 3 |
| HU17 | Como advogado, quero ver os processos de um cliente para ter a visão completa do atendimento. | 2 |

**HU13 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; decisões do autor em 28/11/2026: CRUD completo e cliente desativado ou excluído)*
- Com `CLIENTE_CRIAR`, cadastro cliente PF (CPF) ou PJ (CNPJ, inclusive alfanumérico), já ativo. PF pode ter nacionalidade, estado civil e profissão; o cliente pode ter até 5 telefones. Documento inválido → `400`; já usado no escritório (ativo ou desativado) → `409`; em outro escritório → permitido.
- Com `CLIENTE_VISUALIZAR`, listo os clientes ativos em ordem de nome, com busca por nome ou documento e filtro por situação (ativos, desativados, todos).
- Com `CLIENTE_EDITAR`, edito, desativo e reativo; desativado sai da lista padrão, mas continua contando no limite do plano. Cadastrar além do limite (Free: 50 clientes, ativos e desativados) → `422`; só a exclusão libera vaga.
- Com `CLIENTE_EXCLUIR`, excluo o cliente de vez.
- Cliente de outro escritório → `404` e nunca aparece na lista. Cada mudança fica na auditoria.

**HU14 – Critérios de aceitação** *(os dois primeiros já estavam no backlog; os demais foram escritos na implementação, com as decisões do autor em 29/11/2026: CRUD completo e todo processo contando no limite do plano)*
- Número CNJ em formato inválido (formato, dígito verificador, segmento ou tribunal inexistente) → `400`.
- Número CNJ já cadastrado no mesmo escritório, em qualquer status → `409`; em outro escritório → permitido.
- Com `PROCESSO_CRIAR`, cadastro o processo só com o número ou com comarca, vara, classe, assunto, valor da causa e data de distribuição; ele começa ativo, e o tribunal sai do número.
- Com `PROCESSO_VISUALIZAR`, listo os processos do escritório, do mais recente ao mais antigo, com busca por número, classe ou assunto e filtro por status.
- Com `PROCESSO_EDITAR`, edito os dados e suspendo, desativo ou reativo o processo. Com `PROCESSO_EXCLUIR`, excluo de vez.
- Todo processo conta no limite do plano, qualquer que seja o status (Free: 50); cadastrar além dele → `422`, e só a exclusão libera vaga.
- Processo de outro escritório → `404` e nunca aparece na lista. Cada mudança fica na auditoria.

**HU15 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; decisões do autor em 29/11/2026: cliente opcional, só cliente ativo entra, advogado é qualquer usuário ativo e documento da parte opcional)*
- Com `PROCESSO_EDITAR`, informo a lista de clientes do processo, que substitui a atual; lista vazia desvincula todos. Só cliente ativo do escritório entra (senão `422`); quem já estava vinculado continua, mesmo desativado depois.
- Com `PROCESSO_EDITAR`, informo os advogados responsáveis, que substituem os atuais; só usuário ativo do escritório entra, de qualquer grupo (senão `422`).
- Com `PROCESSO_EDITAR`, cadastro, edito e removo partes com nome, tipo de pessoa, polo (ativo, passivo, terceiro) e documento opcional; documento inválido → `400`; repetido no mesmo processo → `409`.
- Com `PROCESSO_VISUALIZAR`, vejo os envolvidos: clientes e advogados com nome e situação, partes por polo e nome.
- Cliente vinculado a processo, em qualquer status, não pode ser excluído (`422`, RN13), mas pode ser desativado. Excluir o processo leva os vínculos e as partes.
- Processo de outro escritório → `404` em toda rota. Cada mudança fica na auditoria do processo.

**HU16 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; decisões do autor em 29/11/2026: editar e excluir, só em processo ativo e data até hoje)*
- Com `PROCESSO_EDITAR`, registro uma movimentação com data e descrição; ela entra como manual (RN14), com quem registrou e quando. Data no futuro ou antes do ano do número CNJ, ou descrição vazia ou com mais de 2.000 caracteres → `400`.
- Com `PROCESSO_EDITAR`, edito a data e a descrição de uma movimentação ou a removo de vez.
- Registrar, editar ou remover em processo suspenso ou desativado → `422`; a linha do tempo continua visível em qualquer status.
- Com `PROCESSO_VISUALIZAR`, vejo a linha do tempo paginada, da data mais recente para a mais antiga; na mesma data, a registrada por último vem antes.
- Excluir o processo leva as movimentações. Movimentação de outro processo → `404`; processo de outro escritório → `404` em toda rota. Cada mudança fica na auditoria do processo.

**HU17 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; decisões do autor em 29/11/2026: cliente inexistente → `404` e a mesma lista de processos)*
- Com `PROCESSO_VISUALIZAR`, vejo os processos em que o cliente está vinculado, em todos os status, do cadastrado mais recente ao mais antigo, paginados, com os mesmos filtros (`busca`, `status`), ordenação e resposta da lista de processos.
- Cliente sem processos → lista vazia; cliente desativado continua mostrando os processos dele.
- Cliente inexistente ou de outro escritório → `404`.

### EP08 – Atividades

| ID | História | Pontos |
|---|---|---|
| HU18 | Como advogado, quero criar atividades vinculadas a cliente e/ou processo para organizar o trabalho. | 3 |
| HU19 | Como gerente, quero delegar uma atividade a um usuário para distribuir o trabalho. | 3 |
| HU20 | Como responsável, quero mudar o status da atividade para informar o andamento. | 3 |
| HU21 | Como usuário, quero ver as atividades atribuídas a mim, filtrando por status e prioridade. | 3 |

**HU18 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; decisões do autor em 29/11/2026: CRUD com lista básica, vínculo opcional, cliente e processo independentes e exclusão que desvincula)*
- Com `ATIVIDADE_CRIAR`, crio uma atividade com título e, se quiser, descrição, tipo, prioridade (padrão `MEDIA`), prazo, cliente e processo; ela nasce `A_FAZER`, comigo como responsável.
- Cliente e processo são opcionais e independentes; cliente ou processo desativado, de outro escritório ou inexistente → `422`; processo suspenso entra.
- Com `ATIVIDADE_EDITAR`, edito os dados e os vínculos; quem já estava vinculado continua, mesmo desativado. Com `ATIVIDADE_EXCLUIR`, excluo de vez.
- Com `ATIVIDADE_VISUALIZAR`, vejo a lista paginada, da mais recente para a mais antiga, com filtros por cliente e por processo, e o detalhe.
- Excluir o cliente ou o processo tira o vínculo das atividades, que continuam. Atividade de outro escritório → `404`. Cada mudança fica na auditoria.

**HU19 – Critérios de aceitação** *(os três primeiros já estavam no backlog; os demais foram escritos na implementação, com a orientação do autor em 29/11/2026: delegam o proprietário, o gerente e o advogado)*
- Sem `ATIVIDADE_DELEGAR` → 403. Nos grupos padrão, delegam o Proprietário, o Gerente e o Advogado; o Estagiário e o Usuário não.
- Responsável de outro escritório, desativado ou inexistente → erro de validação (`422`).
- A delegação publica `AtividadeDelegadaEvent` e é registrada na auditoria.
- O novo responsável é qualquer usuário ativo do escritório; o status não muda. Atividade concluída ou cancelada não é delegada (`422`); delegar a quem já é o responsável não muda nada.
- Atividade de outro escritório → `404`.

**HU20 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; decisões do autor em 29/11/2026: o responsável ou quem tem `ATIVIDADE_EDITAR`, uma rota por ação e concluída ou cancelada sem edição)*
- O responsável pela atividade, ou quem tem `ATIVIDADE_EDITAR`, muda o status com as ações iniciar, concluir, reabrir, retomar, bloquear, desbloquear e cancelar (RN15); sem nenhum dos dois → `403`.
- Bloquear guarda o status anterior, e desbloquear volta a ele; `CANCELADA` é final; ação fora do fluxo → `422`; repetir a ação do status atual não muda nada.
- Atividade concluída ou cancelada não é editada nem delegada (`422`); reabrir libera a concluída; excluir continua valendo.
- Atividade de outro escritório → `404`. Cada mudança fica na auditoria.

**HU21 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; decisões do autor em 30/11/2026: `responsavel=eu` ou um ID, vários status com padrão pendentes e ordem por prazo e prioridade)*
- Com `ATIVIDADE_VISUALIZAR`, `responsavel=eu` traz as atividades que estão comigo (criadas ou delegadas a mim); `responsavel=<id>`, as de outro usuário do escritório.
- `status` e `prioridade` aceitam um ou mais valores e combinam com os demais filtros; sem `status`, só as pendentes (sem concluídas e canceladas).
- A lista vem do prazo mais próximo (sem prazo no fim) e, no mesmo prazo, da prioridade mais alta; `sort` explícito substitui essa ordem.
- Valor inválido nos filtros → `400`; responsável de outro escritório não traz nada.

### EP10 e EP12 – Financeiro e dashboard

| ID | História | Pontos |
|---|---|---|
| HU22 | Como proprietário, quero registrar honorários de um cliente/processo para controlar o que será cobrado. | 3 |
| HU23 | Como financeiro, quero cadastrar contas a receber e a pagar com vencimento para controlar o fluxo financeiro. | 5 |
| HU24 | Como financeiro, quero registrar o pagamento de uma conta para dar baixa e gerar a receita/despesa. | 5 |
| HU25 | Como financeiro, quero registrar receitas e despesas avulsas para manter o caixa completo. | 3 |
| HU26 | Como proprietário, quero ver um dashboard com indicadores jurídicos e financeiros para acompanhar o escritório. | 5 |

**HU24 – Critérios de aceitação**
- Pagamento que excede o saldo → erro.
- Pagamento que quita o saldo → conta passa a PAGA.
- Conta com vencimento passado e não paga é exibida como ATRASADA.

## 3. Histórias desejáveis (resumo)

| ID | História | Épico |
|---|---|---|
| HU27 | Gerenciar prazos e audiências do processo *(a classificar)* | EP07 |
| HU28 | Criar equipes e delegar atividades a equipes | EP09 |
| HU29 | Comentar em atividades e ver seu histórico | EP09 |
| HU30 | Conceder/revogar permissões individuais | EP03 |
| HU31 | Contratos, categorias, centros de custo e parcelas | EP11 |
| HU32 | Relatórios financeiros básicos | EP11 |
| HU33 | Anexar documentos | EP13 |
| HU34 | Central de notificações | EP13 |
| HU35 | Backup e exportação dos dados do escritório | EP14 |

## 4. Fora do escopo do MVP

MFA/2FA, recuperação de senha por e-mail, assinaturas e planos pagos, integrações judiciais e consulta automática, calendário, pesquisa global, versionamento de documentos, notificações por e-mail/WhatsApp/Telegram com preferências, API pública, webhooks, SSO, auditoria avançada, IA.
