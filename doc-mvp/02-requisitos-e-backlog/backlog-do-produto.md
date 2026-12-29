# Backlog do Produto

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 28/12/2026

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
| EP07 – Prazos e audiências | Prazos e audiências do processo | RF16, RF17 | Desejável | 5 |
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
- Dado o repositório clonado com JDK 25, quando executo `./mvnw verify`, então o build compila e os testes passam (Maven 3.10.3 pelo Maven Wrapper, desde 17/12/2026, Spring Boot 4.2.0, Spring Modulith 2.2.0; versões atualizadas em 03/12/2026, depois das atualizações do Dependabot).
- Dado os 13 módulos (`compartilhado` e os 12 de negócio, incluindo o `painel`, criado na HU26), quando o `ModularidadeTest` executa `ApplicationModules.verify()`, então todos são detectados e não há ciclos nem acesso a pacotes internos de outro módulo.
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
- A resposta do cadastro traz `Location: /api/escritorio`; com o token, qualquer usuário do escritório consulta ali o nome, o plano, a situação e os limites do plano (RN09), sem informar ID: o escritório vem do token (implementado em 03/12/2026).
- Só o proprietário altera o nome do escritório (`PUT /api/escritorio`); plano e situação não mudam por ali, e a alteração fica na auditoria (implementado em 04/12/2026).

**HU06 – Critérios de aceitação**
- Dado credenciais válidas, quando faço login, então recebo um token contendo meu `tenant_id`.
- Dado senha incorreta ou usuário desativado, então o acesso é negado sem indicar qual dado está errado.
- Dado várias tentativas falhas seguidas, então novas tentativas são bloqueadas temporariamente (5 falhas do mesmo e-mail em 15 minutos bloqueiam por 15 minutos).

**HU07 – Critérios de aceitação**
- Dado um token válido, quando saio do sistema, então o token deixa de ser aceito em qualquer rota, mesmo antes de expirar.
- Dado que saí em um dispositivo, então meus outros logins continuam valendo.
- Dado um token já encerrado ou ausente, quando tento sair, então recebo `401`.

**HU08 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; aprovados em 23/11/2026)*
- Dado que tenho `USUARIO_CRIAR` (até a V29, `USUARIO_GERENCIAR`), quando cadastro um usuário com nome, e-mail, senha inicial e um grupo do meu escritório, então ele é criado ativo, nunca como proprietário, e já consegue entrar.
- Dado que o plano está no limite de usuários ativos (Free: 2, RN09), quando tento cadastrar ou reativar um usuário, então recebo erro e nada muda.
- Dado um usuário, quando edito nome ou e-mail, então os dados mudam e o login passa a ser o e-mail novo; e-mail já usado → `409`.
- Dado um usuário ativo, quando o desativo, então ele não entra mais, os tokens que ele já tinha deixam de valer na hora, e os registros dele permanecem (RN08). Quando o reativo, ele volta a entrar. O proprietário não pode ser desativado.
- Sem a permissão da ação (`USUARIO_CRIAR`, `USUARIO_EDITAR` ou `USUARIO_DESATIVAR`; antes, `USUARIO_GERENCIAR`) → `403`; usuário de outro escritório → `404`.

### EP03 – Autorização

| ID | História | Pontos |
|---|---|---|
| HU09 | Como proprietário, quero criar grupos personalizados e editar as permissões dos grupos para controlar o que cada perfil pode fazer. | 5 |
| HU10 | Como proprietário, quero atribuir um grupo a cada usuário para definir suas permissões. | 2 |
| HU11 | Como proprietário, quero que toda ação verifique as permissões do usuário para proteger os dados do escritório. | 5 |

**HU09 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; aprovados pelo autor em 24/11/2026, com grupos padrão renomeáveis e excluíveis)*
- Dado que sou o proprietário, quando crio um grupo com nome e permissões do catálogo, então ele passa a existir no meu escritório e quem for colocado nele recebe essas permissões ao entrar; nome repetido no escritório (sem diferenciar maiúsculas) → `409`; permissão fora do catálogo → `400`.
- Dado um grupo padrão ou personalizado, quando substituo as suas permissões, então os usuários do grupo recebem as novas na próxima renovação da sessão (em até 15 minutos) ou no próximo login; o grupo Proprietário mantém todas as permissões (`422`). Grupos padrão e personalizados podem ser renomeados, menos o Proprietário (`422`).
- Dado um grupo padrão ou personalizado sem usuários, quando o excluo, então ele deixa de existir; grupo com usuários, inclusive desativados, não é excluído (`422`, RN07), e o Proprietário nunca é excluído (`422`).
- Gerenciar grupos exige `USUARIO_PERMISSOES_CONFIGURAR` (até 16/12/2026, só o proprietário); sem ela, `403`, mesmo com todas as outras (RN05). Quem a tem sem ser o proprietário só dá ou tira permissões que tem (`403`). Grupo de outro escritório → `404`.

