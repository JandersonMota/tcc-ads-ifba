# Plano de Implementação – HU25 (Receitas e despesas avulsas)

> **Escopo:** MVP (TCC) · **Status:** Concluída (mergeada na `main`) · **Criado em:** 01/12/2026 · **Atualizado em:** 01/12/2026

## 1. A história

> **HU25:** Como financeiro, quero registrar receitas e despesas avulsas para manter o caixa completo. *(EP10, 3 pontos)*

**Critérios de aceitação** (escritos nesta HU, porque o backlog só tinha a história; decisões do autor em 01/12/2026, ver D1 a D3)
1. Dado que tenho `FINANCEIRO_CRIAR`, quando registro uma receita ou despesa avulsa com descrição, valor e data, então ela é gravada com o valor em duas casas decimais (RN22); data futura é recusada.
2. Dado que tenho `FINANCEIRO_EDITAR`, edito a avulsa; com `FINANCEIRO_EXCLUIR`, excluo de vez.
3. Dado que tenho `FINANCEIRO_VISUALIZAR`, vejo as listas (data mais recente primeiro, filtros por período e origem) e o detalhe, com as avulsas e as geradas por pagamento (HU24), cada uma com a origem.
4. A receita ou despesa gerada por pagamento não é editada nem excluída por essas rotas (`422`); sai pelo estorno.
5. Lançamento de outro escritório → `404` e nunca aparece na lista (RN02). Cada mudança nas avulsas fica na auditoria.

**Requisitos relacionados:** RF26, RF27, RN02, RN19, RN22, Matriz de Permissões, Especificação da API.

