# Documento de Arquitetura de Software

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 21/11/2026
> **Fontes:** [`README.md`](../../README.md) (seção Arquitetura)

Este documento organiza a arquitetura no modelo **C4** (contexto, contêineres, componentes). As decisões e suas justificativas estão nos [ADRs](adrs.md).

Os diagramas UML (casos de uso, pacotes, classes, estados, sequência, atividades e implantação) estão em [Diagramas UML](diagramas-uml.md).

## 1. Estilo arquitetural

- **Monólito modular** (um único deploy, módulos fortemente isolados).
- **DDD** (tático completo nos módulos centrais; simplificado nos de suporte).
- **Hexagonal** (Ports and Adapters) dentro de cada módulo.
- Evolução para microsserviços apenas com justificativa real.

## 2. Nível 1 – Contexto

```
   ┌──────────────────────┐
   │ Usuários do escritório│  Proprietário, Gerente, Advogado, Estagiário, Usuário
   └──────────┬───────────┘
              │ HTTPS (navegador)
              ▼
   ┌──────────────────────┐        ┌───────────────────┐
   │ Sistema de Gestão     │──────► │ Serviço de e-mail │ (desejável no MVP)
   │ Jurídica SaaS         │        └───────────────────┘
   │                       │        ┌───────────────────┐
   │                       │──────► │ Storage de arquivos│ (HU33: disco ou S3, ADR-017)
   │                       │        └───────────────────┘
   │                       │        ┌───────────────────┐
   │                       │──────► │ APIs dos tribunais │ (fora do MVP)
   └──────────────────────┘        └───────────────────┘
```

## 3. Nível 2 – Contêineres

| Contêiner | Tecnologia | Responsabilidade |
|---|---|---|
| Aplicação web (SPA) | Angular 22 + Angular Material (SCSS), repositório `tcc-frontend-ads-ifba` | Interface do usuário; consome a REST API |
| Aplicação backend | Java 25, Spring Boot 4.2.0, Spring Modulith 2.2.0 | REST API (documentada com SpringDoc OpenAPI), regras de negócio, segurança, eventos |
| Banco de dados | PostgreSQL 18 | Dados de todos os tenants (schema compartilhado + RLS), registro de eventos, auditoria |

```
SPA ──HTTPS/JSON──► Backend (monólito modular) ──JDBC──► PostgreSQL
                          │
                          ├──► E-mail (SMTP/API)
                          ├──► Storage
                          └──► APIs judiciais (futuro)
```

## 4. Nível 3 – Componentes (módulos do backend)

| Módulo | Responsabilidade | Abordagem | Depende de |
|---|---|---|---|
| `compartilhado` | Tipos base, exceções, `TenantContext`, infraestrutura comum | — | — |
| `identidade` | Cadastro, login, emissão de JWT | Simplificada | `escritorio`, `autorizacao` |
| `escritorio` | Escritórios | DDD completo | — |
| `autorizacao` | Grupos, permissões, permissões efetivas | DDD completo | `identidade` (IDs) |
| `cliente` | Clientes | Simplificada | — |
| `processo` | Processos, partes, movimentações, prazos, audiências | DDD completo | `cliente` (API pública) |
| `atividade` | Atividades, delegação, equipes, comentários | DDD completo | `cliente`, `processo` (API pública) |
| `financeiro` | Honorários, receitas, despesas, contas, pagamentos | DDD completo | `cliente`, `processo` (API pública) |
| `documento` | Documentos anexados a cliente, processo, atividade e contrato (HU33); conteúdo em disco ou S3 | Simplificada | `cliente`, `processo`, `atividade`, `financeiro`, `escritorio` (API pública) |
| `notificacao` | Central de notificações no sistema (HU34): atividade delegada ou na fila da equipe, comentada, prazo e audiência atribuídos e audiência redesignada | Simplificada | Eventos de `atividade` e `processo`; `atividade`, `processo` e `identidade` (API pública) |
| `auditoria` | `registro_auditoria` | Simplificada | Eventos |
| `portabilidade` | Backup e exportação do escritório (HU35): pacote ZIP gerado em segundo plano, guardado 7 dias no armazenamento de arquivos | Simplificada | `FonteDeExportacao` (contrato no `compartilhado`) implementada por cada módulo, sem depender deles; armazenamento de arquivos do `compartilhado` |
| `painel` | Dashboard com indicadores (HU26), só leitura e sem tabelas | Simplificada, sem domínio | `cliente`, `processo`, `atividade`, `financeiro` (API pública) |

