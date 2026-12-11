# Plano de Implementação – HU26 (Dashboard)

> **Escopo:** MVP (TCC) · **Status:** Concluída (mergeada na `main`) · **Criado em:** 01/12/2026 · **Atualizado em:** 01/12/2026

## 1. A história

> **HU26:** Como proprietário, quero ver um dashboard com indicadores jurídicos e financeiros para acompanhar o escritório. *(EP12, 5 pontos)*

**Critérios de aceitação** (escritos nesta HU, porque o backlog só tinha a história; decisões do autor em 01/12/2026, ver D1 a D4)
1. Com `DASHBOARD_VISUALIZAR`, vejo os clientes ativos, os processos por status, as atividades pendentes do escritório e as minhas, os prazos vencidos e dos próximos 7 dias e as 5 primeiras atividades minhas.
2. Com `FINANCEIRO_VISUALIZAR`, vejo também receitas, despesas e saldo do período (padrão: mês atual), o que falta receber e pagar nas contas abertas (com o atrasado) e as 5 primeiras contas atrasadas ou vencendo em 7 dias. Sem ela, o bloco financeiro não vem (CT25).
3. Receitas e despesas incluem as geradas por pagamento (RN19), sem contar o pagamento duas vezes; conta paga ou cancelada não entra no que falta.
4. Período invertido → `400`. Nada de outro escritório entra nos números (RN02).

**Requisitos relacionados:** RF24, RN02, RN15, RN18, RN19, RN22, Matriz de Permissões, Especificação da API, wireframe do dashboard (Mapa de Telas §3).

