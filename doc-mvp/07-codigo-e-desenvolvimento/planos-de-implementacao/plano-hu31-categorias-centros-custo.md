# Plano de Implementação – HU31, parte 1 (Categorias e centros de custo)

> **Escopo:** MVP (TCC), desejável · **Status:** Implementada na branch `feat/categorias-centros-custo` · **Criado em:** 02/12/2026 · **Atualizado em:** 02/12/2026

## 1. A história

> **HU31:** Contratos, categorias, centros de custo e parcelas. *(EP11, RF31, RF32, RF33, RF35, desejável)*

O backlog só tinha o título, que junta quatro coisas. O autor decidiu entregar **um PR por parte**: esta é a primeira, com categorias e centros de custo (RF32, RF33). Parcelas (RF35) e contratos (RF31) vêm depois, com planos próprios. Os critérios de aceitação foram escritos na implementação e estão no [Backlog do Produto §3](../../02-requisitos-e-backlog/backlog-do-produto.md).

**Requisitos relacionados:** RF32, RF33, RN19, RN21, RN02, RF10 (auditoria), CT167 a CT170, Glossário (categoria, centro de custo).

**Ponto de partida:** HU30 na `main` (PR #43, `3e04d91`).

---

## 2. Decisões

**D1. Um PR por parte** *(decidido pelo autor em 02/12/2026)*. Categorias e centros de custo agora; parcelas e contratos em seguida.

**D2. Onde entra a classificação** *(decidido pelo autor em 02/12/2026)*. Categoria e centro de custo opcionais nas contas a receber e a pagar e nas receitas e despesas avulsas. A receita ou despesa gerada por um pagamento herda a classificação da conta e a acompanha quando ela muda (atualização em lote pelo `pagamento_id`). Prepara os relatórios por categoria da HU32.

**D3. Categoria tipada.** A categoria é de `RECEITA` ou de `DESPESA` e o tipo não muda depois de criada (os registros já classificados ficariam com uma categoria do outro tipo). Conta a receber e receita só aceitam categoria de receita; conta a pagar e despesa, de despesa (`422` `categoria-nao-vinculavel`). Nome único por tipo, sem diferenciar maiúsculas (`409`). O centro de custo não tem tipo.

**D4. Classificar a conta em qualquer status.** A edição da conta continua só para aberta ou atrasada (RN21), mas trocar a classificação não muda valores: `PUT /{id}/classificacao` vale também para a conta paga ou cancelada, para os relatórios poderem ser corrigidos. Os lançamentos gerados acompanham.

**D5. Exclusão só sem uso.** Categoria ou centro de custo que classifica alguma conta, receita ou despesa não sai (`422` `categoria-em-uso`/`centro-custo-em-uso`); renomear é livre. A exclusão trava o registro `FOR UPDATE`; quem passa a usá-lo o trava `FOR SHARE` (`ConferenciaDaClassificacao`). Chave estrangeira sem cascata no banco, como segunda barreira.

**D6. Permissões existentes.** Sem permissão nova: ler com `FINANCEIRO_VISUALIZAR`, criar com `FINANCEIRO_CRIAR`, renomear e classificar com `FINANCEIRO_EDITAR`, excluir com `FINANCEIRO_EXCLUIR` (como os demais cadastros do financeiro).

**D7. Conferência só do que mudou.** Como cliente e honorário (HU23), a categoria e o centro de custo que o registro já tinha não são conferidos de novo.

**Fora do escopo:** categorias padrão criadas com o escritório, subcategorias, desativar em vez de excluir, rateio entre centros de custo, classificar honorários, parcelas e contratos (próximas partes).

---

## 3. Contrato

```
GET    /api/financeiro/categorias?tipo=                      200                         FINANCEIRO_VISUALIZAR
GET    /api/financeiro/categorias/{id}                       200 | 404                   FINANCEIRO_VISUALIZAR
POST   /api/financeiro/categorias       { nome, tipo }       201 | 400 | 409             FINANCEIRO_CRIAR
PUT    /api/financeiro/categorias/{id}  { nome }             200 | 400 | 404 | 409       FINANCEIRO_EDITAR
DELETE /api/financeiro/categorias/{id}                       204 | 404 | 422             FINANCEIRO_EXCLUIR
(o mesmo em /api/financeiro/centros-custo, sem tipo)
PUT    /api/financeiro/contas-receber/{id}/classificacao  { categoriaId, centroCustoId }   200 | 404 | 422   FINANCEIRO_EDITAR
PUT    /api/financeiro/contas-pagar/{id}/classificacao    { categoriaId, centroCustoId }   200 | 404 | 422   FINANCEIRO_EDITAR
```

Contas e lançamentos avulsos: `categoriaId` e `centroCustoId` opcionais no corpo e na resposta; listas com os filtros `categoriaId` e `centroCustoId`. Detalhes em [Especificação da API](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md), seção "Categorias e centros de custo (HU31)".

---

## 4. Código (módulo `financeiro`)

| Pacote | Classes |
|---|---|
| raiz (API) | `CategoriaCriadaEvent`, `CategoriaRenomeadaEvent`, `CategoriaExcluidaEvent`, `CentroCustoCriadoEvent`, `CentroCustoRenomeadoEvent`, `CentroCustoExcluidoEvent`; `DadosConta` e `DadosLancamento` com `categoriaId` e `centroCustoId` |
| `dominio.modelo` | `Categoria`, `CentroCusto`, `TipoCategoria`, `Classificacao` (value object), `Nomes`; `Conta.classificar` e `Lancamento.classificar`; exceções `CategoriaNaoEncontrada`, `CentroCustoNaoEncontrado`, `NomeDeCategoriaJaUsado`, `NomeDeCentroCustoJaUsado`, `ClassificacaoEmUso`; filtros com a classificação |
| `dominio.repositorio` | `ClassificacaoRepositorio`; `LancamentoRepositorio.classificarReceitasDosPagamentos`/`classificarDespesasDosPagamentos` |
| `aplicacao.casodeuso` | `CategoriasCasoDeUso`, `CentrosCustoCasoDeUso`, `ClassificarContaCasoDeUso`, `ConferenciaDaClassificacao`, `CategoriaNaoVinculavelException`, `CentroCustoNaoVinculavelException`; registrar e alterar contas e avulsas com a classificação |
| `aplicacao.consulta` | `ConsultarClassificacoesCasoDeUso`, `DadosDaCategoria`, `DadosDoCentroCusto` |
| `adaptador.entrada.web` | `CategoriaController`, `CentroCustoController`, `ClassificacaoRequest`; filtros e campos novos nos controllers de contas e lançamentos |
| `adaptador.saida.persistencia` | `JpaClassificacaoRepositorio`, `SpringCategoriaRepositorio`, `SpringCentroCustoRepositorio` |

Auditoria: entidades `CATEGORIA` e `CENTRO_CUSTO`; ações `CATEGORIA_CRIADA`/`_RENOMEADA`/`_EXCLUIDA` e `CENTRO_CUSTO_CRIADO`/`_RENOMEADO`/`_EXCLUIDO`.

Banco: `V23__criar_categoria_centro_custo.sql`. Próxima migração: `V24`.

---

## 5. Testes

- `ClassificacaoTest`: nome e tipo; conta classificada em qualquer status; gerado herda; avulso classificado.
- `ConferenciaDaClassificacaoTest`: tipo errado, inexistente, centro inexistente, o que já estava não é conferido.
- `ClassificacoesIT` (PostgreSQL real, 7 cenários, CT167 a CT170).
- `ControleDeAcessoIT`: as rotas novas na tabela e no teste de `404` entre escritórios.
- Construtores atualizados em `ContaCasosDeUsoTest` e `LancamentosAvulsosCasoDeUsoTest`.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: HU31 em andamento e critérios desta parte.
- `documento-de-requisitos.md`: RF32 e RF33.
- `especificacao-da-api.md`: rotas e seção "Categorias e centros de custo (HU31)".
- `modelo-de-dados.md`: tabelas, colunas novas e `V23` (a ordem das migrações ganhou também as `V19` a `V22`, que faltavam).
- `diagramas-uml.md`: `Categoria`, `CentroCusto`, `Classificacao`.
- `matriz-de-permissoes.md`: o que cada permissão do financeiro cobre.
- `casos-de-teste.md`: CT167 a CT170.
- `manual-do-usuario.md`: §6.1.
- Backend: `CLAUDE.md`.

---

## 7. Situação (02/12/2026)
- Implementada na branch `feat/categorias-centros-custo`, a partir da `main` (`3e04d91`), ainda sem commit.
