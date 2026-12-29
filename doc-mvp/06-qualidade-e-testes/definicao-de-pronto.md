# Definição de Preparado e de Pronto

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 17/12/2026

## Definição de Preparado (DoR)

Uma história pode entrar na sprint quando:

- [ ] Está escrita no formato *Como / quero / para*.
- [ ] Tem critérios de aceitação claros.
- [ ] O módulo dono está identificado.
- [ ] A permissão necessária está definida (ver [Matriz de Permissões](../10-seguranca-e-conformidade/matriz-de-permissoes.md)).
- [ ] Dependências (outras histórias, decisões pendentes) estão resolvidas.
- [ ] Está estimada.

## Definição de Pronto (DoD)

Uma história só está pronta quando:

**Código**
- [ ] Segue os [Padrões de Código](../07-codigo-e-desenvolvimento/padroes-de-codigo.md) e a estrutura do módulo.
- [ ] Tabelas novas com `tenant_id`, índice e RLS na migração Flyway.
- [ ] Endpoint protegido por permissão; nenhum `tenantId` aceito da requisição.
- [ ] Operações relevantes publicam evento auditável.
- [ ] Revisado (*pull request* com o checklist de arquitetura).

**Testes**
- [ ] Testes unitários das regras de negócio.
- [ ] Testes de integração da API.
- [ ] Testes de autorização (4 cenários) e de isolamento multi-tenant do recurso.
- [ ] `mvn verify` passando no CI (inclui `ApplicationModules.verify()`).

**Produto**
- [ ] Critérios de aceitação verificados.
- [ ] Tela correspondente implementada, com estados de carregando, vazio, erro e sem permissão.

**Documentação**
- [ ] Documentos afetados em `doc-mvp/` atualizados (requisitos, API, modelo de dados, manual).
- [ ] ADR criado se houve decisão arquitetural.

## Critérios de qualidade do código

| Critério | Meta |
|---|---|
| Build | Sem erros nem testes falhando |
| Cobertura (módulos DDD completo) | ≥ 70% de linhas *(proposta; em 17/12/2026 o JaCoCo mostrava 97% das instruções no projeto todo)* |
| Análise estática | Sem problemas críticos (inspeções do IntelliJ; SonarLint opcional) |
| Dependências | Sem vulnerabilidades críticas conhecidas (Dependabot) |