**HU10 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; decisões do autor em 26/11/2026: troca com `USUARIO_GERENCIAR`, efeito no próximo login e grupo Proprietário reservado ao dono; desde a V30, a troca tem a permissão própria `USUARIO_GRUPO_TROCAR`)*
- Dado um usuário do meu escritório, quando o coloco em outro grupo, então ele recebe as permissões desse grupo na próxima renovação da sessão (em até 15 minutos) ou no próximo login. Escolher o grupo atual não é erro.
- Grupo que não é do escritório, ou ausente → `400`; usuário de outro escritório → `404`.
- O grupo Proprietário é reservado ao dono: o proprietário não sai dele, e nenhum outro usuário entra nele, nem na troca nem no cadastro (`422`).
- Quem tem `USUARIO_GRUPO_TROCAR` troca o grupo dos outros, mas não o próprio (`422`); sem a permissão → `403`.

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

**HU22 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; decisões do autor em 30/11/2026: CRUD completo, cliente e processo obrigatórios, tipo com valor total e exclusão bloqueada)*
- Com `FINANCEIRO_CRIAR`, registro um honorário de um cliente ativo, com tipo (`FIXO`, `PARCELADO` ou `POR_ETAPA`), valor total maior que zero com até duas casas decimais (RN22) e descrição, em um processo não desativado que tenha o cliente entre os seus (cliente e processo obrigatórios).
- Com `FINANCEIRO_EDITAR`, edito tudo, inclusive os vínculos; quem já estava vinculado continua, mesmo desativado depois. Com `FINANCEIRO_EXCLUIR`, excluo de vez. Com `FINANCEIRO_VISUALIZAR`, vejo a lista (mais recente primeiro, filtros por cliente, processo e tipo) e o detalhe.
- Parcelas e etapas com vencimento são contas a receber (HU23), ligadas ao honorário.
- Cliente ou processo com honorário não é excluído (`422`); pode ser desativado.
- Honorário de outro escritório → `404`. Cada mudança fica na auditoria.

**HU23 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; decisões do autor em 01/12/2026: CRUD com cancelar, cliente com honorário opcional, soma limitada ao honorário e exclusão bloqueada)*
- Com `FINANCEIRO_CRIAR`, registro uma conta a receber de um cliente ativo, avulsa ou de um honorário desse cliente, e uma conta a pagar a um fornecedor, cada uma com descrição, valor maior que zero com até duas casas decimais (RN22) e vencimento. A conta nasce `ABERTA`.
- As contas não canceladas de um honorário somam no máximo o valor total dele (`422`).
- Conta aberta com o vencimento passado aparece como `ATRASADA` (RN18), sem rotina noturna.
- Com `FINANCEIRO_EDITAR`, edito a conta aberta ou atrasada e a cancelo; paga ou cancelada não é editada (`422`, RN21). Com `FINANCEIRO_EXCLUIR`, excluo de vez. Com `FINANCEIRO_VISUALIZAR`, vejo a lista (vencimento mais próximo primeiro, filtros por status, período de vencimento e vínculo) e o detalhe.
- Honorário com conta não é excluído nem muda de cliente, e o valor dele não fica abaixo da soma das contas (`422`). Cliente com conta a receber não é excluído (`422`).
- Conta de outro escritório → `404`. Cada mudança fica na auditoria.

