# Backlog do Produto

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 24/11/2026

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

**HU11 – Critérios de aceitação**
- Usuário com a permissão → ação permitida.
- Usuário sem a permissão → HTTP 403.
- Recurso de outro escritório → HTTP 404.
- Usuário com todas as permissões funcionais, mas que não é proprietário → não acessa operações exclusivas do proprietário.

### EP04 – Auditoria

| ID | História | Pontos |
|---|---|---|
| HU12 | Como proprietário, quero consultar o registro de auditoria (quem, quando, o quê, valores antes/depois) para acompanhar as alterações. | 5 |

### EP05 e EP06 – Jurídico

| ID | História | Pontos |
|---|---|---|
| HU13 | Como advogado, quero cadastrar clientes PF e PJ para centralizar os dados de quem atendo. | 3 |
| HU14 | Como advogado, quero cadastrar um processo com seus dados (número CNJ, tribunal, vara etc.) para acompanhá-lo. | 5 |
| HU15 | Como advogado, quero vincular clientes, partes e advogados responsáveis a um processo para refletir todos os envolvidos. | 5 |
| HU16 | Como advogado, quero registrar movimentações e vê-las em linha do tempo para acompanhar o andamento. | 3 |
| HU17 | Como advogado, quero ver os processos de um cliente para ter a visão completa do atendimento. | 2 |

**HU14 – Critérios de aceitação**
- Número CNJ em formato inválido → erro de validação.
- Número CNJ já cadastrado no mesmo escritório → erro; em outro escritório → permitido.

### EP08 – Atividades

| ID | História | Pontos |
|---|---|---|
| HU18 | Como advogado, quero criar atividades vinculadas a cliente e/ou processo para organizar o trabalho. | 3 |
| HU19 | Como gerente, quero delegar uma atividade a um usuário para distribuir o trabalho. | 3 |
| HU20 | Como responsável, quero mudar o status da atividade para informar o andamento. | 3 |
| HU21 | Como usuário, quero ver as atividades atribuídas a mim, filtrando por status e prioridade. | 3 |

**HU19 – Critérios de aceitação**
- Sem `ATIVIDADE_DELEGAR` → 403.
- Responsável de outro escritório ou desativado → erro de validação.
- A delegação publica `AtividadeDelegadaEvent` e é registrada na auditoria.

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
