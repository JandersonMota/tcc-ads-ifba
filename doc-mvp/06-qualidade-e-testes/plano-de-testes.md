# Plano de Testes

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 28/12/2026

## 1. Objetivo

Garantir que o MVP cumpre os requisitos e, principalmente, **comprovar o isolamento entre escritórios e o controle de permissões**, que são o diferencial do projeto.

## 2. Níveis de teste

| Nível | O que cobre | Ferramentas | Quando executa |
|---|---|---|---|
| Unitário | Regras de domínio e casos de uso, sem Spring nem banco | JUnit 6 (Jupiter), AssertJ, Mockito (apenas para portas) | Local e CI |
| Integração | Persistência, migrações, REST API | Spring Boot Test, **Testcontainers 2 (PostgreSQL)**, MockMvc | Local e CI |
| Autorização | Permissões por endpoint | Spring Security Test | Local e CI |
| Isolamento multi-tenant | Filtro `@TenantId` **e** RLS | Testcontainers | Local e CI |
| Arquitetura | Fronteiras entre módulos e camadas | Spring Modulith (`ApplicationModules.verify()`), ArchUnit | Local e CI |
| Frontend | Componentes e fluxos | Vitest (`ng test`, padrão do Angular 22) | Local e CI |
| Ponta a ponta (E2E) | Fluxo principal do MVP no navegador | *a definir* (ex.: Playwright) — **ainda não implementado** | Antes de cada entrega |
| Usabilidade | Facilidade de uso | Teste moderado com 2–3 advogados — **ainda não realizado** | Antes da defesa |

Não usar H2 ou banco em memória: RLS e tipos do PostgreSQL só são testados no PostgreSQL real.

As versões das ferramentas são as gerenciadas pelo Spring Boot 4.2.0. O projeto já contém:
- `TestcontainersConfiguration`: contêiner PostgreSQL que roda o mesmo script de usuários do ambiente local. O Flyway conecta como `app_owner` e a aplicação como `app_user`, sem `BYPASSRLS` (§5).
- `ModularidadeTest` (`ApplicationModules.verify()` + documentação dos módulos) e `CamadasTest` (ArchUnit).
- `IsolamentoMultiTenantIT` (HU03): as duas camadas de isolamento, cada uma também sozinha, mais os cenários sem tenant e de tenant vazando entre transações.
- `RlsTodaTabelaNegocioIT`: toda tabela com `tenant_id` tem RLS `ENABLE` + `FORCE` e política; `IntegridadePorTenantIT` (V31): chave estrangeira para a linha de outro escritório é recusada, e o escritório só vê a própria linha.
- `ControleDeAcessoTest` (arquitetura: todo endpoint com regra) e `ControleDeAcessoIT` (todas as rotas protegidas, sem a permissão → `403`).
- `DocumentacaoApiIT` e `NomesDosEsquemasTest`: a especificação OpenAPI que gera o cliente TypeScript do frontend.
- Um `*IT` por funcionalidade (clientes, processos, atividades, financeiro, documentos, notificações, portabilidade etc.), com o apoio do `ApoioApi`.

Última execução completa do backend (17/12/2026): 58 classes `*Test` (415 testes) e 46 `*IT` (380 testes), 795 no total, sem falhas, com 97,3% das instruções e 97,0% das linhas cobertas no relatório do JaCoCo. O frontend tem 49 arquivos `*.spec.ts`, com 226 casos (contagem no código em 28/12/2026); a cobertura dele não é medida.

Testes de integração usam o sufixo `*IT` e são executados pelo Failsafe na fase `verify`. Os unitários usam `*Test` e são executados pelo Surefire. As duas suítes rodam no `./mvnw verify` e no CI. A imagem do PostgreSQL é fixada em `postgres:18`, a mesma usada no ambiente local, em vez de `postgres:latest`, para que os testes sejam reprodutíveis.

## 3. Estratégia por risco

| Área | Prioridade | Justificativa |
|---|---|---|
| Isolamento entre escritórios | **Crítica** | Diferencial do MVP; falha = vazamento de dados |
| Autorização | **Crítica** | Controle granular é requisito central |
| Financeiro (saldos, status) | Alta | Erros de cálculo afetam confiança |
| Fluxos de status da atividade | Média | Regras de transição |
| CRUDs simples | Média | Cobertos por testes de integração da API |

## 4. Critérios de entrada e saída

**Entrada (por funcionalidade):** história com critérios de aceitação; ambiente Docker funcionando.

**Saída (para a entrega do MVP):**
- 100% dos testes de isolamento e de autorização passando.
- Todos os critérios de aceitação das histórias obrigatórias verificados.
- `ApplicationModules.verify()` passando.
- Sem defeitos de severidade crítica ou alta abertos.
- Cobertura de linhas ≥ 70% nos módulos de DDD completo *(meta proposta, medida com JaCoCo; o build não reprova abaixo dela)*.

## 5. Ambiente de teste

- PostgreSQL em contêiner (Testcontainers), com as migrações Flyway aplicadas.
- Aplicação conectando com usuário **sem `SUPERUSER`/`BYPASSRLS`**, igual à produção.
- Dados de teste fictícios, criados pelos próprios testes (dois escritórios: A e B).

## 6. Gestão de defeitos

Registrados como *issues* no GitHub com rótulo `bug` e severidade:

| Severidade | Exemplo |
|---|---|
| Crítica | Acesso a dados de outro escritório; perda de dados |
| Alta | Funcionalidade obrigatória indisponível; permissão ignorada |
| Média | Regra de negócio incorreta com contorno |
| Baixa | Problema visual ou de texto |

Casos de teste detalhados: [casos-de-teste.md](casos-de-teste.md).