**HU24 – Critérios de aceitação** *(completados na implementação; decisões do autor em 01/12/2026: receita/despesa gerada já nesta HU, estorno e conta com pagamento travada)*
- Com `FINANCEIRO_PAGAMENTO_REGISTRAR`, registro o pagamento de uma conta aberta ou atrasada, com data (não futura), valor e forma (PIX, boleto, cartão, dinheiro ou transferência); pode ser parcial.
- Pagamento que excede o saldo → erro (`422`, RN20).
- Pagamento que quita o saldo → conta passa a PAGA (RN20). Conta paga ou cancelada não recebe pagamento (`422`, RN21).
- O recebimento de uma conta a receber gera uma receita; o pagamento de uma conta a pagar, uma despesa (RN19).
- Pagamento registrado por engano é estornado: sai com a receita ou a despesa dele, e a conta paga volta a ABERTA.
- Conta com pagamento não é cancelada nem excluída, e o valor dela não fica abaixo do que já foi pago (`422`).
- Conta com vencimento passado e não paga é exibida como ATRASADA (já na HU23).
- Com `FINANCEIRO_VISUALIZAR`, vejo os pagamentos da conta e, na conta, o valor pago e o saldo. Cada pagamento e estorno fica na auditoria da conta.

**HU25 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; decisões do autor em 01/12/2026: CRUD das avulsas com a lista completa, sem vínculo e data não futura)*
- Com `FINANCEIRO_CRIAR`, registro uma receita ou despesa avulsa com descrição, valor maior que zero com até duas casas decimais (RN22) e data, que não pode ser futura.
- Com `FINANCEIRO_EDITAR`, edito a avulsa; com `FINANCEIRO_EXCLUIR`, excluo de vez.
- Com `FINANCEIRO_VISUALIZAR`, vejo as listas (data mais recente primeiro, filtros por período e origem) e o detalhe, com as avulsas e as geradas por pagamento de conta (HU24), cada uma com a origem.
- A receita ou despesa gerada por pagamento não é editada nem excluída por essas rotas (`422`); sai pelo estorno do pagamento.
- Lançamento de outro escritório → `404`. Cada mudança nas avulsas fica na auditoria.

**HU26 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha a história; decisões do autor em 01/12/2026: módulo `painel` lendo as APIs dos demais, mês atual com filtro, prazos das atividades e as cinco primeiras de cada lista)*
- Com `DASHBOARD_VISUALIZAR`, vejo os clientes ativos, os processos por status (ativos, suspensos, desativados), as atividades pendentes do escritório e as minhas, os prazos vencidos e dos próximos 7 dias e as 5 primeiras atividades minhas (prazo mais próximo e prioridade mais alta primeiro).
- Com `FINANCEIRO_VISUALIZAR`, vejo também as receitas, as despesas e o saldo do período (padrão: o mês atual; `dataDe` e `dataAte` mudam o período), o que falta receber e pagar nas contas abertas, com quanto está atrasado, e as 5 primeiras contas atrasadas ou vencendo nos próximos 7 dias. Sem ela, o bloco financeiro não vem.
- Receitas e despesas incluem as geradas por pagamento (RN19), sem contar o pagamento duas vezes; conta paga ou cancelada não entra no que falta receber ou pagar.
- Período que termina antes de começar → `400`. Nada de outro escritório entra nos números (RN02).
- "Prazos" no bloco das atividades são os prazos das atividades; os prazos processuais e as audiências vêm no bloco `agenda` (HU27).

## 3. Histórias desejáveis (resumo)

| ID | História | Épico |
|---|---|---|
| HU27 | Gerenciar prazos e audiências do processo *(implementada; critérios abaixo)* | EP07 |
| HU28 | Criar equipes e delegar atividades a equipes *(implementada; critérios abaixo)* | EP09 |
| HU29 | Comentar em atividades e ver seu histórico *(implementada; critérios abaixo)* | EP09 |
| HU30 | Conceder/revogar permissões individuais *(implementada; critérios abaixo)* | EP03 |
| HU31 | Contratos, categorias, centros de custo e parcelas *(implementada em três PRs: categorias e centros de custo, parcelas e contratos; critérios abaixo)* | EP11 |
| HU32 | Relatórios financeiros básicos *(implementada; critérios abaixo)* | EP11 |
| HU33 | Anexar documentos *(implementada; critérios abaixo)* | EP13 |
| HU34 | Central de notificações *(implementada; critérios abaixo)* | EP13 |
| HU35 | Backup e exportação dos dados do escritório *(implementada; critérios abaixo)* | EP14 |

