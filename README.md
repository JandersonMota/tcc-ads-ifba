# 📌 Sistema de Gestão Jurídica SaaS

**Versão**: 1.0

**Tipo**: SaaS — Software as a Service

**Segmento**: Gestão para escritórios de advocacia

**Modelo de negócio**: Freemium / SaaS

**Aplicação acadêmica**: MVP utilizado como projeto de TCC em Análise e Desenvolvimento de Sistemas

**Autor**: Janderson de Jesus Teixeira Mota

# 📌 Problema
Escritórios de advocacia precisam administrar informações jurídicas, atividades e informações financeiras, muitas vezes utilizando ferramentas separadas.

Além disso, a utilização das ferramentas jurídicas não são intuitivas, dificultando o desenvolvimento do trabalho.

# 📌 Visão do Produto

Apresentar a visão completa da plataforma **SaaS de gestão para escritórios de advocacia**, destinada a centralizar informações jurídicas, operacionais e financeiras em um único ambiente.

O objetivo é permitir que um escritório gerencie:

- clientes;
- processos judiciais;
- partes processuais;
- movimentações;
- prazos;
- audiências;
- atividades;
- equipes;
- documentos;
- contratos;
- honorários;
- receitas;
- despesas;
- contas a receber;
- contas a pagar;
- pagamentos;
- notificações;
- usuários;
- permissões;
- auditoria;
- backup dos dados do escritório;
- exportação de dados.

O sistema será concebido desde o início como uma plataforma multi-tenant, permitindo que diferentes escritórios utilizem a mesma infraestrutura sem que exista compartilhamento indevido de dados.

# 📌 Objetivos do Produto
## 2.1 Objetivo geral

Desenvolver um MVP funcional capaz de demonstrar a viabilidade técnica da solução para escritórios de advocacia na **organização, acompanhamento e administração de suas atividades jurídicas e financeiras**.

## 2.2 Objetivos específicos

O sistema deverá:

- Centralizar informações de clientes e processos.
- Facilitar o acompanhamento de processos judiciais.
- Permitir o gerenciamento de atividades e tarefas.
- Permitir a delegação de atividades para usuários e equipes.
- Controlar prazos e audiências.
- Permitir o gerenciamento financeiro do escritório.
- Disponibilizar controle granular de permissões.
- Garantir isolamento entre diferentes escritórios.
- Registrar operações relevantes por meio de auditoria.
- Permitir exportação dos dados.
- Permitir geração de backup completo dos dados do escritório (tenant).
- Permitir notificações aos usuários.
- Criar uma base tecnológica capaz de evoluir para uma plataforma comercial.

# 📌 Implementação funcional
```
TCC
 │
 ├── Relatório técnico
 │
 └── MVP funcional
       │
       ├── Backend
       ├── Frontend
       ├── Banco de dados
       ├── Docker
       ├── Documentação
       └── Testes
```

# 📌 Stack Tecnológica