**Ponto de partida:** HU25 na `main` (PR #38, `72740a6`).

---

## 2. Decisões

**D1. Módulo `painel`** *(decidido pelo autor em 01/12/2026)*. Módulo novo, o 13º, só de leitura e sem tabelas: `ConsultarPainelCasoDeUso` (aplicação) e `PainelController` em `GET /api/painel`, como a especificação já previa. Ele lê as APIs públicas de `cliente`, `processo`, `atividade` e `financeiro`; nenhum módulo depende dele, então não há ciclo. `atividade` e `financeiro` ganham as interfaces `AtividadeApi` e `FinanceiroApi`, já previstas nos `package-info`.

**D2. Período: mês atual, com filtro** *(decidido pelo autor em 01/12/2026)*. Receitas, despesas e saldo do mês atual (fuso `America/Sao_Paulo`); `dataDe` e `dataAte` opcionais mudam o período. O que falta receber e pagar é o saldo das contas abertas, sem período, com quanto está atrasado (RN18).

**D3. Prazos das atividades** *(decidido pelo autor em 01/12/2026)*. Prazos e audiências processuais (RF16, RF17) ainda não existem; o indicador "prazos" usa o prazo das atividades pendentes do escritório: vencidos (antes de hoje) e próximos (de hoje a hoje + 7).

**D4. Listas curtas** *(decidido pelo autor em 01/12/2026)*. As 5 primeiras atividades minhas (ordem da HU21) e as 5 primeiras contas abertas, a receber e a pagar, atrasadas ou vencendo em 7 dias (vencimento mais antigo primeiro), com o nome do cliente na conta a receber (`ClienteApi.resumos`).

**D5. Bloco financeiro pela permissão.** O controller confere `FINANCEIRO_VISUALIZAR` nas autoridades do token; sem ela, o caso de uso nem consulta o financeiro e `financeiro` vem `null`. A rota em si exige `DASHBOARD_VISUALIZAR` (todos os grupos padrão).

**D6. Consultas.** Contagens e somas no banco (`count`, `sum` com `case`), uma transação de leitura para todo o dashboard. O saldo em aberto é a soma das contas abertas menos a soma dos pagamentos delas; receitas e despesas somam as tabelas `receita` e `despesa` pelo índice `(tenant_id, data)`, que já têm as geradas pelos pagamentos.

**D7. Sem migração e sem auditoria.** Só leitura; a próxima migração continua a `V19`.

**Fora do escopo:** gráficos e séries históricas, prazos e audiências processuais (RF16, RF17), indicadores por advogado, cache.

---

## 3. Contrato

```
GET /api/painel?dataDe=&dataAte=   200 | 400   DASHBOARD_VISUALIZAR (financeiro só com FINANCEIRO_VISUALIZAR)

resposta { hoje,
  clientes { ativos }, processos { ativos, suspensos, desativados },
  atividades { pendentes, minhasPendentes, prazos { vencidos, proximos, ate }, minhas[ { id, titulo, status, prioridade, prazo, atrasada } ] },
  financeiro { periodo { de, ate }, receitas, despesas, saldo,
    aReceber { contas, emAberto, atrasadas, atrasado }, aPagar { … }, vencimentoAte,
    contasPendentes[ { id, tipo, descricao, clienteId, cliente, fornecedor, saldo, vencimento, atrasada } ] } | null }
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `painel` (novo)
| Pacote | Classes |
|---|---|
| `aplicacao` | `ConsultarPainelCasoDeUso`, `DadosDoPainel` |
| `adaptador.entrada.web` | `PainelController`, `PainelResponse` |

### `cliente`
- `ClienteApi.contarAtivos` (`ClienteRepositorio.contarAtivos`, `countByAtivoTrue`).

### `processo`
- `ContagemDeProcessos` e `ProcessoApi.contarPorStatus` (`ProcessoRepositorio.contarPorStatus`, `group by status`).

### `atividade`
- API: `AtividadeApi`, `IndicadoresDeAtividades`, `AtividadeResumo`; `AtividadeFachada` em `aplicacao.consulta`.
- `ContagemDePendentes` e `AtividadeRepositorio.contarPendentes` (uma consulta com `count`/`sum case`); a lista reaproveita `listar` com a ordem da HU21.

### `financeiro`
- API: `FinanceiroApi`, `ResumoFinanceiro`, `PendenciasDeContas`, `ContaPendente`; `FinanceiroFachada` em `aplicacao.consulta`.
- `TotaisEmAberto`; `ContaReceberRepositorio`/`ContaPagarRepositorio.totaisEmAberto` e `abertasVencendoAte`; `LancamentoRepositorio.somarReceitas`/`somarDespesas`; `TotaisDeContas` no adaptador.

### Arquitetura
- `ModularidadeTest`: 13 módulos previstos (com `painel`).

---

## 5. Testes

- `ConsultarPainelCasoDeUsoTest`: período padrão no mês atual pelo fuso do escritório, período informado, período invertido sem consultar, sem a permissão não consulta o financeiro, nome do cliente nas contas.
- `PainelIT` (PostgreSQL real, RLS, 6 cenários): escritório novo zerado com o mês atual; clientes, processos e atividades (desativado, suspenso, cancelada, delegada, prazos e ordem das minhas); financeiro do período, saldos em aberto e contas vencendo, e outro período; `400`; sem `FINANCEIRO_VISUALIZAR`; outro escritório.
- `ControleDeAcessoIT`: a rota entra na tabela.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU26.
- `especificacao-da-api.md`: rota e seção "Dashboard (HU26)".
- `casos-de-teste.md`: CT142 a CT145 (e o CT25 automatizado).
- `matriz-de-permissoes.md`: o que `DASHBOARD_VISUALIZAR` mostra.
- `documento-de-requisitos.md`: nota na pendência dos prazos.
- `documento-de-arquitetura.md`, `diagramas-uml.md` (módulos) e `README.md`: módulo `painel`.
- Backend: `CLAUDE.md`, `README.md` e a skill `arquitetura-gestao-juridica`.

---

## 7. Situação (01/12/2026)
- Mergeada na `main` pelo PR #39 (`1592b87`), com CI verde; branch `feat/painel` mantida.
- `./mvnw verify` verde: 310 testes unitários/arquitetura e 273 de integração (`PainelIT` com 6).
