# Plano de Implementação – HU31, parte 2 (Parcelas)

> **Escopo:** MVP (TCC), desejável · **Status:** Implementada na branch `feat/parcelas` · **Criado em:** 03/12/2026 · **Atualizado em:** 03/12/2026

## 1. A história

> **HU31:** Contratos, categorias, centros de custo e parcelas. *(EP11, RF31, RF32, RF33, RF35, desejável)*

Segunda das três partes da HU31 (um PR por parte, decisão do autor em 02/12/2026): o parcelamento de contas (RF35). A primeira parte, categorias e centros de custo, está na `main` (PR #44). Contratos (RF31) vêm depois, com plano próprio. Os critérios de aceitação foram escritos na implementação e estão no [Backlog do Produto §3](../../02-requisitos-e-backlog/backlog-do-produto.md).

**Requisitos relacionados:** RF35, RF28, RF29, RN18, RN20, RN21, RN22, RN02, RF10 (auditoria), CT171 a CT174.

**Ponto de partida:** HU31 parte 1 na `main` (PR #44, `e24e22e`).

---

## 2. Decisões

**D1. N contas agrupadas** *(decidido pelo autor em 02/12/2026)*. O parcelamento divide um valor total em N contas comuns, cada uma com vencimento, status e pagamentos próprios; ele guarda o que foi informado (descrição, valor total, quantidade e primeiro vencimento). Assim pagamentos, atraso (RN18), quitação (RN20), dashboard e classificação funcionam sem mudança.

**D2. Receber e pagar** *(decidido pelo autor em 03/12/2026)*. O RF35 fala em contas sem distinguir: vale para contas a receber (inclusive de um honorário) e a pagar (ex.: compra parcelada).

**D3. Centavos na primeira parcela** *(decidido pelo autor em 03/12/2026)*. R$ 100,00 em 3 = 33,34 + 33,33 + 33,33. O total precisa dar ao menos R$ 0,01 por parcela.

**D4. Parcela editada e cancelada sozinha; excluído só o todo** *(decidido pelo autor em 03/12/2026)*. A parcela é editada (descrição, valor, vencimento, classificação) e cancelada pelas rotas das contas, mas não é excluída sozinha (`422` `parcela-de-parcelamento`): o parcelamento sai inteiro, se nenhuma parcela tiver pagamento, sem deixar buracos na numeração 1/N. A parcela também mantém o cliente e o honorário (mesmo código), para o parcelamento não se espalhar por clientes.

**D5. Vencimento mensal.** A parcela *n* vence `primeiroVencimento + (n − 1) meses`, calculado sempre a partir do primeiro: num mês mais curto, no último dia (31/01 → 28/02 → 31/03). Sem outras periodicidades.

**D6. De 2 a 120 parcelas.** Uma parcela seria uma conta comum; 120 cobre dez anos de mensalidades.

**D7. Descrição numerada.** Cada parcela recebe a descrição do parcelamento com `" (n/N)"` no fim; por isso a descrição do parcelamento tem até 490 caracteres (a da conta tem 500).

**D8. Honorário.** Com honorário, o valor total entra na soma das contas dele (HU23, `contas-excedem-honorario`), com o honorário travado `FOR UPDATE`, como numa conta comum.

**D9. Auditoria por parcela.** Parcelar publica um `ContaRegistradaEvent` por parcela e excluir, um `ContaExcluidaEvent` por parcela (`CONTA_*_REGISTRADA`/`_EXCLUIDA`), agora com `parcelamentoId` e `parcela` em `DadosConta`. Sem ação nova: o parcelamento não tem estado próprio que mude.

**D10. Permissões existentes.** Ler com `FINANCEIRO_VISUALIZAR`, parcelar com `FINANCEIRO_CRIAR`, excluir com `FINANCEIRO_EXCLUIR`.

**Fora do escopo:** cancelar o parcelamento inteiro de uma vez, renegociar ou reparcelar, outras periodicidades (semanal, anual), juros e multa, entrada com valor diferente, parcelar uma conta já existente e contratos (próxima parte).

---

## 3. Contrato

```
POST   /api/financeiro/contas-receber/parcelamentos     { clienteId, honorarioId?, descricao, valorTotal, parcelas, primeiroVencimento, categoriaId?, centroCustoId? }   201 | 400 | 422   FINANCEIRO_CRIAR
GET    /api/financeiro/contas-receber/parcelamentos/{id}                                                                                                                200 | 404         FINANCEIRO_VISUALIZAR
DELETE /api/financeiro/contas-receber/parcelamentos/{id}                                                                                                                204 | 404 | 422   FINANCEIRO_EXCLUIR
POST   /api/financeiro/contas-pagar/parcelamentos       { fornecedor, descricao, valorTotal, parcelas, primeiroVencimento, categoriaId?, centroCustoId? }                    201 | 400 | 422   FINANCEIRO_CRIAR
GET    /api/financeiro/contas-pagar/parcelamentos/{id}                                                                                                                  200 | 404         FINANCEIRO_VISUALIZAR
DELETE /api/financeiro/contas-pagar/parcelamentos/{id}                                                                                                                  204 | 404 | 422   FINANCEIRO_EXCLUIR
```

As contas ganham `parcelamentoId` e `parcela` na resposta e o filtro `parcelamentoId` nas listas. Detalhes em [Especificação da API](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md), seção "Parcelamentos (HU31)".

---

## 4. Código (módulo `financeiro`)

| Pacote | Classes |
|---|---|
| raiz (API) | `DadosConta` com `parcelamentoId` e `parcela` |
| `dominio.modelo` | `Parcelamento` (agregado), `Parcela` (record), `TipoParcelamento`, `ParcelaDeParcelamentoException`, `ParcelamentoNaoEncontradoException`; `Conta.tornarParcela`/`ehParcela`/`exigirForaDeParcelamento`; `ContaReceber.exigirVinculosDaParcela`; `FiltroContas.parcelamentoId` |
| `dominio.repositorio` | `ParcelamentoRepositorio`; contas com `gravarNovas`, `doParcelamento`, `doParcelamentoParaAlterar` (`FOR UPDATE`) e `excluirTodas` |
| `aplicacao.comando` | `ParcelarContaReceberComando`, `ParcelarContaPagarComando` |
| `aplicacao.casodeuso` | `ParcelamentosCasoDeUso` (parcelar e excluir); `AlterarContaReceberCasoDeUso` e `ExcluirContaCasoDeUso` com as regras da parcela |
| `aplicacao.consulta` | `ConsultarParcelamentosCasoDeUso`, `DadosDoParcelamento`; `DadosDaContaReceber`/`DadosDaContaPagar` com a parcela |
| `adaptador.entrada.web` | `ParcelamentoController`, `ParcelamentoReceberRequest`/`Response`, `ParcelamentoPagarRequest`/`Response`; filtro e campos novos nas contas |
| `adaptador.saida.persistencia` | `JpaParcelamentoRepositorio`, `SpringParcelamentoRepositorio`; consultas das parcelas nos repositórios das contas |

Banco: `V24__criar_parcelamento.sql`. Próxima migração: `V25`.

---

## 5. Testes

- `ParcelamentoTest` (7): divisão com a diferença na primeira, valor exato, vencimentos no fim do mês, validações, parcela com vínculos fixos e sem exclusão isolada, conta avulsa, só conta nova vira parcela.
- `ParcelamentosIT` (PostgreSQL real, 5 cenários, CT171 a CT174).
- `ControleDeAcessoIT`: as seis rotas novas na tabela e no teste de `404` entre escritórios.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios das parcelas.
- `documento-de-requisitos.md`: RF35.
- `especificacao-da-api.md`: rotas e seção "Parcelamentos (HU31)".
- `modelo-de-dados.md`: tabela `parcelamento`, colunas novas e `V24`.
- `diagramas-uml.md`: `Parcelamento`, `Parcela` e a ligação com a `Conta`.
- `matriz-de-permissoes.md`: parcelar e excluir parcelamentos.
- `casos-de-teste.md`: CT171 a CT174.
- `manual-do-usuario.md`: §6.2.
- Backend: `CLAUDE.md`.

---

## 7. Situação (03/12/2026)
- Implementada na branch `feat/parcelas`, a partir da `main` (`e24e22e`), ainda sem commit.