**Ponto de partida:** HU24 na `main` (PR #37, `3711b78`).

---

## 2. Decisões

**D1. CRUD das avulsas e lista completa** *(decidido pelo autor em 01/12/2026)*. Listar, detalhar, registrar, editar e excluir em `/api/financeiro/receitas` e `/despesas`, com as quatro permissões `FINANCEIRO_*` (a especificação previa só `GET`/`POST`). A lista traz também as geradas por pagamento, com `origem` e `pagamentoId`; elas respondem `422` `/problemas/lancamento-de-pagamento` à edição e à exclusão e saem pelo estorno do pagamento (HU24).

**D2. Sem vínculo** *(decidido pelo autor em 01/12/2026)*. Só descrição (até 500), valor e data, como no modelo de dados. Categorias e centros de custo ficam para a HU31 (desejável).

**D3. Data não futura** *(decidido pelo autor em 01/12/2026)*. A data é a do caixa, como a do pagamento; o que ainda vai acontecer é conta a receber ou a pagar (HU23). "Hoje" no fuso `America/Sao_Paulo`.

**D4. Sem migração.** As tabelas `receita` e `despesa` já vieram da `V18` (HU24) com `pagamento_id` opcional e o índice `(tenant_id, data)`. A avulsa tem `pagamento_id` nulo. A próxima migração continua a `V19`.

**D5. Modelo.** `Lancamento` (`@MappedSuperclass`) ganha o construtor da avulsa, `alterar` e `exigirAvulso`; `Receita.avulsa` e `Despesa.avulsa` ao lado de `doRecebimento`/`doPagamento`. `OrigemLancamento` (`AVULSA`/`PAGAMENTO`) vem do `pagamentoId`.

**D6. Lista.** Da data mais recente para a mais antiga, depois a registrada por último; `sort` aceita `data`, `valor`, `descricao` e `criadoEm`. Filtros `dataDe`, `dataAte` e `origem`.

**D7. Auditoria.** Entidades novas `RECEITA` e `DESPESA`, com `_REGISTRADA`, `_ALTERADA` (só os campos que mudaram) e `_EXCLUIDA`, pelos eventos `LancamentoRegistradoEvent`, `LancamentoAlteradoEvent` e `LancamentoExcluidoEvent` (com `TipoLancamento`). As geradas por pagamento já ficam na auditoria da conta.

**Fora do escopo:** categorias e centros de custo (HU31), saldo de caixa e relatórios (HU26, HU32), recorrência.

---

## 3. Contrato

```
GET    /api/financeiro/receitas?dataDe=&dataAte=&origem=&page=&size=&sort=  200 | 400               FINANCEIRO_VISUALIZAR
GET    /api/financeiro/receitas/{id}                                       200 | 404               FINANCEIRO_VISUALIZAR
POST   /api/financeiro/receitas                                            201 | 400               FINANCEIRO_CRIAR
PUT    /api/financeiro/receitas/{id}                                       200 | 400 | 404 | 422   FINANCEIRO_EDITAR
DELETE /api/financeiro/receitas/{id}                                       204 | 404 | 422         FINANCEIRO_EXCLUIR
(o mesmo em /api/financeiro/despesas)

pedido    { descricao, valor, data }
resposta  { id, descricao, valor, data, origem (AVULSA|PAGAMENTO), pagamentoId, criadoPor, criadoEm, atualizadoEm }
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `financeiro`
| Pacote | Classes |
|---|---|
| raiz (API) | `TipoLancamento`, `DadosLancamento`, `LancamentoRegistradoEvent`, `LancamentoAlteradoEvent`, `LancamentoExcluidoEvent` |
| `dominio.modelo` | `OrigemLancamento`, `FiltroLancamentos`, `LancamentoDePagamentoException`, `LancamentoNaoEncontradoException`; `Lancamento`, `Receita` e `Despesa` com a avulsa |
| `dominio.repositorio` | `LancamentoRepositorio` com buscar, listar e excluir |
| `aplicacao.comando` | `SalvarLancamentoComando` |
| `aplicacao.casodeuso` | `LancamentosAvulsosCasoDeUso` (registrar, alterar e excluir receitas e despesas) |
| `aplicacao.consulta` | `ConsultarLancamentosCasoDeUso`, `DadosDoLancamento` |
| `adaptador.entrada.web` | `ReceitaController`, `DespesaController`, `LancamentoRequest`, `LancamentoResponse`, `OrdenacaoDeLancamentos` |
| `adaptador.saida.persistencia` | `JpaLancamentoRepositorio` com filtros por `Specification`; `SpringReceitaRepositorio` e `SpringDespesaRepositorio` com `JpaSpecificationExecutor` |

### `auditoria`
- `EntidadeAuditada.RECEITA` e `DESPESA`; seis ações em `AcaoAuditoria` e três métodos no `AuditoriaListener`.

---

## 5. Testes

- `LancamentoTest`: avulsa válida, dados inválidos e data futura, edição dizendo se mudou e inválida sem efeito, gerada por pagamento recusada.
- `LancamentosAvulsosCasoDeUsoTest`: registrar e publicar, data futura sem gravar, alterar só quando muda, excluir, gerada por pagamento recusada, `404`.
- `LancamentosIT` (PostgreSQL real, RLS, 7 cenários): registrar e detalhar, `400`, editar e excluir, gerada por pagamento na lista e só saindo pelo estorno, lista e filtros, `404` entre escritórios e auditoria.
- `ControleDeAcessoIT`: as dez rotas entram na tabela e no teste de `404`.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU25.
- `casos-de-teste.md`: CT137 a CT141.
- `especificacao-da-api.md`: rotas, seção "Receitas e despesas (HU25)" e entidades da auditoria.
- `modelo-de-dados.md`: `receita` e `despesa` com as avulsas.
- `matriz-de-permissoes.md`: o que as permissões do financeiro liberam.
- `diagramas-uml.md`: `Lancamento`, `Receita` e `Despesa` como implementados.
- Backend: `CLAUDE.md`.

---

## 7. Situação (01/12/2026)
- Mergeada na `main` pelo PR #38 (`72740a6`), com CI verde; branch `feat/receitas-despesas` mantida.
- `./mvnw verify` verde: 305 testes unitários/arquitetura e 267 de integração (`LancamentosIT` com 7).