Estrutura de pacotes, fluxo hexagonal e exemplos de código: [README do repositório](../../README.md). Código: repositório [tcc-backend-ads-ifba](https://github.com/JandersonMota/tcc-backend-ads-ifba), pacote raiz `br.com.juridora` (um subpacote por módulo).

## 5. Pipeline de uma requisição

```
Requisição HTTPS
   ↓ Spring Security valida o JWT (autenticação)
   ↓ TenantContext lê o tenant_id do token
   ↓ @PreAuthorize verifica a permissão (autorização)
   ↓ Controller (adaptador/entrada/web) → caso de uso (aplicacao)
   ↓ Início da transação: set_config('app.tenant_id', …)
   ↓ Domínio aplica as regras
   ↓ Repositório (adaptador/saida/persistencia) – filtro @TenantId + RLS
   ↓ Commit → eventos publicados → auditoria / notificacao
```

## 6. Visões transversais

| Tema | Decisão | Detalhe |
|---|---|---|
| Multi-tenancy | Schema compartilhado + `tenant_id` + `@TenantId` + RLS; `TenantContext` com `ScopedValue` e `set_config` no início da transação | [ADR-002](adrs.md#adr-002), [ADR-003](adrs.md#adr-003), [ADR-012](adrs.md#adr-012) |
| Comunicação entre módulos | API pública síncrona + eventos de domínio com Event Publication Registry | [ADR-005](adrs.md#adr-005) |
| Persistência | Spring Data JPA; schema por Flyway; `ddl-auto=validate` | [ADR-004](adrs.md#adr-004) |
| Segurança | Spring Security + JWT; permissões no formato `RECURSO_ACAO` | [Política de Segurança](../10-seguranca-e-conformidade/politica-de-seguranca.md) |
| Auditoria | Listener de eventos → `registro_auditoria` | [ADR-007](adrs.md#adr-007) |
| Backup/Exportação | Módulo `portabilidade` | [ADR-006](adrs.md#adr-006) |
| Armazenamento de arquivos | Porta `ArmazenamentoDeArquivos` com adaptadores de disco e S3 (HU33) | [ADR-017](adrs.md#adr-017) |
| Erros da API | Problem Details (RFC 9457) | [Especificação da API](especificacao-da-api.md) |
| Observabilidade | Logs estruturados com `tenant_id` e `user_id`; Spring Boot Actuator | [Runbook](../08-implantacao-e-operacao/runbook-de-operacao.md) |

## 7. Atributos de qualidade e como são atendidos

| Atributo | Mecanismo |
|---|---|
| Segurança/isolamento | Duas camadas (aplicação + RLS), tenant do JWT, testes de isolamento |
| Manutenibilidade | Módulos com fronteiras verificadas (`ApplicationModules.verify()`) |
| Evolutividade | Fronteiras e eventos permitem extrair módulos para serviços |
| Testabilidade | Hexagonal (portas com implementações falsas), Testcontainers |
| Auditabilidade | Eventos de domínio persistidos e `registro_auditoria` imutável |

## 8. Pendências técnicas

- [x] Versão do Spring Boot: **4.2.0** (projeto gerado pelo Spring Initializr com a 4.1.2 e atualizado em 27/11/2026).
- [ ] Framework do frontend.
- [x] Emissor do JWT: **próprio**, com `JwtEncoder` e RS256 ([ADR-014](adrs.md#adr-014)).
- [ ] Formato do arquivo de backup/exportação.
- [ ] Provedor de hospedagem da demonstração.
