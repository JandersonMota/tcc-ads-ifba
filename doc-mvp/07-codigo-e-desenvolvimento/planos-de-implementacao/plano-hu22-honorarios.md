# Plano de Implementação – HU22 (Honorários)

> **Escopo:** MVP (TCC) · **Status:** Concluída (PR #35) · **Criado em:** 30/11/2026 · **Atualizado em:** 30/11/2026

## 1. A história

> **HU22:** Como proprietário, quero registrar honorários de um cliente/processo para controlar o que será cobrado. *(EP10, 3 pontos)*

**Critérios de aceitação** (escritos nesta HU, porque o backlog só tinha a história; decisões do autor em 30/11/2026, ver D1 a D4)
1. Dado que tenho `FINANCEIRO_CRIAR`, quando registro um honorário com cliente, processo, tipo (`FIXO`, `PARCELADO` ou `POR_ETAPA`), valor total e descrição, então ele é gravado com o valor em duas casas decimais (RN22).
2. Cliente e processo são obrigatórios (`400` sem eles): o cliente está ativo, e o processo não está desativado e tem o cliente entre os seus (`422` em cada caso); processo suspenso entra.
3. Dado que tenho `FINANCEIRO_EDITAR`, edito tudo, inclusive os vínculos; quem já estava vinculado continua, mesmo desativado depois.
4. Dado que tenho `FINANCEIRO_VISUALIZAR`, vejo a lista paginada (mais recente primeiro, filtros por cliente, processo e tipo) e o detalhe.
5. Dado que tenho `FINANCEIRO_EXCLUIR`, excluo o honorário de vez.
6. Cliente ou processo com honorário não é excluído (`422`); pode ser desativado.
7. Honorário de outro escritório → `404` e nunca aparece na lista (RN02). Cada mudança fica na auditoria.

**Requisitos relacionados:** RF25, RN02, RN22, Matriz de Permissões, Especificação da API.

**Ponto de partida:** HU21 na `main` (PR #34, `104fe3c`).

---

## 2. Decisões

**D1. CRUD completo** *(decidido pelo autor em 30/11/2026)*. Como nas HU13, HU14 e HU18: registrar, detalhar, editar, excluir e listar, usando as quatro permissões `FINANCEIRO_*` que a matriz já tinha. A especificação da API previa só `GET`/`POST`; passou a ter as rotas por ID.

**D2. Cliente e processo obrigatórios** *(decidido pelo autor em 30/11/2026; a primeira versão deixava o processo opcional e foi ajustada no mesmo dia)*. O cliente é quem paga, e a conta a receber da HU23 também tem cliente; o processo é o serviço cobrado. O RF25 ("cliente e/ou processo") passou a "cliente e processo". O cliente precisa estar entre os clientes do processo (HU15): `422` `/problemas/cliente-fora-do-processo`. A conferência acontece sempre que o cliente ou o processo muda; se depois o cliente sair do processo, o honorário fica como está, e por isso a porta `VinculosFinanceirosDoCliente` continua necessária (cliente fora do processo, mas com honorário, não é excluído).

**D3. Tipo e valor total** *(decidido pelo autor em 30/11/2026)*. O honorário guarda a forma de cobrança e o total combinado, como no diagrama de classes. Parcelas e etapas, com vencimento, viram contas a receber na HU23 (`honorario_id`), sem antecipar a HU23.

**D4. Exclusão bloqueada** *(decidido pelo autor em 30/11/2026)*. Cliente ou processo com honorário não sai (`422` `/problemas/cliente-com-honorarios` e `/problemas/processo-com-honorarios`), para não perder o histórico financeiro; desativar continua valendo. Como na RN13: o `cliente` e o `processo` definem as portas `VinculosFinanceirosDoCliente` e `VinculosFinanceirosDoProcesso`, implementadas pelo `financeiro` (sem ciclo).

**D5. Sem corrida.** Registrar ou editar trava o cliente e o processo conferidos para leitura (`FOR SHARE`, pelas APIs da HU15/HU18). A exclusão do cliente já travava o cliente (`FOR UPDATE`); a do processo passou a travar também (`buscarParaAlterar`) antes de consultar a porta: se o honorário chegou antes, a exclusão espera e enxerga; se chegou depois, não encontra mais o processo.

**D6. Dinheiro (RN22).** Value object `Dinheiro` (`BigDecimal` com escala 2, até 13 dígitos inteiros, coluna `NUMERIC(15,2)`). Mais de duas casas é recusado (`400`), não arredondado. O valor aceita número ou texto no JSON e volta como número com duas casas.

**D7. Modelo.** Agregado `Honorario` com descrição obrigatória (até 500). Quem registrou e quando vêm de `created_by`/`created_at`. Sem limite de quantidade no plano.

**D8. Auditoria.** Entidade nova `HONORARIO`, com `HONORARIO_REGISTRADO`, `HONORARIO_ALTERADO` (só os campos que mudaram) e `HONORARIO_EXCLUIDO`.

**Fora do escopo:** contas a receber e a pagar (HU23), pagamentos (HU24), receitas e despesas (HU25), dashboard (HU26) e contratos (desejável).

---

## 3. Contrato

```
GET    /api/financeiro/honorarios?clienteId=&processoId=&tipo=&page=&size=&sort=  200 | 400         FINANCEIRO_VISUALIZAR
GET    /api/financeiro/honorarios/{id}                                           200 | 404         FINANCEIRO_VISUALIZAR
POST   /api/financeiro/honorarios                                                201 | 400 | 422   FINANCEIRO_CRIAR
PUT    /api/financeiro/honorarios/{id}                                           200 | 400 | 404 | 422   FINANCEIRO_EDITAR
DELETE /api/financeiro/honorarios/{id}                                           204 | 404         FINANCEIRO_EXCLUIR

pedido    { clienteId, processoId, tipo (FIXO|PARCELADO|POR_ETAPA), valor (> 0, até 2 casas), descricao }
resposta  { id, clienteId, processoId, tipo, valor, descricao, criadoPor, criadoEm, atualizadoEm }

DELETE /api/clientes/{id}   → 422 /problemas/cliente-com-honorarios
DELETE /api/processos/{id}  → 422 /problemas/processo-com-honorarios
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `financeiro` (primeiro código do módulo)
| Pacote | Classes |
|---|---|
| raiz (API) | `DadosHonorario`, `HonorarioRegistradoEvent`, `HonorarioAlteradoEvent`, `HonorarioExcluidoEvent` |
| `dominio.modelo` | `Honorario`, `TipoHonorario`, `Dinheiro`, `FiltroHonorarios`, `HonorarioNaoEncontradoException` |
| `dominio.repositorio` | `HonorarioRepositorio` |
| `aplicacao.comando` | `SalvarHonorarioComando` |
| `aplicacao.casodeuso` | `RegistrarHonorarioCasoDeUso`, `AlterarHonorarioCasoDeUso`, `ExcluirHonorarioCasoDeUso`, `ConferenciaDeVinculosDoHonorario` (o nome evita o conflito de bean com a `ConferenciaDeVinculos` da atividade), `ClienteNaoVinculavelException`, `ProcessoNaoVinculavelException`, `ClienteForaDoProcessoException` |
| `aplicacao.consulta` | `ConsultarHonorariosCasoDeUso`, `DadosDoHonorario` |
| `adaptador.entrada.web` | `HonorarioController`, `HonorarioRequest`, `HonorarioResponse` |
| `adaptador.saida.persistencia` | `JpaHonorarioRepositorio`, `SpringHonorarioRepositorio`, `JpaVinculosFinanceirosDoCliente`, `JpaVinculosFinanceirosDoProcesso` |

### `cliente`
- Porta `VinculosFinanceirosDoCliente`; `GestaoClientesServico.excluir` a consulta depois da RN13 (`ClienteComHonorariosException`).

### `processo`
- Porta `VinculosFinanceirosDoProcesso`; `ExcluirProcessoCasoDeUso` trava o processo e a consulta (`ProcessoComHonorariosException`).
- `ProcessoResumo` ganha `clienteIds` e `temCliente` (a `ProcessoFachada` preenche).

### `auditoria`
- `EntidadeAuditada.HONORARIO`; `HONORARIO_REGISTRADO`, `HONORARIO_ALTERADO` e `HONORARIO_EXCLUIDO` em `AcaoAuditoria` e os métodos no `AuditoriaListener`.

### Banco
- `V16__criar_honorario.sql`: tabela `honorario` com `tenant_id`, `cliente_id` e `processo_id` obrigatórios, `CHECK` do tipo, do valor e da descrição, índices por criação, cliente e processo, e RLS. A próxima migração passa a ser a `V17`.

---

## 5. Testes

- `DinheiroTest`: duas casas, soma exata de centavos (CT43), recusa de três casas e de valor grande demais.
- `HonorarioTest`: dados válidos, validações (inclusive cliente e processo ausentes), edição dizendo se mudou (mesmo valor com outra escala não muda) e edição inválida sem efeito.
- `HonorarioCasosDeUsoTest`: vínculos válidos, suspenso aceito, cliente e processo recusados sem gravar, cliente fora do processo, vínculos antigos sem nova conferência, troca de cliente conferida no processo atual, eventos com antes e depois, exclusão e `404`.
- `GestaoClientesServicoTest` e `ProcessoCasosDeUsoTest`: cliente e processo com honorário não são excluídos.
- `HonorariosIT` (PostgreSQL real, RLS, 10 cenários): registrar e detalhar, valor em texto, `400` (inclusive sem processo), `422` dos vínculos, edição com vínculos antigos e troca de processo, lista e filtros, exclusão bloqueada de cliente e processo, exclusão, `404` entre escritórios e auditoria.
- `ControleDeAcessoIT`: as cinco rotas entram na tabela e no teste de `404`; `RlsTodaTabelaNegocioIT`: `honorario` entra na lista conhecida.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU22.
- `casos-de-teste.md`: CT119 a CT124.
- `especificacao-da-api.md`: rotas e seção "Honorários (HU22)".
- `modelo-de-dados.md`: tabela `honorario` como implementada e a ordem das migrações.
- `matriz-de-permissoes.md`: o que as permissões do financeiro liberam.
- `diagramas-uml.md`: `ProcessoResumo` com os clientes e as portas do financeiro.
- Backend: `CLAUDE.md`.

---

## 7. Situação (30/11/2026)
- Mergeada na `main` pelo PR #35 (commit `6b38f2a`, merge `c0fc865`), com CI verde; a branch `feat/honorarios` foi mantida.
- `./mvnw verify` verde: 267 testes unitários/arquitetura e 242 de integração (`HonorariosIT` com 10), já com o processo obrigatório.