**HU27 – Critérios de aceitação** *(classificada como desejável e escrita na implementação; decisões do autor em 01/12/2026: prazos e audiências dentro do agregado processo, com status, e bloco novo no dashboard)*
- Com `PROCESSO_EDITAR`, agendo em processo ativo um prazo (descrição, data final, data inicial opcional até a final, prioridade `BAIXA`/`MEDIA`/`ALTA`, padrão `MEDIA`) e uma audiência (tipo, data e hora com fuso, local e observações opcionais). O responsável é um usuário ativo do escritório; sem informar, é quem agenda (`422` para usuário inexistente ou desativado).
- O prazo nasce `PENDENTE` e é cumprido, cancelado ou reaberto; pendente com a data final passada aparece como vencido, sem rotina noturna. A audiência nasce `AGENDADA` e é realizada (só depois da data e hora), cancelada ou reaberta; redesignar é editar a data. Transição fora do fluxo → `422`.
- Só o prazo pendente e a audiência agendada são editados (`422`). Em processo suspenso ou desativado não se agenda, edita nem reabre (`422`), mas se cumpre, cancela, realiza e remove.
- Com `PROCESSO_VISUALIZAR`, vejo os prazos (data final mais próxima primeiro) e as audiências (por data e hora) do processo, com filtro de status, em qualquer status do processo.
- O dashboard ganha o bloco `agenda`: prazos pendentes vencidos e dos próximos 7 dias e audiências agendadas dos próximos 7 dias (com as 5 primeiras), só dos processos ativos.
- Processo de outro escritório → `404`; excluir o processo leva prazos e audiências. Cada mudança fica na auditoria do processo.

**HU28 – Critérios de aceitação** *(escritos na implementação; decisões do autor em 01/12/2026: fila da equipe, permissão nova `EQUIPE_GERENCIAR` e sem trava de plano; desde as V29/V30, uma permissão por ação)*
- Com `EQUIPE_CRIAR`, `EQUIPE_EDITAR`, `EQUIPE_EXCLUIR` e `EQUIPE_MEMBROS_DEFINIR` (nos grupos padrão, Proprietário e Gerente), crio, renomeio e excluo equipes e defino os membros (o conjunto inteiro). O nome é único no escritório sem diferenciar maiúsculas (`409`); membro novo é usuário ativo do escritório (`422`), e quem já era membro continua, mesmo desativado.
- Com `ATIVIDADE_VISUALIZAR`, vejo as equipes e os membros.
- Com `ATIVIDADE_DELEGAR`, delego uma atividade a uma equipe: ela vai para a fila da equipe, sem responsável. Também posso delegar a um membro dentro da equipe (`422` se não for membro) ou só a um usuário, e então a atividade sai da equipe. Equipe inexistente, de outro escritório ou sem membro ativo → `422`.
- Um membro assume a atividade da fila sem precisar de `ATIVIDADE_DELEGAR` e passa a ser o responsável; a atividade continua na equipe. Quem não é membro → `403`; atividade fora de equipe ou já assumida → `422`.
- A lista de atividades filtra por equipe (`equipe=<id>` ou `equipe=minhas`) e pela fila (`responsavel=nenhum`).
- Equipe com atividade na fila não é excluída (`422`); as já assumidas perdem a equipe e ficam com o responsável. Equipe de outro escritório → `404`. Cada mudança fica na auditoria (equipe e atividade).
- A trava por plano ("delegação para equipes" fora do Free, Modelo de Negócio §3.2) fica para quando existirem os planos pagos.

**HU29 – Critérios de aceitação** *(escritos na implementação; decisões do autor em 02/12/2026: histórico lido da auditoria, comentar com `ATIVIDADE_VISUALIZAR` e comentário imutável)*
- Com `ATIVIDADE_VISUALIZAR`, comento uma atividade em qualquer status, inclusive concluída ou cancelada. O texto é obrigatório, com até 5.000 caracteres (`400`). O autor e o momento ficam no comentário.
- Com `ATIVIDADE_VISUALIZAR`, vejo os comentários da atividade, do mais antigo para o mais recente.
- O comentário não é editado nem excluído; sai junto com a atividade.
- Com `ATIVIDADE_VISUALIZAR`, vejo o histórico da atividade, do mais recente para o mais antigo: quem, quando, a ação e os valores antes e depois de cada criação, edição, delegação, mudança de status e comentário. Não preciso de `AUDITORIA_VISUALIZAR`. O histórico vem do registro de auditoria, gravado logo depois de cada mudança.
- Atividade de outro escritório → `404` nos comentários e no histórico; comentário de outra atividade → `404`.

