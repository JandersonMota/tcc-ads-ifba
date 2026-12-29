# Roadmap do MVP

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 28/12/2026
> **Fonte:** [`README.md`](../../README.md)

## 1. Entregas do MVP

Versões no formato SemVer; datas conforme o calendário do TCC *(a definir)*.

| Versão | Fase | Conteúdo | Épicos |
|---|---|---|---|
| `0.1.0` | 0 – Fundação | Projeto Maven/Spring Boot/Spring Modulith, Docker, Flyway, CI, `TenantContext` + `@TenantId` + RLS com testes de isolamento | EP01 |
| `0.2.0` | 1 – Segurança | Cadastro de escritório, login/JWT, usuários, grupos, permissões, auditoria | EP02–EP04 |
| `0.3.0` | 2 – Jurídico | Clientes, processos, partes, movimentações (prazos/audiências se classificados) | EP05–EP07 |
| `0.4.0` | 3 – Operacional | Atividades, delegação, status | EP08 |
| `0.5.0` | 4 – Financeiro e dashboard | Honorários, receitas, despesas, contas, pagamentos, indicadores | EP10, EP12 |
| `0.6.0` | 5 – Desejáveis | Conforme o prazo: equipes, comentários, permissões individuais, financeiro complementar, documentos, notificações, backup/exportação | EP09, EP11, EP13, EP14 |
| `1.0.0` | 6 – Encerramento | Testes finais, documentação, versão apresentada à banca | — |

```
0.1 Fundação → 0.2 Segurança → 0.3 Jurídico → 0.4 Operacional → 0.5 Financeiro + Dashboard
     → [0.6 Desejáveis] → 1.0 Defesa do TCC
```

O marco **0.5.0** conclui todas as funcionalidades obrigatórias.

**Situação em 28/12/2026:** o backend concluiu as fases 0 a 5: todas as histórias obrigatórias e desejáveis (HU01 a HU35) estão na `main`, mais a revisão de permissões (uma por ação) e de integridade do banco (V31). O frontend Angular tem as 39 telas previstas, cobrindo todas as histórias com interface (HU05 a HU35). Faltam os testes de ponta a ponta e de usabilidade e a hospedagem da demonstração. Ainda não há *tags* nem *releases* no GitHub: criá-las junto com a fase 6.

## 2. Critérios para fechar cada versão

- Histórias da fase atendendo à [Definição de Pronto](../06-qualidade-e-testes/definicao-de-pronto.md).
- Testes de isolamento e de autorização passando.
- *Tag* e *release* no GitHub.

## 3. Após o MVP

Itens fora do escopo do TCC, listados no README como evolução futura: integração com tribunais, WhatsApp, Telegram, IA, API pública, webhooks, SSO, planos pagos, automações avançadas, integrações contábeis e recursos avançados de documentos.

```
MVP → V1 → V2 → Business → Enterprise → IA
```
