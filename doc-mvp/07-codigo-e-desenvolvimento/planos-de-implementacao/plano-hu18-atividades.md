# Plano de Implementação – HU18 (Atividades)

> **Escopo:** MVP (TCC) · **Status:** Concluída (PR #31, `f1a72fe`) · **Criado em:** 29/11/2026 · **Atualizado em:** 29/11/2026

## 1. A história

> **HU18:** Como advogado, quero criar atividades vinculadas a cliente e/ou processo para organizar o trabalho. *(EP08, 3 pontos)*

**Critérios de aceitação** (escritos nesta HU, porque o backlog só tinha a história; decisões do autor em 29/11/2026, ver D1 a D4)
1. Dado que tenho `ATIVIDADE_CRIAR`, quando crio uma atividade com título e, se quiser, descrição, tipo, prioridade (padrão `MEDIA`), prazo, cliente e processo, então ela nasce `A_FAZER`, comigo como responsável.
2. Cliente e processo são opcionais e independentes; cliente desativado e processo desativado (ou de outro escritório, ou inexistentes) não entram (`422`); processo suspenso entra.
3. Dado que tenho `ATIVIDADE_EDITAR`, edito os dados da atividade, inclusive os vínculos; quem já estava vinculado continua, mesmo desativado depois. Status e responsável não mudam aqui (HU19, HU20).
4. Dado que tenho `ATIVIDADE_VISUALIZAR`, vejo a lista paginada das atividades do escritório, da criada mais recente para a mais antiga, com filtros por cliente e por processo, e o detalhe de cada uma.
5. Dado que tenho `ATIVIDADE_EXCLUIR`, excluo a atividade de vez.
6. Excluir o cliente ou o processo vinculado tira o vínculo das atividades, que continuam existindo.
7. Atividade de outro escritório → `404` e nunca aparece na lista (RN02). Cada mudança fica na auditoria.

**Requisitos relacionados:** RF18, RN02, Matriz de Permissões, Especificação da API.

**Ponto de partida:** HU17 na `main` (PR #30, `5b54c5c`).

---

## 2. Decisões

**D1. CRUD e lista básica** *(decidido pelo autor em 29/11/2026)*. Como na HU13 e na HU14: criar, detalhar, editar, excluir e listar, com filtros `clienteId` e `processoId` (para as abas do cliente e do processo). Delegar (HU19), mudar o status (HU20) e "minhas atividades" com filtros de responsável, status e prioridade (HU21) ficam para as próximas histórias.

**D2. Vínculo opcional** *(decidido pelo autor em 29/11/2026)*. A atividade pode não ter cliente nem processo (atividade interna do escritório).

**D3. Cliente e processo independentes** *(decidido pelo autor em 29/11/2026)*. Com os dois informados, o cliente não precisa estar vinculado ao processo: menos acoplamento entre módulos.

**D4. Exclusão desvincula** *(decidido pelo autor em 29/11/2026)*. Quando o cliente ou o processo é excluído, a atividade fica, sem o vínculo: o `VinculosExcluidosListener` consome `ClienteExcluidoEvent` e `ProcessoExcluidoEvent` depois do commit, em outra thread e no escritório do evento, com entrega garantida pelo Event Publication Registry (como a auditoria). A exclusão já fica na auditoria do cliente ou do processo; o desvínculo não gera registro próprio.

**D5. Só vínculo ativo entra.** Como nos envolvidos (HU15): cliente desativado → `422` (`/problemas/cliente-nao-vinculavel`); processo desativado → `422` (`/problemas/processo-nao-vinculavel`). Processo suspenso entra, porque ainda pode exigir trabalho. A conferência vale só para os vínculos novos.

**D6. Sem ciclo e sem corrida.** `atividade` depende de `cliente` (`ClienteApi.travarParaVinculo`, da HU15) e de `processo` (nova `ProcessoApi.travarParaVinculo`, com `ProcessoResumo`); nenhum dos dois depende de `atividade`. O vínculo novo trava o cliente ou o processo para leitura (`FOR SHARE`): a exclusão simultânea espera, e o evento de exclusão desvincula a atividade já gravada.

**D7. Responsável e criador.** A atividade nasce com quem a criou como responsável (`responsavel_id`); delegar a outro usuário exige `ATIVIDADE_DELEGAR` (HU19). Quem criou e quando vêm das colunas de controle (`created_by`, `created_at`); o `criador_id` do modelo de dados não virou coluna própria. `equipe_id` (desejável) fica para quando as equipes existirem.

**D8. Modelo.** Agregado `Atividade` com título (até 200), descrição (até 5.000), tipo em texto livre (até 60; um cadastro de tipos pode vir depois), `StatusAtividade` (os seis da RN15, `A_FAZER` na criação), `status_anterior` (para o bloqueio da HU20, com `CHECK` da RN15 desde já), `Prioridade` e prazo (qualquer data). Sem limite de quantidade (Modelo de Negócio).

**D9. Auditoria.** Entidade nova `ATIVIDADE`, com `ATIVIDADE_CRIADA`, `ATIVIDADE_ALTERADA` (só os campos que mudaram) e `ATIVIDADE_EXCLUIDA`.

**Fora do escopo:** delegação (HU19), mudança de status (HU20), "minhas atividades" e filtros de responsável, status e prioridade (HU21), equipes, comentários e histórico (desejáveis).

---

## 3. Contrato

```
GET    /api/atividades?clienteId=&processoId=&page=&size=&sort=   200 | 400         ATIVIDADE_VISUALIZAR
GET    /api/atividades/{id}                                       200 | 404         ATIVIDADE_VISUALIZAR
POST   /api/atividades                                            201 | 400 | 422   ATIVIDADE_CRIAR
PUT    /api/atividades/{id}                                       200 | 400 | 404 | 422   ATIVIDADE_EDITAR
DELETE /api/atividades/{id}                                       204 | 404         ATIVIDADE_EXCLUIR

pedido    { titulo, descricao?, tipo?, prioridade? (ALTA|MEDIA|BAIXA, padrão MEDIA), prazo?, clienteId?, processoId? }
resposta  { id, titulo, descricao, tipo, status, prioridade, prazo, clienteId, processoId, responsavelId,
            criadaPor, criadaEm, atualizadaEm }
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `atividade`
| Pacote | Classes |
|---|---|
| raiz (API) | `DadosAtividade`, `AtividadeCriadaEvent`, `AtividadeAlteradaEvent`, `AtividadeExcluidaEvent` |
| `dominio.modelo` | `Atividade`, `StatusAtividade`, `Prioridade`, `FiltroAtividades`, `AtividadeNaoEncontradaException` |
| `dominio.repositorio` | `AtividadeRepositorio` |
| `aplicacao.comando` | `SalvarAtividadeComando` |
| `aplicacao.casodeuso` | `CriarAtividadeCasoDeUso`, `AlterarAtividadeCasoDeUso`, `ExcluirAtividadeCasoDeUso`, `DesvincularAtividadesCasoDeUso`, `ConferenciaDeVinculos`, `ClienteNaoVinculavelException`, `ProcessoNaoVinculavelException` |
| `aplicacao.consulta` | `ConsultarAtividadesCasoDeUso`, `DadosDaAtividade` |
| `adaptador.entrada.web` | `AtividadeController`, `AtividadeRequest`, `AtividadeResponse` |
| `adaptador.entrada.evento` | `VinculosExcluidosListener` |
| `adaptador.saida.persistencia` | `JpaAtividadeRepositorio`, `SpringAtividadeRepositorio` |

### `processo`
- API: `ProcessoApi` (`travarParaVinculo`, `FOR SHARE`) e `ProcessoResumo`; `ProcessoFachada` implementa.

### `auditoria`
- `EntidadeAuditada.ATIVIDADE`; `ATIVIDADE_CRIADA`, `ATIVIDADE_ALTERADA` e `ATIVIDADE_EXCLUIDA` em `AcaoAuditoria` e os métodos no `AuditoriaListener`.

### Banco
- `V14__criar_atividade.sql`: tabela `atividade` com `tenant_id`, `CHECK` do título, do status, do status anterior (RN15) e da prioridade, índices por criação, cliente e processo, e RLS. A próxima migração passa a ser a `V15`.

---

## 5. Testes

- `AtividadeTest`: nasce a fazer com o criador responsável, sem vínculo, textos sem espaços, validações, edição dizendo se mudou e edição inválida sem efeito.
- `AtividadeCasosDeUsoTest`: vínculos ativos, suspenso aceito, desativado e inexistente recusados sem gravar, vínculo antigo mantido sem nova conferência, eventos com antes e depois, exclusão e `404`.
- `AtividadesIT` (PostgreSQL real, RLS, 11 cenários): criar e detalhar, padrão sem vínculo, `400`, `422` dos vínculos, vínculos independentes, edição com vínculo antigo, lista e filtros, desvínculo ao excluir cliente e processo, exclusão, `404` entre escritórios e auditoria.
- `ControleDeAcessoIT`: as cinco rotas entram na tabela e no teste de `404`; `RlsTodaTabelaNegocioIT`: `atividade` entra na lista conhecida.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU18.
- `casos-de-teste.md`: CT109 a CT113.
- `especificacao-da-api.md`: rotas e seção "Atividades (HU18)".
- `modelo-de-dados.md`: tabela `atividade` como implementada e a ordem das migrações.
- `matriz-de-permissoes.md`: o que as permissões de atividade liberam.
- `diagramas-uml.md`: `ProcessoApi.travarParaVinculo` e `Atividade` sem `criadorId`.
- Backend: `CLAUDE.md`.

---

## 7. Situação (29/11/2026)
- Implementada na branch `feat/atividades`, a partir da `main` (`5b54c5c`).
- `./mvnw verify` verde: 232 testes unitários/arquitetura e 213 de integração (`AtividadesIT` com 11).