**HU30 – Critérios de aceitação** *(escritos na implementação; decisões do autor em 02/12/2026: vale no próximo login e exceção redundante aceita e guardada)*
- Quem tem `USUARIO_PERMISSOES_CONFIGURAR` (por padrão, só o proprietário) concede e revoga permissões individuais de um usuário, só as que tem (`403`) e nunca as próprias (`422`); sem ela, `403`. Informo as concedidas e as revogadas, cada uma o conjunto inteiro (`[]` limpa).
- Permissões efetivas = as do grupo + as concedidas − as revogadas (RN06). A permissão revogada responde `403` mesmo com o grupo permitindo (CT24); a concedida libera a rota.
- A mudança vale na próxima renovação da sessão (em até 15 minutos) ou no próximo login do usuário, como a troca de grupo.
- Concedida que o grupo já dá ou revogada que ele não dá é aceita e guardada, e continua valendo se o grupo mudar. A mesma permissão nas duas listas, permissão desconhecida ou lista ausente → `400`.
- O proprietário não recebe exceções (`422`): tem sempre todas as permissões (RN04).
- Vejo, para um usuário, as permissões do grupo, as concedidas, as revogadas e as efetivas. O perfil (`GET /api/perfil`) e o token trazem as efetivas.
- Usuário de outro escritório → `404`. Cada mudança fica na auditoria do usuário.

**HU31 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha o título; decisões do autor em 02/12/2026: um PR por parte, categoria e centro de custo nas contas e nas avulsas, parcelas como N contas agrupadas, contrato com cliente ligado aos honorários)*

*Categorias e centros de custo (RF32, RF33) – implementados:*
- Com `FINANCEIRO_CRIAR`, crio categorias de receita ou de despesa e centros de custo; o nome é único no escritório (por tipo, nas categorias) sem diferenciar maiúsculas (`409`). Com `FINANCEIRO_EDITAR`, renomeio; o tipo da categoria não muda. Com `FINANCEIRO_VISUALIZAR`, vejo as listas.
- Contas a receber e receitas avulsas aceitam categoria de receita; contas a pagar e despesas avulsas, de despesa; todas aceitam centro de custo. Os dois são opcionais. Categoria do outro tipo, inexistente ou de outro escritório, ou centro de custo inexistente → `422`.
- A receita ou despesa gerada por um pagamento herda a classificação da conta e acompanha cada mudança dela.
- A classificação da conta pode ser trocada em qualquer status, inclusive paga ou cancelada (classificar não muda valores).
- As listas de contas, receitas e despesas filtram por categoria e por centro de custo.
- Categoria ou centro de custo em uso não é excluído (`422`). Registro de outro escritório → `404`. Cada mudança fica na auditoria.

*Parcelas (RF35) – implementadas (decisões do autor em 03/12/2026: contas a receber e a pagar, diferença de centavos na primeira parcela, só o parcelamento inteiro é excluído):*
- Com `FINANCEIRO_CRIAR`, parcelo uma conta a receber (cliente ativo, honorário opcional do mesmo cliente) ou a pagar (fornecedor) informando descrição, valor total, quantidade de parcelas (2 a 120) e o primeiro vencimento; categoria e centro de custo opcionais valem para todas as parcelas.
- O valor total é dividido em partes iguais, com a diferença de centavos na primeira parcela (R$ 100,00 em 3 = 33,34 + 33,33 + 33,33); total que não dê R$ 0,01 por parcela → `400`. As parcelas vencem uma por mês a partir do primeiro vencimento (num mês mais curto, no último dia) e recebem a descrição numerada, ex.: "Honorários (2/3)".
- Cada parcela é uma conta aberta, com vencimento, status e pagamentos próprios; aparece nas listas de contas com o parcelamento e o número, e as listas filtram por parcelamento.
- Com honorário, o total do parcelamento, somado às demais contas não canceladas dele, não passa do valor do honorário (`422`).
- A parcela pode ser editada (descrição, valor, vencimento, classificação) e cancelada sozinha, mas mantém o cliente e o honorário e não é excluída sozinha (`422`): o parcelamento é excluído inteiro com `FINANCEIRO_EXCLUIR`, se nenhuma parcela tiver pagamento (`422`).
- Com `FINANCEIRO_VISUALIZAR`, vejo o parcelamento com o que foi informado e as parcelas, da primeira à última. Parcelamento de outro escritório ou do outro tipo de conta → `404`. Cada parcela registrada ou excluída fica na auditoria.

