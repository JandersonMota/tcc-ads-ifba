# Plano de Implementação – HU32 (Relatórios financeiros básicos)

> **Escopo:** MVP (TCC), desejável · **Status:** Concluída (PR #47, `def1a3a`) · **Criado em:** 03/12/2026 · **Atualizado em:** 03/12/2026

## 1. A história

> **HU32:** Relatórios financeiros básicos. *(EP11, RF34, desejável)*

O backlog só tinha o título e o RF34 ("fluxo de caixa, receitas e despesas por período"). Os critérios foram escritos na implementação, com as decisões do autor abaixo.

**Requisitos relacionados:** RF34, RF32 e RF33 (classificação), RN19 (lançamentos dos pagamentos), RN02, RF08, CT180 a CT184.

**Ponto de partida:** HU31 concluída na `main` (PR #46, `a677d66`).

---

## 2. Decisões

**D1. Realizado e previsto** *(decidido pelo autor em 03/12/2026)*. Três relatórios: o fluxo de caixa com o realizado (receitas e despesas, avulsas e geradas por pagamento) e o previsto (o que falta receber e pagar das contas abertas, pelo vencimento), e as receitas e despesas realizadas por categoria e por centro de custo.

**D2. Saldos do fluxo.** O saldo acumulado parte do saldo de antes do período (receitas menos despesas anteriores): sem conta bancária no MVP, é o caixa que o sistema conhece. O saldo projetado soma ao acumulado o previsto até a linha, inclusive o que ficou em aberto de contas vencidas antes do período. A conta parcialmente paga entra no previsto pelo saldo; paga e cancelada, não.

**D3. Por dia ou por mês** *(decidido pelo autor em 03/12/2026)*. `agrupamento=DIA|MES` (padrão `MES`), com todas as linhas do período, inclusive as sem movimento. Limites para a resposta não crescer sem controle: 366 dias por dia, 60 meses por mês (`400` acima). Período padrão: o ano atual por mês, o mês atual por dia e nos relatórios por classificação (fuso `America/Sao_Paulo`).

**D4. JSON e CSV** *(decidido pelo autor em 03/12/2026)*. JSON para as telas; CSV com `formato=csv` ou `Accept: text/csv`, como anexo, para planilha em português: UTF-8 com BOM, `;`, vírgula decimal, datas `dd/MM/aaaa`, CRLF (RFC 4180), com proteção contra injeção de fórmula (OWASP: apóstrofo antes de `= + - @`). PDF fica para o frontend (impressão).

**D5. Permissão existente** *(decidido pelo autor em 03/12/2026)*. `FINANCEIRO_VISUALIZAR`: quem vê os lançamentos e as contas vê os relatórios.

**D6. Agregação no banco.** As somas saem por `group by` (por dia, por vencimento, por categoria e por centro de custo) nas tabelas do próprio `financeiro`, filtradas pelo tenant (`@TenantId` e RLS); a montagem das linhas é feita em memória, sobre no máximo 366 dias. Sem migração e sem auditoria (só leitura).

**Fora do escopo:** PDF, gráficos, DRE e regime de competência, saldo bancário e conciliação, comparação entre períodos, relatórios por cliente ou processo, agendamento e envio por e-mail.

---

## 3. Contrato da API

```
GET /api/financeiro/relatorios/fluxo-de-caixa?dataDe=&dataAte=&agrupamento=&formato=   200 | 400   FINANCEIRO_VISUALIZAR
GET /api/financeiro/relatorios/por-categoria?dataDe=&dataAte=&formato=                   200 | 400   FINANCEIRO_VISUALIZAR
GET /api/financeiro/relatorios/por-centro-custo?dataDe=&dataAte=&formato=                200 | 400   FINANCEIRO_VISUALIZAR
```

Detalhes em [Especificação da API](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md), seção "Relatórios financeiros (HU32)".

---

## 4. Código

| Pacote | Classes |
|---|---|
| `financeiro.aplicacao.consulta` | `ConsultarRelatoriosCasoDeUso`, `FluxoDeCaixa`, `AgrupamentoDoFluxo`, `RelatorioPorCategoria`, `RelatorioPorCentroCusto` |
| `financeiro.dominio.repositorio` | `LancamentoRepositorio` (somas antes do período, por dia, por categoria e por centro de custo); `ContaReceberRepositorio` e `ContaPagarRepositorio` (`emAbertoPorVencimento`, `emAbertoAntesDe`) |
| `financeiro.adaptador.saida.persistencia` | consultas nos `Spring*Repositorio`, `Somas` |
| `financeiro.adaptador.entrada.web` | `RelatorioController`, `FluxoDeCaixaResponse`, `RelatorioPorCategoriaResponse`, `RelatorioPorCentroCustoResponse`, `RelatoriosCsv` |

Sem migração: a próxima continua `V26`.

---

## 5. Testes

- `FluxoDeCaixaTest` (5): linhas por mês com as pontas parciais, saldos acumulado e projetado, por dia com os dias sem movimento, limites, percentuais e ordem por categoria, junção por centro de custo.
- `RelatoriosCsvTest` (3): escape, injeção de fórmula, BOM, `;`, vírgula decimal, totais.
- `RelatoriosIT` (PostgreSQL real, CT180 a CT184).
- `ControleDeAcessoIT`: as três rotas novas.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios da HU32.
- `documento-de-requisitos.md`: RF34.
- `especificacao-da-api.md`: rotas e seção "Relatórios financeiros (HU32)".
- `matriz-de-permissoes.md`: relatórios em `FINANCEIRO_VISUALIZAR`.
- `casos-de-teste.md`: CT180 a CT184.
- `manual-do-usuario.md`: §6.4 Relatórios.
- Backend: `CLAUDE.md`.

---

## 7. Situação (03/12/2026)
- Implementada na branch `feat/relatorios-financeiros`, a partir da `main` (`a677d66`): commit `6da2e9f`, mergeada na `main` pelo PR #47 (`def1a3a`) com CI verde. HU32 concluída.
