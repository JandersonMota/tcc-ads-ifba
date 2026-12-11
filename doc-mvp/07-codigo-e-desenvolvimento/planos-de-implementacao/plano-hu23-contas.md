# Plano de Implementação – HU23 (Contas a receber e a pagar)

> **Escopo:** MVP (TCC) · **Status:** Concluída (PR #36) · **Criado em:** 01/12/2026 · **Atualizado em:** 01/12/2026

## 1. A história

> **HU23:** Como financeiro, quero cadastrar contas a receber e a pagar com vencimento para controlar o fluxo financeiro. *(EP10, 5 pontos)*

**Critérios de aceitação** (escritos nesta HU, porque o backlog só tinha a história; decisões do autor em 01/12/2026, ver D1 a D4)
1. Dado que tenho `FINANCEIRO_CRIAR`, quando registro uma conta a receber (cliente, descrição, valor, vencimento e, se quiser, um honorário) ou a pagar (fornecedor, descrição, valor, vencimento), então ela é gravada `ABERTA`, com o valor em duas casas decimais (RN22).
2. O cliente da conta a receber é ativo; o honorário, se informado, existe no escritório e é do mesmo cliente (`422` em cada caso).
3. As contas não canceladas de um honorário somam no máximo o valor total dele (`422`).
4. Conta aberta com o vencimento passado aparece como `ATRASADA` (RN18).
5. Dado que tenho `FINANCEIRO_EDITAR`, edito a conta aberta ou atrasada e a cancelo; paga ou cancelada não é editada (`422`, RN21).
6. Dado que tenho `FINANCEIRO_EXCLUIR`, excluo a conta de vez. Dado que tenho `FINANCEIRO_VISUALIZAR`, vejo as listas (vencimento mais próximo primeiro, filtros por status, período e vínculo) e o detalhe.
7. Honorário com conta não é excluído nem muda de cliente, e o valor dele não fica abaixo da soma das contas; cliente com conta a receber não é excluído (`422`).
8. Conta de outro escritório → `404` e nunca aparece na lista (RN02). Cada mudança fica na auditoria.

**Requisitos relacionados:** RF28, RF29, RN02, RN18, RN21, RN22, Matriz de Permissões, Especificação da API, diagrama de estados da conta.

**Ponto de partida:** HU22 na `main` (PR #35, `c0fc865`).

---

## 2. Decisões

**D1. CRUD com cancelar** *(decidido pelo autor em 01/12/2026)*. Listar, detalhar, registrar, editar, cancelar (`POST /{id}/cancelar`, como no diagrama de estados) e excluir, nas duas contas, com as quatro permissões `FINANCEIRO_*`. Cancelar usa `FINANCEIRO_EDITAR`. A exclusão vale em qualquer status, porque ainda não há pagamentos; a HU24 passa a recusar conta com pagamento.

**D2. Conta a receber: cliente obrigatório, honorário opcional** *(decidido pelo autor em 01/12/2026)*. Sem honorário, é uma cobrança avulsa. Com honorário, ele é do mesmo cliente (`422` `/problemas/honorario-de-outro-cliente`); honorário inexistente ou de outro escritório → `422` `/problemas/honorario-nao-vinculavel`. O cliente só é conferido quando muda (quem já estava continua, mesmo desativado), como nas HU18 e HU22. A conta a pagar tem só o fornecedor em texto livre, como no modelo de dados.

**D3. Soma limitada ao honorário** *(decidido pelo autor em 01/12/2026)*. As contas não canceladas de um honorário somam no máximo o valor total dele (`422` `/problemas/contas-excedem-honorario`, com o quanto ainda cabe no `detail`). A conferência trava o honorário (`FOR UPDATE`), para duas contas simultâneas não passarem juntas. Do lado do honorário, o valor não fica abaixo da soma (`422` `/problemas/honorario-abaixo-das-contas`), com a mesma trava.

**D4. Exclusão bloqueada** *(decidido pelo autor em 01/12/2026)*. Honorário com conta, mesmo cancelada, não é excluído nem muda de cliente (`422` `/problemas/honorario-com-contas`). Cliente com conta a receber não é excluído (`422` `/problemas/cliente-com-contas`), pela porta `VinculosFinanceirosDoCliente`, que ganhou `possuiContasAReceber`.

**D5. ATRASADA calculada.** O banco guarda `ABERTA`, `PAGA` e `CANCELADA`; `ATRASADA` é a aberta com vencimento antes de hoje (fuso `America/Sao_Paulo`), calculada na leitura e no filtro (RN18). Assim não há rotina noturna nem conta "atrasada" que já não está. O filtro `status=ABERTA` traz só as abertas em dia.

**D6. Modelo.** `Conta` (`@MappedSuperclass`) com descrição (até 500), valor (`Dinheiro`, `NUMERIC(15,2)`), vencimento (`DATE`) e status; `ContaReceber` (`conta_receber`) e `ContaPagar` (`conta_pagar`, fornecedor até 200) em tabelas distintas, como o diagrama de classes previa. O honorário, do próprio módulo, tem chave estrangeira sem cascata; o cliente, de outro módulo, não. Edição e cancelamento travam a conta (`FOR UPDATE`).

**D7. Eventos e auditoria.** Eventos `ContaRegistradaEvent`, `ContaAlteradaEvent`, `ContaCanceladaEvent` e `ContaExcluidaEvent`, com `TipoConta` (`RECEBER`/`PAGAR`) e `DadosConta`. Na auditoria, entidades `CONTA_RECEBER` e `CONTA_PAGAR`, com as ações `_REGISTRADA`, `_ALTERADA` (só os campos que mudaram), `_CANCELADA` (status de `ABERTA` para `CANCELADA`) e `_EXCLUIDA`.

**D8. Lista.** Do vencimento mais próximo para o mais distante, depois a registrada antes; `sort` aceita `vencimento`, `valor`, `descricao` e `criadoEm`. Filtros: `status` (um ou mais), `vencimentoDe`/`vencimentoAte`; a receber, `clienteId` e `honorarioId`; a pagar, `busca` no fornecedor e na descrição. Sem `status`, todas.

**Fora do escopo:** pagamentos e baixa (HU24, RN19, RN20), receitas e despesas avulsas (HU25), dashboard (HU26), geração automática de parcelas a partir do honorário e pagamento parcial.

---

## 3. Contrato

```
GET    /api/financeiro/contas-receber?status=&vencimentoDe=&vencimentoAte=&clienteId=&honorarioId=  200 | 400   FINANCEIRO_VISUALIZAR
GET    /api/financeiro/contas-receber/{id}                    200 | 404               FINANCEIRO_VISUALIZAR
POST   /api/financeiro/contas-receber                         201 | 400 | 422         FINANCEIRO_CRIAR
PUT    /api/financeiro/contas-receber/{id}                    200 | 400 | 404 | 422   FINANCEIRO_EDITAR
POST   /api/financeiro/contas-receber/{id}/cancelar           200 | 404 | 422         FINANCEIRO_EDITAR
DELETE /api/financeiro/contas-receber/{id}                    204 | 404               FINANCEIRO_EXCLUIR
(o mesmo em /api/financeiro/contas-pagar, com busca= no lugar de clienteId/honorarioId)

a receber  { clienteId, honorarioId?, descricao, valor, vencimento }
a pagar    { fornecedor, descricao, valor, vencimento }
resposta   { id, ..., valor, vencimento, status (ABERTA|ATRASADA|PAGA|CANCELADA), criadoPor, criadoEm, atualizadoEm }

DELETE /api/financeiro/honorarios/{id}  → 422 /problemas/honorario-com-contas
PUT    /api/financeiro/honorarios/{id}  → 422 /problemas/honorario-com-contas | /problemas/honorario-abaixo-das-contas
DELETE /api/clientes/{id}               → 422 /problemas/cliente-com-contas
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `financeiro`
| Pacote | Classes |
|---|---|
| raiz (API) | `TipoConta`, `DadosConta`, `ContaRegistradaEvent`, `ContaAlteradaEvent`, `ContaCanceladaEvent`, `ContaExcluidaEvent` |
| `dominio.modelo` | `Conta`, `ContaReceber`, `ContaPagar`, `StatusConta`, `FiltroContas`, `ContaNaoEditavelException`, `ContaNaoEncontradaException`; `Dinheiro` ganha `subtrair` e `maiorQue` |
| `dominio.repositorio` | `ContaReceberRepositorio`, `ContaPagarRepositorio`; `HonorarioRepositorio.buscarParaAlterar` |
| `aplicacao.comando` | `SalvarContaReceberComando`, `SalvarContaPagarComando` |
| `aplicacao.casodeuso` | `RegistrarContaReceberCasoDeUso`, `AlterarContaReceberCasoDeUso`, `RegistrarContaPagarCasoDeUso`, `AlterarContaPagarCasoDeUso`, `CancelarContaCasoDeUso`, `ExcluirContaCasoDeUso`, `ConferenciaDaContaReceber`, `HonorarioNaoVinculavelException`, `HonorarioDeOutroClienteException`, `ContasExcedemHonorarioException`, `HonorarioComContasException`, `HonorarioAbaixoDasContasException`; `AlterarHonorarioCasoDeUso` e `ExcluirHonorarioCasoDeUso` conferem as contas |
| `aplicacao.consulta` | `ConsultarContasCasoDeUso`, `DadosDaContaReceber`, `DadosDaContaPagar` |
| `adaptador.entrada.web` | `ContaReceberController`, `ContaPagarController`, `ContaReceberRequest`, `ContaPagarRequest`, `ContaReceberResponse`, `ContaPagarResponse`, `OrdenacaoDeContas` |
| `adaptador.saida.persistencia` | `JpaContaReceberRepositorio`, `JpaContaPagarRepositorio`, `SpringContaReceberRepositorio`, `SpringContaPagarRepositorio`, `CondicoesDeConta`; `JpaVinculosFinanceirosDoCliente` consulta as contas |

### `cliente`
- `VinculosFinanceirosDoCliente.possuiContasAReceber`; `GestaoClientesServico.excluir` a consulta depois dos honorários (`ClienteComContasException`).

### `auditoria`
- `EntidadeAuditada.CONTA_RECEBER` e `CONTA_PAGAR`; oito ações em `AcaoAuditoria` e quatro métodos no `AuditoriaListener`.

### Banco
- `V17__criar_contas.sql`: tabelas `conta_receber` e `conta_pagar` com `tenant_id`, `CHECK` do status, do valor e dos textos, índices por vencimento (e por cliente e honorário nas contas a receber), chave estrangeira para `honorario` e RLS nas duas. A próxima migração passa a ser a `V18`.

---

## 5. Testes

- `ContaTest`: dados válidos e inválidos das duas contas, `ATRASADA` pelo vencimento, edição dizendo se mudou, edição inválida sem efeito, cancelada não editada e "hoje" no fuso do escritório.
- `ContaCasosDeUsoTest`: conta avulsa, cliente recusado, honorário de outro escritório e de outro cliente, soma até o valor total (inclusive na edição, sem contar a própria conta), edição sem mudança, cancelar duas vezes, ciclo da conta a pagar e `404`.
- `HonorarioCasosDeUsoTest`: honorário com contas não sai, não muda de cliente e não fica abaixo da soma.
- `GestaoClientesServicoTest`: cliente com conta a receber não é excluído.
- `ContasIT` (PostgreSQL real, RLS, 10 cenários): registrar e detalhar com o status como o usuário vê, `400`, `422` dos vínculos, soma do honorário, regras do honorário com contas, cancelar e não editar, lista e filtros, cliente com conta, `404` entre escritórios e auditoria.
- `ControleDeAcessoIT`: as doze rotas entram na tabela e no teste de `404`; `RlsTodaTabelaNegocioIT`: `conta_receber` e `conta_pagar` entram na lista conhecida.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU23.
- `casos-de-teste.md`: CT125 a CT131.
- `especificacao-da-api.md`: rotas, seção "Contas a receber e a pagar (HU23)", regras novas do honorário e entidades da auditoria.
- `modelo-de-dados.md`: tabelas `conta_receber` e `conta_pagar` como implementadas e a ordem das migrações.
- `regras-de-negocio.md`: RN18 e RN21 marcadas como implementadas (RN21 só na edição).
- `matriz-de-permissoes.md`: o que as permissões do financeiro liberam.
- `diagramas-uml.md`: `Conta` como implementada e a porta do cliente com `possuiContasAReceber`.
- Backend: `CLAUDE.md`.

---

## 7. Situação (01/12/2026)
- Mergeada na `main` pelo PR #36 (commit `d54b97e`, merge `f6d5504`), com CI verde; a branch `feat/contas` foi mantida.
- Testes verdes: 285 unitários/arquitetura e 252 de integração (`ContasIT` com 10).