| Item | Tecnologia | Situação |
|---|---|---|
| Linguagem | [Java 25 (LTS)](https://www.oracle.com/br/java/technologies/downloads/#jdk25-windows) | ✅ Definido |
| Build e dependências | [Maven 3.10.3](https://maven.apache.org/download.cgi) | ✅ Definido |
| IDE | [IntelliJ IDEA](https://www.jetbrains.com/idea/download/?section=windows) | ✅ Definido |
| Banco de dados | PostgreSQL 18 | ✅ Definido |
| Migrações de banco | Flyway | ✅ Definido |
| Framework backend | [Spring Boot](https://start.spring.io/) 4.2.0 | ✅ Definido |
| Persistência | Spring Data JPA / Hibernate 7.4 | ✅ Definido (versão gerenciada pelo Spring Boot) |
| Modularidade | Spring Modulith 2.2.0 | ✅ Definido |
| Autenticação/autorização | Spring Security 7.2 + JWT (OAuth2 Resource Server) | ✅ Definido (token emitido pela própria aplicação com `JwtEncoder`, assinatura RS256; [ADR-014](doc-mvp/04-arquitetura-e-design-tecnico/adrs.md#adr-014--emissor-do-jwt-a-própria-aplicação-com-jwtencoder)) |
| Documentação da API | SpringDoc OpenAPI 3.2.1 (Swagger UI) | ✅ Definido |
| Observabilidade | Spring Boot Actuator | ✅ Definido |
| Testes | JUnit 6, Testcontainers 2, Spring Modulith Test / ArchUnit | ✅ Definido (ArchUnit 1.5.1 vem pelo Spring Modulith; regras de camadas em `CamadasTest`) |
| Armazenamento de arquivos | Disco local ou S3 (AWS SDK v2; AWS S3, MinIO, R2) | ✅ Implementado ([ADR-017](doc-mvp/04-arquitetura-e-design-tecnico/adrs.md#adr-017)) |
| Containers | Docker | ✅ Definido |
| Frontend | Angular 22 + Angular Material (SCSS) | ✅ Implementado (repositório `tcc-frontend-ads-ifba`; testes com Vitest, cliente da API gerado do OpenAPI) |

# 📌 MVP
## Fluxo de utilização de um escritório
```
Proprietário cria escritório
        ↓
Cadastra usuários
        ↓
Define grupos/permissões
        ↓
Cadastra cliente
        ↓
Cadastra processo
        ↓
Cria atividade
        ↓
Delega atividade
        ↓
Usuário executa atividade
        ↓
Registra movimentação
        ↓
Controla honorário/receita
        ↓
Consulta informações no dashboard
```

## O grande diferencial do MVP
> Multi-tenancy + autorização baseada em permissões.

```
ESCRITÓRIO A
├── João
├── Maria
├── Cliente A
└── Processo A


ESCRITÓRIO B
├── Carlos
├── Pedro
├── Cliente B
└── Processo B
```
E provar que:
> João, mesmo que tente manipular uma requisição para acessar o processo do Escritório B, não consegue.

## Estratégia de multi-tenancy
O principal diferencial do MVP é o isolamento entre escritórios. As estratégias avaliadas foram:

| Estratégia | Avaliação para o MVP |
|---|---|
| Schema compartilhado + coluna `tenant_id` | ✅ **Adotada** |
| Schema por tenant | Complica Flyway, testes e operação |
| Banco por tenant | Excessivo para o MVP |

Estratégia adotada: **schema compartilhado + coluna `tenant_id`**.

Regras:
- Toda tabela de negócio possui a coluna `tenant_id`.
- Filtro na aplicação (Hibernate `@TenantId`).
- **Row-Level Security (RLS) do PostgreSQL** como segunda camada de defesa.
- O tenant é obtido **sempre do token JWT** do usuário autenticado, nunca de parâmetro, header ou corpo da requisição.

```
Requisição → JWT → tenant_id → Filtro da aplicação → RLS no PostgreSQL
```

Assim, mesmo que um desenvolvedor esqueça um `WHERE tenant_id = ?`, o banco impede o acesso a dados de outro escritório.

## Escopo
As funcionalidades do MVP são classificadas em **obrigatórias** (necessárias para demonstrar a proposta do TCC) e **desejáveis** (implementadas se houver prazo disponível). **Situação em 28/12/2026: todas, obrigatórias e desejáveis, estão implementadas no backend e têm tela no frontend.**

| Área | Obrigatórias | Desejáveis |
|---|---|---|
| 🔐 Segurança | Cadastro/login, usuários, escritórios/tenants, grupos, permissões, controle de acesso, isolamento entre escritórios, auditoria básica | Permissões individuais por usuário |
| ⚖️ Jurídico | Clientes, processos, partes, movimentações | Prazos e audiências |
| 📋 Operacional | Atividades, delegação para usuários, status | Equipes (delegação para equipes), comentários, histórico |
| 💰 Financeiro | Honorários, receitas, despesas, contas a receber, contas a pagar, pagamentos (baixa de contas) | Contratos, categorias, centros de custo, parcelamentos, relatórios básicos |
| 📊 Dashboard | Indicadores básicos | — |
| 📁 Outros | — | Documentos, notificações, exportação/backup dos dados do escritório |

Indicadores básicos do dashboard:
- quantidade de clientes;
- processos ativos;
- atividades pendentes;
- prazos;
- receitas;
- despesas;
- contas a receber;
- contas a pagar.

> O maior risco do projeto não é a arquitetura, e sim o escopo. O módulo financeiro é extenso, por isso apenas o núcleo financeiro é obrigatório.

## Plano
```
Plano
└── FREE
```

## O foco do MVP
> SaaS multi-tenant + controle de permissões + gestão jurídica + delegação de atividades + financeiro básico.

# 📌 Teste
## Testes unitários
Regras de negócio (JUnit).

## Testes de integração
Banco de dados, APIs etc., executados com **Testcontainers** (PostgreSQL real, e não banco em memória).

## Testes de autorização
Por exemplo:
```
Usuário A → Cliente do próprio escritório → PERMITIDO

Usuário A → Cliente de outro escritório → NEGADO

Usuário sem permissão → Criar processo → NEGADO

Usuário com permissão → Criar processo → PERMITIDO
```

## Teste de isolamento multi-tenant
É o teste mais importante do projeto, pois comprova o principal diferencial do MVP.
- Executado com **Testcontainers** (PostgreSQL real), incluindo as **políticas de RLS**.
- Deve validar as duas camadas de defesa: o filtro da aplicação e o RLS do banco (por exemplo, uma consulta sem filtro de `tenant_id` não pode retornar dados de outro escritório).

## Testes de arquitetura
- Verificação das fronteiras entre módulos com **Spring Modulith** (complementado por **ArchUnit** quando necessário).
- Garante que nenhum módulo acesse o `dominio` ou o `adaptador` interno de outro módulo.

## Testes do frontend
Componentes e fluxos com **Vitest** (`ng test`). Testes de ponta a ponta (E2E) no navegador ainda não existem.

# 📌 Roadmap futuro
- integração real com todos os tribunais;
- WhatsApp;
- Telegram;
- IA;
- API pública;
- Webhooks;
- SSO;
- Business/Enterprise completo;
- automações avançadas;
- infraestrutura empresarial;
- integrações contábeis;
- recursos avançados de documentos.

# 📌 Documentação
A documentação completa do MVP fica na pasta [`doc-mvp`](doc-mvp/README.md), organizada em dez áreas:

| # | Área | Principais documentos |
|---|---|---|
| 01 | Concepção e negócio | [Visão do Produto](doc-mvp/01-concepcao-e-negocio/visao-do-produto.md), [Modelo de Negócio](doc-mvp/01-concepcao-e-negocio/modelo-de-negocio.md), [Partes Interessadas](doc-mvp/01-concepcao-e-negocio/partes-interessadas.md), [Glossário](doc-mvp/01-concepcao-e-negocio/glossario.md) |
| 02 | Requisitos e backlog | [Documento de Requisitos](doc-mvp/02-requisitos-e-backlog/documento-de-requisitos.md), [Regras de Negócio](doc-mvp/02-requisitos-e-backlog/regras-de-negocio.md), [Backlog do Produto](doc-mvp/02-requisitos-e-backlog/backlog-do-produto.md) |
| 03 | UX e design | [Personas](doc-mvp/03-ux-e-design/personas.md), [Jornadas e Fluxos](doc-mvp/03-ux-e-design/jornadas-e-fluxos.md), [Mapa de Telas e Wireframes](doc-mvp/03-ux-e-design/mapa-de-telas-e-wireframes.md), [Guia de Interface](doc-mvp/03-ux-e-design/guia-de-interface.md) |
| 04 | Arquitetura e design técnico | [Documento de Arquitetura](doc-mvp/04-arquitetura-e-design-tecnico/documento-de-arquitetura.md), [ADRs](doc-mvp/04-arquitetura-e-design-tecnico/adrs.md), [Modelo de Dados](doc-mvp/04-arquitetura-e-design-tecnico/modelo-de-dados.md), [Especificação da API](doc-mvp/04-arquitetura-e-design-tecnico/especificacao-da-api.md), [Diagramas UML](doc-mvp/04-arquitetura-e-design-tecnico/diagramas-uml.md) |
| 05 | Planejamento e gestão | [Plano do Projeto](doc-mvp/05-planejamento-e-gestao/plano-do-projeto.md), [Roadmap do MVP](doc-mvp/05-planejamento-e-gestao/roadmap.md), [Gestão de Riscos](doc-mvp/05-planejamento-e-gestao/gestao-de-riscos.md) |
| 06 | Qualidade e testes | [Plano de Testes](doc-mvp/06-qualidade-e-testes/plano-de-testes.md), [Casos de Teste](doc-mvp/06-qualidade-e-testes/casos-de-teste.md), [Definição de Pronto](doc-mvp/06-qualidade-e-testes/definicao-de-pronto.md) |
| 07 | Código e desenvolvimento | [Configuração do Ambiente](doc-mvp/07-codigo-e-desenvolvimento/configuracao-do-ambiente.md), [Padrões de Código](doc-mvp/07-codigo-e-desenvolvimento/padroes-de-codigo.md), [Fluxo de Trabalho Git](doc-mvp/07-codigo-e-desenvolvimento/fluxo-de-trabalho-git.md), [Planos de Implementação das HUs](doc-mvp/07-codigo-e-desenvolvimento/planos-de-implementacao/) |
| 08 | Implantação e operação | [Plano de Implantação](doc-mvp/08-implantacao-e-operacao/plano-de-implantacao.md), [Runbook de Operação](doc-mvp/08-implantacao-e-operacao/runbook-de-operacao.md) |
| 09 | Usuário final e suporte | [Manual do Usuário](doc-mvp/09-usuario-final-e-suporte/manual-do-usuario.md), [FAQ e Suporte](doc-mvp/09-usuario-final-e-suporte/faq.md) |
| 10 | Segurança e conformidade | [Política de Segurança e Modelo de Ameaças](doc-mvp/10-seguranca-e-conformidade/politica-de-seguranca.md), [Matriz de Permissões](doc-mvp/10-seguranca-e-conformidade/matriz-de-permissoes.md), [Conformidade LGPD](doc-mvp/10-seguranca-e-conformidade/conformidade-lgpd.md) |

As pendências em aberto da documentação estão no [índice do `doc-mvp`](doc-mvp/README.md#pendências).

# 📌 Arquitetura do Software 🏗️
Arquitetura escolhida:
- Arquitetura Monólito Modular;
- DDD;
- Hexagonal (Ports and Adapters).

Essa escolha é particularmente escolhida devido o MVP precisa ser suficientemente simples para o TCC.

E irá evoluir posteriormente para microserviços quando houver uma justificativa real.

```
                       ┌─────────────────────────────┐
                       │          FRONTEND           │
                       │      Web Application        │
                       └──────────────┬──────────────┘
                                      │
                                    HTTPS
                                      │
                                      ▼
┌───────────────────────────────────────────────────────────────────────────┐
│                             MONÓLITO MODULAR                              │
│                                                                           │
│  ┌─────────────────────────────────────────────────────────────────────┐  │
│  │        REST API (adaptadores web de entrada de cada módulo)         │  │
│  └─────────────────────────────────────────────────────────────────────┘  │
│                                                                           │
│  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐ ┌───────────────┐  │
│  │  Identidade   │ │  Escritório   │ │  Autorização  │ │    Cliente    │  │
│  └───────────────┘ └───────────────┘ └───────────────┘ └───────────────┘  │
│                                                                           │
│  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐ ┌───────────────┐  │
│  │   Processo    │ │   Atividade   │ │  Financeiro   │ │   Documento   │  │
│  └───────────────┘ └───────────────┘ └───────────────┘ └───────────────┘  │
│                                                                           │
│  ┌───────────────┐ ┌───────────────┐ ┌───────────────┐ ┌───────────────┐  │
│  │  Notificação  │ │   Auditoria   │ │ Portabilidade │ │    Painel     │  │
│  └───────────────┘ └───────────────┘ └───────────────┘ └───────────────┘  │
│                                                                           │
│  Adaptadores de saída: persistência, e-mail, tribunais e storage          │
└───────────────┬───────────────────────────────────────┬───────────────────┘
                │                                       │
                ▼                        ┌──────────────┼──────────────┐
        ┌───────────────┐                ▼              ▼              ▼
        │  PostgreSQL   │           E-mail API    Judicial APIs     Storage
        └───────────────┘
```

Observações sobre o diagrama:
- Não existe uma camada "API / BFF" separada: na arquitetura hexagonal, os controllers REST são **adaptadores de entrada dentro de cada módulo** (`adaptador/entrada/web`).
- No MVP, só o Storage está implementado (disco ou S3, para documentos e pacotes de backup/exportação). E-mail API e Judicial APIs são evolução futura.
- E-mail API, Judicial APIs e Storage são acessados pelo **monólito**, por meio de adaptadores de saída, e não pelo banco de dados.

O ponto principal é:
> Um único deploy no MVP, mas módulos de negócio fortemente isolados internamente.

## Fronteiras entre módulos
Sem verificação automática, o monólito modular tende a se tornar um monólito acoplado. Por isso:
- As fronteiras são verificadas automaticamente com **Spring Modulith** (dependências entre módulos, eventos e documentação), complementado por **ArchUnit** quando necessário.
- Cada módulo é dono das suas próprias tabelas; um módulo não faz JOIN nem acessa diretamente tabelas de outro módulo.
- Um módulo só acessa outro pela sua **API pública** (interfaces expostas), nunca pelo `dominio` ou `adaptador` interno.

Essa regra é o que torna viável a futura extração para microserviços.

## Comunicação entre módulos
- **Chamada síncrona**: via API pública do módulo (interface Java), quando a resposta é necessária imediatamente.
- **Eventos de domínio**: para efeitos colaterais, como `notificacao` e `auditoria`.

```
Atividade  ──(AtividadeDelegadaEvent)──► Notificação e Auditoria
Financeiro ──(PagamentoRegistradoEvent)──► Auditoria
```

Os eventos utilizam `ApplicationEvent` do Spring com o **registro de publicação de eventos do Spring Modulith** (Event Publication Registry), que garante que o evento não seja perdido caso o consumidor falhe.

## Aplicação pragmática de DDD e Hexagonal
Aplicar a mesma estrutura completa em todos os módulos geraria excesso de código para o prazo do TCC. Por isso, o nível de rigor varia conforme a complexidade do módulo:

| Módulo | Abordagem |
|---|---|
| `autorizacao`, `escritorio`, `atividade`, `processo`, `financeiro` | DDD tático completo (agregados, invariantes, portas e adaptadores) |
| `identidade`, `cliente`, `documento`, `notificacao`, `auditoria`, `portabilidade` | Estrutura simplificada (mais próxima de CRUD) |
| `painel` | Só leitura (dashboard, HU26): caso de uso e controller sobre as APIs públicas dos outros módulos, sem domínio nem tabelas |

## Frontend
Código no repositório [tcc-frontend-ads-ifba](https://github.com/JandersonMota/tcc-frontend-ads-ifba).
```
src/app/
├── api              (cliente da API, gerado do OpenAPI)
├── nucleo           (sessão, HTTP, guards e layout: menu, busca global, atalhos)
├── compartilhado    (rótulos, formatos, validadores, documentos)
├── autenticacao     (entrar e criar conta)
├── painel           (dashboard)
├── agenda           (prazos e audiências)
├── clientes
├── processos
├── atividades
├── financeiro       (contas, honorários, contratos, caixa, relatórios)
├── notificacoes
├── perfil
└── configuracoes    (escritório, usuários, grupos e permissões, equipes,
                      categorias e centros de custo, auditoria, dados)
```
Os documentos não têm pasta de tela própria: são uma aba na ficha do cliente, do processo, da atividade e do contrato.

## Backend
Código no repositório [tcc-backend-ads-ifba](https://github.com/JandersonMota/tcc-backend-ads-ifba), gerado pelo Spring Initializr (Group `br.com.juridora`, Artifact `juridora-api`, Package name `br.com.juridora`, Jar, YAML). A classe principal `JuridoraApiApplication` fica no pacote raiz, e cada subpacote direto é um módulo do Spring Modulith.
```
src/main/java/br/com/juridora
│
├── compartilhado
│   ├── armazenamento
│   ├── dominio
│   ├── excecao
│   ├── exportacao
│   └── infraestrutura
│
├── identidade
│   ├── dominio
│   ├── aplicacao
│   ├── adaptador
│   └── configuracao
│
├── escritorio
│   ├── dominio
│   ├── aplicacao
│   ├── adaptador
│   └── configuracao
│
├── autorizacao
│   ├── dominio
│   ├── aplicacao
│   ├── adaptador
│   └── configuracao
│
├── cliente
│   ├── dominio
│   ├── aplicacao
│   ├── adaptador
│   └── configuracao
│
├── processo
│   ├── dominio
│   ├── aplicacao
│   ├── adaptador
│   └── configuracao
│
├── atividade
│   ├── dominio
│   ├── aplicacao
│   ├── adaptador
│   └── configuracao
│
├── financeiro
│   ├── dominio
│   ├── aplicacao
│   ├── adaptador
│   └── configuracao
│
├── documento
│   ├── dominio
│   ├── aplicacao
│   └── adaptador
│
├── notificacao
│   ├── dominio
│   ├── aplicacao
│   └── adaptador
│
├── auditoria
│   ├── dominio
│   ├── aplicacao
│   └── adaptador
│
├── portabilidade
│   ├── dominio
│   ├── aplicacao
│   └── adaptador
│
└── painel
    ├── aplicacao
    └── adaptador
```

> Os nomes de pacotes seguem a convenção Java: minúsculas e sem acentos (ex.: `escritorio`, `notificacao`).

Os módulos com DDD tático completo possuem a seguinte arquitetura interna. Por exemplo:
```
processo
│
├── dominio
│   ├── modelo
│   ├── servico
│   └── repositorio
│
├── aplicacao
│   ├── casodeuso
│   ├── comando
│   └── consulta
│
├── adaptador
│   ├── entrada
│   │   ├── web
│   │   └── evento
│   └── saida
│       └── persistencia
│
└── configuracao
```

Os módulos simplificados (como `cliente`) mantêm a separação entre `dominio`, `aplicacao` e `adaptador`, mas sem agregados elaborados nem separação entre `comando` e `consulta`.

Como funciona a comunicação Hexagonal:
```
           ADAPTADOR
                │
                ▼
        PORTA DE ENTRADA
                │
                ▼
           APLICAÇÃO
                │
                ▼
            DOMÍNIO
                │
                ▼
         PORTA DE SAÍDA
                │
                ▼
           ADAPTADOR
```

## Banco de dados
**PostgreSQL 18**.

Motivos:
- excelente suporte relacional;
- robusto;
- open source;
- ótimo suporte no ecossistema Java/Spring;
- adequado para SaaS;
- suporta crescimento;
- excelente para containers;
- suporta Row-Level Security (RLS), utilizado no isolamento entre escritórios;
- permite evoluir posteriormente.

O banco não é criado automaticamente pelo Hibernate em produção e sim com **Flyway**. As migrações também criam as **políticas de RLS** das tabelas de negócio.
```
V1__criar_event_publication.sql
V2__criar_escritorio.sql
V3__criar_usuario.sql
...
V31__chaves_por_tenant_e_rls_do_escritorio.sql
```
Lista completa das 31 migrações: [Modelo de Dados](doc-mvp/04-arquitetura-e-design-tecnico/modelo-de-dados.md#4-ordem-prevista-das-migrações).

## Auditoria
- Implementada pelo módulo `auditoria` como **listener de eventos de domínio** publicados pelos demais módulos (mesmo mecanismo da seção [Comunicação entre módulos](#comunicação-entre-módulos)).
- Os registros são gravados na tabela `registro_auditoria`:

| Coluna | Descrição |
|---|---|
| `id` | Identificador do registro |
| `tenant_id` | Escritório ao qual o registro pertence |
| `usuario_id` | Usuário que executou a ação |
| `acao` | Ação executada (criação, alteração, exclusão etc.) |
| `entidade` / `entidade_id` | Entidade afetada e seu identificador |
| `ocorrido_em` | Data/hora da operação |
| `dados_alterados` | Valores antes e depois (JSONB) |

## Backup e portabilidade de dados
O backup oferecido pelo sistema refere-se aos **dados do escritório** (todos os registros do seu `tenant_id`), e não ao banco de dados inteiro.

- **Backup completo do escritório**: em schema compartilhado, consiste na extração de todos os registros com o `tenant_id` do escritório. Por isso, backup e exportação são unificados em um único módulo: **`portabilidade`**.
- **Exportação de dados**: utiliza o mesmo módulo, permitindo exportar o conjunto completo ou parte dos dados do escritório.
- O acesso é exclusivo do **proprietário** do escritório: não há permissão que o libere a outro usuário.
- O pacote é um ZIP gerado em segundo plano e disponível por 7 dias (backup em JSON com os arquivos dos documentos; exportação em CSV ou JSON).
- **Backup da infraestrutura** (banco inteiro, com todos os escritórios) é responsabilidade operacional (`pg_dump`, snapshot), não é um módulo de negócio e não fica disponível aos usuários do sistema.