*Contratos (RF31) – implementados (decisões do autor em 03/12/2026: os honorários do contrato somam até o valor dele; status só por ação do usuário, com "vencido" calculado; honorário só do mesmo cliente e em contrato vigente):*
- Com `FINANCEIRO_CRIAR`, registro um contrato de um cliente ativo, com processo opcional (não desativado e com o cliente entre os seus), objeto (até 500 caracteres), valor maior que zero com até duas casas decimais (RN22), início da vigência e fim opcional (não antes do início, senão `400`). O contrato nasce `VIGENTE`.
- Com `FINANCEIRO_EDITAR`, edito o contrato vigente (encerrado ou cancelado → `422`) e mudo o status: encerrar (o serviço terminou) e cancelar (foi desfeito) só o vigente (`422` fora do fluxo) e reabrir o encerrado ou cancelado. O status só muda por essas ações; o contrato vigente com o fim já passado aparece como vencido, sem mudar de status.
- Ao registrar ou editar um honorário, posso ligá-lo a um contrato vigente do mesmo cliente (e do mesmo processo, se o contrato tiver um); os honorários de um contrato somam até o valor dele (`422`). O honorário que já estava no contrato continua nele depois de encerrado ou cancelado; para tirá-lo, edito o honorário sem o contrato.
- Contrato com honorários não muda de cliente nem de processo, não fica com valor abaixo da soma deles e não é excluído (`422`); sem honorários, é excluído com `FINANCEIRO_EXCLUIR`. Cliente ou processo com contrato não é excluído (`422`).
- Com `FINANCEIRO_VISUALIZAR`, listo os contratos (por cliente, processo, status e vencidos) e vejo cada um com a soma dos honorários ligados e quanto ainda cabe; a lista de honorários filtra por contrato. Contrato de outro escritório → `404`. Registro, edição, mudança de status e exclusão ficam na auditoria.
- O arquivo do contrato assinado é anexado como documento do contrato (HU33).

**HU32 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha o título; decisões do autor em 03/12/2026: realizado e previsto, agrupamento por dia ou por mês, JSON e CSV, permissão `FINANCEIRO_VISUALIZAR`)*
- Com `FINANCEIRO_VISUALIZAR`, vejo o fluxo de caixa de um período, uma linha por mês (padrão: o ano atual) ou por dia (padrão: o mês atual), inclusive as linhas sem movimento: receitas e despesas realizadas (avulsas e geradas por pagamento, RN19), o saldo da linha e o saldo acumulado, que parte do saldo de antes do período.
- Cada linha traz também o previsto: o que falta receber e pagar das contas abertas que vencem nela (contas pagas e canceladas não entram; a parcialmente paga entra pelo saldo) e o saldo projetado, que soma ao acumulado o previsto até a linha, inclusive o que ficou em aberto de antes do período. O relatório traz os totais do período.
- O fluxo por dia vai até 366 dias e por mês, até 60 meses; período maior, invertido ou com data ou agrupamento inválidos → `400`.
- Vejo as receitas e as despesas realizadas no período (padrão: o mês atual) por categoria, com o total e o percentual de cada categoria no seu tipo, do maior valor para o menor, e por centro de custo, com receitas, despesas e resultado de cada um; os lançamentos sem classificação aparecem numa linha própria, por último.
- Cada relatório sai em JSON ou, com `formato=csv` (ou `Accept: text/csv`), num arquivo CSV para planilha em português (separador `;`, vírgula decimal, UTF-8), protegido contra fórmulas em textos.
- Só aparecem os dados do meu escritório (RN02). Relatórios só leem: não há auditoria.

**HU33 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha o título; decisões do autor em 03/12/2026: armazenamento atrás de uma porta, em disco ou S3; anexos a cliente, processo, atividade e contrato; a permissão do dono; até 25 MB, tipos aceitos e cota do plano)*
- Com a permissão de editar o dono (`CLIENTE_EDITAR`, `PROCESSO_EDITAR`, `ATIVIDADE_EDITAR` ou `FINANCEIRO_EDITAR` para contrato), anexo um arquivo a um cliente, processo, atividade ou contrato, em qualquer status, com uma descrição opcional (até 500 caracteres). O sistema guarda o nome, o tipo, o tamanho, o SHA-256, quem anexou e quando.
- Só entram os tipos da lista (PDF, imagens JPG/PNG/WEBP/HEIC, Word, Excel, PowerPoint, OpenDocument, RTF, TXT, CSV, ZIP e assinatura P7S), conferidos pela extensão e pelo começo do conteúdo: arquivo de outro tipo ou renomeado → `415`. Até 25 MB por arquivo (`413`); arquivo vazio ou sem nome → `400`.
- Os documentos do escritório somam até o espaço do plano (Free: 1 GB, RN09); o arquivo que passaria dele → `422`. Excluir documentos libera espaço.
- Com a permissão de ver o dono, listo os documentos dele (do mais recente) e baixo cada um, sempre como anexo, com o nome original.
- Com a permissão de editar o dono, excluo um documento; o arquivo sai do armazenamento. Excluído o cliente, o processo, a atividade ou o contrato, os documentos dele saem junto.
- Só vejo e altero documentos do meu escritório (RN02): dono ou documento de outro escritório → `404`. Anexar e excluir ficam na auditoria.

