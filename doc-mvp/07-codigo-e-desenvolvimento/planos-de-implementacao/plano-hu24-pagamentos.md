# Plano de Implementação – HU24 (Pagamentos das contas)

> **Escopo:** MVP (TCC) · **Status:** Concluída (PR #37) · **Criado em:** 01/12/2026 · **Atualizado em:** 01/12/2026

## 1. A história

> **HU24:** Como financeiro, quero registrar o pagamento de uma conta para dar baixa e gerar a receita/despesa. *(EP10, 5 pontos)*

**Critérios de aceitação** (os três do backlog, completados nesta HU; decisões do autor em 01/12/2026, ver D1 a D3)
1. Dado que tenho `FINANCEIRO_PAGAMENTO_REGISTRAR`, quando registro um pagamento (data não futura, valor, forma) numa conta aberta ou atrasada, então ele é gravado; pode ser parcial.
2. Pagamento que excede o saldo → erro (`422`, RN20).
3. Pagamento que quita o saldo → conta passa a `PAGA` (RN20). Conta paga ou cancelada não recebe pagamento (`422`, RN21).
4. O recebimento de uma conta a receber gera uma receita; o pagamento de uma conta a pagar, uma despesa (RN19).
5. Pagamento registrado por engano é estornado: sai com a receita ou a despesa dele, e a conta paga volta a `ABERTA`.
6. Conta com pagamento não é cancelada nem excluída, e o valor dela não fica abaixo do pago (`422`).
7. Conta vencida e não paga aparece como `ATRASADA` (já na HU23).
8. Com `FINANCEIRO_VISUALIZAR`, vejo os pagamentos da conta e, na conta, o valor pago e o saldo. Pagamento de outra conta ou escritório → `404`. Pagamentos e estornos ficam na auditoria da conta.

**Requisitos relacionados:** RF26, RF27, RF30, RN02, RN19, RN20, RN21, RN22, Matriz de Permissões, Especificação da API, diagrama de sequência 6.4.

**Ponto de partida:** HU23 na `main` (PR #36, `f6d5504`).

---

## 2. Decisões

**D1. Receita e despesa já nesta HU** *(decidido pelo autor em 01/12/2026)*. As tabelas `receita` e `despesa` nascem aqui: o recebimento grava uma receita e o pagamento de conta a pagar, uma despesa, na mesma transação (RN19), com a descrição da conta e a data e o valor do pagamento. A HU25 só acrescenta as avulsas (sem pagamento) e as rotas delas.

**D2. Estorno** *(decidido pelo autor em 01/12/2026)*. `DELETE …/pagamentos/{pagamentoId}` com `FINANCEIRO_PAGAMENTO_REGISTRAR` desfaz o pagamento. A receita ou a despesa sai junto (`ON DELETE CASCADE` no `pagamento_id`), a conta paga volta a `ABERTA` e a auditoria guarda o que o pagamento tinha.

**D3. Conta com pagamento travada** *(decidido pelo autor em 01/12/2026)*. Não é cancelada nem excluída, e o valor não fica abaixo do pago (`422` `/problemas/conta-com-pagamentos`; estorne antes). Descrição e vencimento continuam editáveis enquanto ela não estiver `PAGA` (RN21). Baixar o valor até exatamente o pago quita a conta (RN20).

**D4. Pagamento no agregado da conta.** `Pagamento` é entidade do agregado `Conta`: nasce e sai por `Conta.registrarPagamento` e `estornarPagamento`, que garantem a RN20 e a RN21. Uma tabela só, `pagamento`, com `conta_receber_id` ou `conta_pagar_id` (exatamente um, chaves estrangeiras), mapeada por `@OneToMany` em cada subclasse; o tipo vem da coluna preenchida, por isso o `TipoPagamento` do diagrama saiu. As listas de contas carregam os pagamentos em lote (`@BatchSize`).

**D5. Regras do pagamento.** Data obrigatória e não futura (fuso `America/Sao_Paulo`); valor maior que zero, até o saldo; forma `PIX`, `BOLETO`, `CARTAO`, `DINHEIRO` ou `TRANSFERENCIA`. Registrar e estornar travam a conta (`FOR UPDATE`), para dois pagamentos simultâneos não passarem do saldo.

**D6. Persistência da conta.** Conta já carregada na transação é gravada com `flush`, não com `merge`: o merge copiaria o pagamento novo, e o caso de uso ficaria com o objeto sem ID (achado nos testes de integração).

**D7. Auditoria na conta.** Como as movimentações ficam no processo, os pagamentos ficam na entidade da conta: `RECEBIMENTO_REGISTRADO`/`RECEBIMENTO_ESTORNADO` (`CONTA_RECEBER`) e `PAGAMENTO_REGISTRADO`/`PAGAMENTO_ESTORNADO` (`CONTA_PAGAR`), com o pagamento e o status da conta depois dele. Nomes curtos por causa da coluna `acao` (30 caracteres).

**Fora do escopo:** receitas e despesas avulsas e as rotas delas (HU25), dashboard (HU26), juros e multa, pagamento em lote.

---

## 3. Contrato

```
GET    /api/financeiro/contas-receber/{id}/pagamentos                 200 | 404               FINANCEIRO_VISUALIZAR
POST   /api/financeiro/contas-receber/{id}/pagamentos                 201 | 400 | 404 | 422   FINANCEIRO_PAGAMENTO_REGISTRAR
DELETE /api/financeiro/contas-receber/{id}/pagamentos/{pagamentoId}   204 | 404               FINANCEIRO_PAGAMENTO_REGISTRAR
(o mesmo em /api/financeiro/contas-pagar/{id}/pagamentos)

pedido    { data, valor, forma }
resposta  { id, contaId, data, valor, forma, criadoPor, criadoEm }
conta     + { valorPago, saldo }

POST /{id}/cancelar e DELETE /{id} da conta com pagamento → 422 /problemas/conta-com-pagamentos
PUT  /{id} com valor abaixo do pago                        → 422 /problemas/conta-com-pagamentos
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `financeiro`
| Pacote | Classes |
|---|---|
| raiz (API) | `DadosPagamento`, `PagamentoRegistradoEvent`, `PagamentoEstornadoEvent` |
| `dominio.modelo` | `Pagamento`, `FormaPagamento`, `Lancamento`, `Receita`, `Despesa`, `ContaNaoPermitePagamentoException`, `PagamentoAcimaDoSaldoException`, `ContaComPagamentosException`, `PagamentoNaoEncontradoException`; `Conta` ganha `registrarPagamento`, `estornarPagamento`, `valorPago`, `saldo` e as travas; `ContaReceber` e `ContaPagar` mapeiam os pagamentos |
| `dominio.repositorio` | `LancamentoRepositorio` |
| `aplicacao.comando` | `RegistrarPagamentoComando` |
| `aplicacao.casodeuso` | `RegistrarPagamentoCasoDeUso`, `EstornarPagamentoCasoDeUso`; `ExcluirContaCasoDeUso` recusa conta com pagamento |
| `aplicacao.consulta` | `DadosDoPagamento`; `ConsultarContasCasoDeUso.pagamentosReceber`/`pagamentosPagar`; `DadosDaConta*` com `valorPago` e `saldo` |
| `adaptador.entrada.web` | `PagamentoController`, `PagamentoRequest`, `PagamentoResponse`; respostas das contas com `valorPago` e `saldo` |
| `adaptador.saida.persistencia` | `JpaLancamentoRepositorio`, `SpringReceitaRepositorio`, `SpringDespesaRepositorio`; `JpaConta*Repositorio.gravar` faz `flush` na conta carregada |

### `auditoria`
- `RECEBIMENTO_REGISTRADO`, `RECEBIMENTO_ESTORNADO`, `PAGAMENTO_REGISTRADO` e `PAGAMENTO_ESTORNADO` em `AcaoAuditoria` e dois métodos no `AuditoriaListener`.

### Banco
- `V18__criar_pagamentos.sql`: tabelas `pagamento`, `receita` e `despesa` com `tenant_id`, chaves estrangeiras, `CHECK` (uma conta só, valor, forma, descrição), índices e RLS. A próxima migração passa a ser a `V19`.

---

## 5. Testes

- `PagamentoDaContaTest`: parcial e total (PAGA), acima do saldo, dados inválidos e data futura, paga ou cancelada sem pagamento, travas da conta com pagamento, baixar o valor até o pago quita, estorno.
- `PagamentoCasosDeUsoTest`: receita e despesa geradas com o pagamento, eventos, recusa sem gravar, estorno, exclusão e cancelamento recusados.
- `PagamentosIT` (PostgreSQL real, RLS, 8 cenários): parcial e total com `valorPago`/`saldo` e a lista de pagamentos, receita e despesa no banco, `400` e `422`, paga ou cancelada, conta com pagamento travada, estorno (receita removida), `404` entre contas e escritórios e auditoria.
- `ControleDeAcessoIT`: as seis rotas entram na tabela e no teste de `404`; `RlsTodaTabelaNegocioIT`: `pagamento`, `receita` e `despesa` entram na lista conhecida.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU24 completados.
- `casos-de-teste.md`: CT132 a CT136 e a automação dos CT38 a CT40 e CT42.
- `especificacao-da-api.md`: rotas, seção "Pagamentos das contas (HU24)", `valorPago`/`saldo` nas contas e o `422` novo.
- `modelo-de-dados.md`: `pagamento`, `receita` e `despesa` como implementadas e a `V18`.
- `regras-de-negocio.md`: RN19, RN20 e RN21 implementadas.
- `matriz-de-permissoes.md`: o que `FINANCEIRO_PAGAMENTO_REGISTRAR` libera.
- `diagramas-uml.md`: `Conta` e `Pagamento` como implementados (sem `TipoPagamento`) e o diagrama de sequência 6.4 com os nomes do código.
- Backend: `CLAUDE.md`.

---

## 7. Situação (01/12/2026)
- Mergeada na `main` pelo PR #37 (commit `963a2c1`, merge `3711b78`), com CI verde; a branch `feat/pagamentos` foi mantida.
- Testes verdes: 295 unitários/arquitetura e 260 de integração (`PagamentosIT` com 8).
