# Plano de Implementação – HU31, parte 3 (Contratos)

> **Escopo:** MVP (TCC), desejável · **Status:** Concluída (PR #46, `a677d66`) · **Criado em:** 03/12/2026 · **Atualizado em:** 03/12/2026

## 1. A história

> **HU31:** Contratos, categorias, centros de custo e parcelas. *(EP11, RF31, RF32, RF33, RF35, desejável)*

Terceira e última parte da HU31 (um PR por parte, decisão do autor em 02/12/2026): os contratos com clientes (RF31). As partes anteriores, categorias e centros de custo (PR #44) e parcelas (PR #45), estão na `main`.

**Requisitos relacionados:** RF31, RF25 (honorários), RN02, RN22, RF10 (auditoria), CT175 a CT179.

**Ponto de partida:** HU31 parte 2 na `main` (PR #45, `bcca11f`).

---

## 2. Decisões

**D1. O contrato e os honorários** *(decidido pelo autor em 02/12/2026)*. O contrato tem cliente obrigatório, processo opcional, objeto, valor, início e fim opcional da vigência. O honorário (HU22) pode apontar para um contrato (`honorario.contrato_id`, opcional). O arquivo assinado fica para a HU33 (documentos).

**D2. Honorários somam até o valor do contrato** *(decidido pelo autor em 03/12/2026)*. Ligar ou editar um honorário não deixa a soma dos honorários do contrato passar do valor dele (`422 honorarios-excedem-contrato`); editar o contrato não deixa o valor abaixo dessa soma (`422 contrato-abaixo-dos-honorarios`). A conferência trava o contrato `FOR UPDATE`, como o honorário nas contas a receber (HU23).

**D3. Status manual, vencido calculado** *(decidido pelo autor em 03/12/2026)*. Status gravado `VIGENTE`, `ENCERRADO` ou `CANCELADO`. Encerrar e cancelar só o vigente (o encerrado não é cancelado nem o contrário: `422 transicao-de-status-invalida`); reabrir volta o encerrado ou cancelado a `VIGENTE`. Ação cujo destino já é o status atual não muda nada. O contrato vigente com o fim antes de hoje (fuso `America/Sao_Paulo`) aparece com `vencido: true`, sem mudar de status, e a lista filtra por `vencido`.

**D4. Mesmo cliente, contrato vigente** *(decidido pelo autor em 03/12/2026)*. O honorário ligado é do cliente do contrato e, se o contrato tiver processo, do mesmo processo (`422 honorario-fora-do-contrato`). Só o contrato vigente recebe honorário novo (`422 contrato-nao-vinculavel`, também para inexistente ou de outro escritório); o honorário que já estava continua nele depois de encerrado ou cancelado, e sai editando-o com `contratoId` nulo.

**D5. Só o vigente é editado.** Encerrado ou cancelado → `422 contrato-nao-editavel`; reabra antes. Com honorários, o contrato não muda de cliente nem de processo (`422 contrato-com-honorarios`).

**D6. Vínculos como no honorário.** Cliente novo ativo e processo novo não desativado, com o cliente entre os seus (`cliente-nao-vinculavel`, `processo-nao-vinculavel`, `cliente-fora-do-processo`), conferidos pela mesma classe do honorário, renomeada para `ConferenciaDeClienteEProcesso` e com o processo opcional. Cliente e processo ficam travados `FOR SHARE`.

**D7. Exclusão.** Contrato com honorários não sai (`422 contrato-com-honorarios`). Cliente e processo com contrato, em qualquer status, não saem (`422 cliente-com-contratos`/`processo-com-contratos`), pelas portas `VinculosFinanceirosDoCliente` e `VinculosFinanceirosDoProcesso` (`possuiContratos`).

**D8. Permissões existentes.** Ler com `FINANCEIRO_VISUALIZAR`, registrar com `FINANCEIRO_CRIAR`, editar e mudar o status com `FINANCEIRO_EDITAR`, excluir com `FINANCEIRO_EXCLUIR`.

**D9. Auditoria.** Entidade `CONTRATO` com `CONTRATO_REGISTRADO`, `CONTRATO_ALTERADO`, `CONTRATO_STATUS_ALTERADO` e `CONTRATO_EXCLUIDO`. O `contratoId` entra em `DadosHonorario`, e ligar ou tirar o honorário do contrato aparece como `HONORARIO_ALTERADO`.

**Fora do escopo:** arquivo assinado (HU33), modelos de contrato, renovação automática, reajuste, aditivos, encerramento automático no fim da vigência, contas a receber geradas a partir do contrato.

---

## 3. Contrato da API

```
GET    /api/financeiro/contratos?clienteId=&processoId=&status=&vencido=      200               FINANCEIRO_VISUALIZAR
GET    /api/financeiro/contratos/{id}                                          200 | 404         FINANCEIRO_VISUALIZAR
POST   /api/financeiro/contratos   { clienteId, processoId?, objeto, valor, inicio, fim? }   201 | 400 | 422   FINANCEIRO_CRIAR
PUT    /api/financeiro/contratos/{id}                                          200 | 400 | 404 | 422   FINANCEIRO_EDITAR
POST   /api/financeiro/contratos/{id}/encerrar | /cancelar | /reabrir          200 | 404 | 422   FINANCEIRO_EDITAR
DELETE /api/financeiro/contratos/{id}                                          204 | 404 | 422   FINANCEIRO_EXCLUIR
```

Resposta com `status`, `vencido`, `valorHonorarios` (soma dos honorários ligados) e `valorDisponivel`. Os honorários ganham `contratoId` no corpo e na resposta e o filtro `contratoId` na lista. Detalhes em [Especificação da API](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md), seção "Contratos (HU31)".

---

## 4. Código

| Pacote | Classes |
|---|---|
| `financeiro` (API) | `DadosContrato`, `ContratoRegistradoEvent`, `ContratoAlteradoEvent`, `ContratoStatusAlteradoEvent`, `ContratoExcluidoEvent`; `DadosHonorario` com `contratoId` |
| `financeiro.dominio.modelo` | `Contrato` (agregado), `StatusContrato`, `FiltroContratos`, `ContratoNaoEncontradoException`, `ContratoNaoEditavelException`, `TransicaoDeContratoInvalidaException`; `Honorario.vincularAoContrato`; `FiltroHonorarios.contratoId` |
| `financeiro.dominio.repositorio` | `ContratoRepositorio`; `HonorarioRepositorio` com `somarDoContrato`, `somarPorContrato` e `existeDoContrato` |
| `financeiro.aplicacao` | `ContratosCasoDeUso` (registrar, alterar, encerrar, cancelar, reabrir, excluir), `ConsultarContratosCasoDeUso`, `ConferenciaDoContratoDoHonorario`, `ConferenciaDeClienteEProcesso` (antes `ConferenciaDeVinculosDoHonorario`), `SalvarContratoComando`, `DadosDoContrato` e as exceções da D2 a D7 |
| `financeiro.adaptador` | `ContratoController`, `ContratoRequest`/`Response`, `JpaContratoRepositorio`, `SpringContratoRepositorio`; `possuiContratos` nas portas dos vínculos |
| `cliente`, `processo` | `possuiContratos` nas portas; `ClienteComContratosException`, `ProcessoComContratosException` |
| `auditoria` | `EntidadeAuditada.CONTRATO`, as quatro ações e os métodos no `AuditoriaListener` |

Banco: `V25__criar_contrato.sql` (tabela `contrato` com RLS e `honorario.contrato_id` com chave estrangeira sem cascata). Próxima migração: `V26`.

---

## 5. Testes

- `ContratoTest` (5): nasce vigente, validações, edição só no vigente, fluxo de status, vencido.
- `HonorarioCasosDeUsoTest` (+3): soma até o valor, contrato inexistente/não vigente/de outro cliente ou processo, honorário que continua no contrato encerrado e sai com nulo.
- `ContratosIT` (PostgreSQL real, CT175 a CT179).
- `ControleDeAcessoIT`: as oito rotas novas na tabela e no teste de `404` entre escritórios.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios dos contratos; HU31 concluída.
- `documento-de-requisitos.md`: RF31.
- `especificacao-da-api.md`: rotas e seção "Contratos (HU31)"; `contratoId` nos honorários.
- `modelo-de-dados.md`: tabela `contrato`, `honorario.contrato_id` e `V25`.
- `diagramas-uml.md`: `Contrato` e a ligação com o `Honorario`.
- `matriz-de-permissoes.md`: contratos.
- `casos-de-teste.md`: CT175 a CT179.
- `manual-do-usuario.md`: contratos.
- Backend: `CLAUDE.md`.

---

## 7. Situação (03/12/2026)
- Implementada na branch `feat/contratos`, a partir da `main` (`bcca11f`): commit `7e4765d`, PR #46 mergeado na `main` (`a677d66`) em 03/12/2026. HU31 concluída.