**HU34 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha o título; decisões do autor em 03/12/2026: notificações de atividades e da agenda, só no sistema, com leitura, marcação e limpeza)*
- Recebo uma notificação quando: uma atividade é delegada a mim (RN17); uma atividade entra na fila de uma equipe de que sou membro ativo (HU28); alguém comenta uma atividade de que sou o responsável (HU29); um prazo ou uma audiência de processo passa a ter a mim como responsável, ao agendar ou ao trocar o responsável (HU27); uma audiência minha muda de data ou hora.
- Quem faz a ação não é notificado. A notificação traz o tipo, uma mensagem em português (com o título da atividade, o trecho do comentário ou o número do processo e a data no fuso do escritório), para onde leva (a atividade ou o processo, e o prazo, a audiência ou o comentário), quem fez e quando.
- Vejo as minhas notificações, da mais recente para a mais antiga, todas ou só as lidas ou não lidas, e quantas não li. Marco uma ou todas como lidas (a data da primeira leitura fica) e excluo as que não quero.
- Só vejo e altero as minhas: a de outro usuário ou de outro escritório → `404`. A central não exige permissão (como o perfil) e não entra na auditoria.
- Excluída a atividade ou o processo, ou removido o prazo ou a audiência, as notificações deles saem junto. As lidas há mais de 90 dias são apagadas por uma rotina agendada.
- Só no sistema: notificações por e-mail ficam para os planos pagos (Modelo de Negócio), e os lembretes de prazos próximos, para depois do MVP.

**HU35 – Critérios de aceitação** *(escritos na implementação, porque o backlog só tinha o título; decisões do autor em 03/12/2026: geração em segundo plano, backup em JSON e exportação em CSV ou JSON, sem restauração)*
- Só o proprietário pede, acompanha e baixa backups e exportações (RN04): outro usuário, mesmo com todas as permissões, recebe `403`.
- O backup (RN25) traz todos os dados do escritório: escritório, usuários, grupos e permissões, clientes, processos (envolvidos, partes, movimentações, prazos e audiências), atividades (equipes e comentários), financeiro, documentos (com os arquivos) e auditoria, em JSON. Não traz senhas, dados internos de sessão e de armazenamento, nem as notificações.
- A exportação (RN26) traz só os conjuntos que escolho (escritório, usuários, clientes, processos, atividades, financeiro, documentos, auditoria), em CSV para planilha (acentos, ponto e vírgula, vírgula decimal, datas `dd/mm/aaaa`) ou em JSON.
- O pedido volta na hora como pendente; o arquivo ZIP é gerado em segundo plano. Acompanho a situação (pendente, em andamento, concluída, falhou, expirada) e, concluída, baixo o arquivo, com um manifesto que lista cada arquivo com o tamanho e o SHA-256.
- Um pedido por vez no escritório (`409`); baixar antes de pronto ou depois de falhar → `409`. O arquivo fica disponível por 7 dias e depois é apagado (`410`); peço outro quando precisar.
- Só vejo os pedidos do meu escritório (RN02): de outro escritório → `404`, e o pacote nunca traz dados de outro escritório. Pedir e baixar ficam na auditoria (LGPD).
- Restaurar um backup não faz parte do MVP.

## 4. Fora do escopo do MVP

MFA/2FA, assinaturas e planos pagos, integrações judiciais e consulta automática, troca e recuperação de senha, calendário mensal (há a Agenda em lista, com os vencidos e os próximos 7 dias), pesquisa em todos os dados (a busca do cabeçalho cobre clientes e processos), versionamento de documentos, notificações por e-mail/WhatsApp/Telegram com preferências, API pública, webhooks, SSO, auditoria avançada, IA.
