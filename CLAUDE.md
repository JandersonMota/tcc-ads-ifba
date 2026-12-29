# CLAUDE.md

## Projeto
Sistema de Gestão Jurídica SaaS multi-tenant para escritórios de advocacia (MVP de TCC em Análise e Desenvolvimento de Sistemas). Visão, escopo e decisões arquiteturais estão no `README.md`.

## Ferramentas
- **Linguagem:** Java 25 (LTS)
- **Build:** Maven 3.10.3
- **IDE:** IntelliJ IDEA
- **Framework:** Spring Boot 4.2.0, Spring Data JPA / Hibernate 7.4, Spring Modulith 2.2.0, Spring Security 7.2 + JWT (OAuth2 Resource Server), SpringDoc OpenAPI 3.2.1, Spring Boot Actuator
- **Banco de Dados:** PostgreSQL 18 (imagem Docker `postgres:18`), com migrações via Flyway
- **Testes:** JUnit 6, Testcontainers 2, Spring Modulith Test / ArchUnit; frontend com Vitest
- **Código do backend:** repositório `tcc-backend-ads-ifba`, pacote raiz `br.com.juridora`, classe principal `JuridoraApiApplication`
- **Containers:** Docker
- **Frontend:** Angular 22 + Angular Material, SCSS (repositório `tcc-frontend-ads-ifba`)

## Regras de Arquitetura
- Monólito modular + DDD + Hexagonal (Ports and Adapters).
- **Multi-tenancy:** schema compartilhado com coluna `tenant_id` em toda tabela de negócio; filtro na aplicação (Hibernate `@TenantId`) e Row-Level Security no PostgreSQL.
- O `tenant_id` vem **sempre do token JWT**, nunca de parâmetro, header ou corpo da requisição.
- Cada módulo é dono das suas tabelas: sem JOIN ou acesso direto a tabelas de outro módulo.
- Um módulo só acessa outro pela API pública; nunca pelo `dominio` ou `adaptador` interno.
- Efeitos colaterais entre módulos (notificação, auditoria) via eventos de domínio.
- Schema do banco criado apenas por migrações Flyway (incluindo políticas de RLS), nunca pelo Hibernate.
- DDD tático completo em `autorizacao`, `escritorio`, `atividade`, `processo`, `financeiro`; estrutura simplificada em `identidade`, `cliente`, `documento`, `notificacao`, `auditoria`, `portabilidade` e `painel` (só leitura, sem domínio) (ADR-009). Categorias e centros de custo são agregados do `financeiro`.
- Pacotes e módulos (backend e frontend) em **português**, minúsculas e sem acentos (ex.: `processo`, `notificacao`, `adaptador.entrada.web`).

## Regras do Sistema de Design
Essas regras previnem as inconsistências visuais encontradas e corrigidas na auditoria de UI/UX. Siga-as rigorosamente ao escrever ou editar qualquer componente.

> **Pendente:** as regras ainda não foram escritas nesta seção. Até lá, siga o [Guia de Interface](doc-mvp/03-ux-e-design/guia-de-interface.md). Não invente regras visuais.
