# Plano de Implementação – HU20 (Status da atividade)

> **Escopo:** MVP (TCC) · **Status:** Concluída (PR #33, `b5178e8`) · **Criado em:** 30/11/2026 · **Atualizado em:** 30/11/2026

## 1. A história

> **HU20:** Como responsável, quero mudar o status da atividade para informar o andamento. *(EP08, 3 pontos)*

**Critérios de aceitação** (escritos nesta HU, porque o backlog só tinha a história; decisões do autor em 29/11/2026, ver D1 a D3)
1. O responsável pela atividade, ou quem tem `ATIVIDADE_EDITAR`, muda o status pelas ações do fluxo da RN15: iniciar, concluir, reabrir, retomar, bloquear, desbloquear e cancelar; sem nenhum dos dois → `403`.
2. Fluxo: `A_FAZER` → `EM_ANDAMENTO` → `CONCLUIDA`; reabrir leva a `REFAZER`, e retomar, a `EM_ANDAMENTO` (CT35, CT37).
3. Bloquear vale a partir de `A_FAZER`, `EM_ANDAMENTO` e `REFAZER` e guarda o status anterior; desbloquear volta exatamente a ele e o limpa (CT51).
4. Cancelar vale a partir de qualquer status não final, inclusive `BLOQUEADA`; `CANCELADA` é final (CT36).
5. Ação fora do fluxo → `422`; repetir a ação cujo destino já é o status atual não é erro e não muda nada.
6. Atividade concluída ou cancelada não é editada nem delegada (`422`); reabrir libera a concluída; excluir continua valendo.
7. Atividade de outro escritório → `404` (com a permissão). Cada mudança fica na auditoria.

**Requisitos relacionados:** RF20, RN02, RN15, Matriz de Permissões, Diagrama de estados da atividade.

**Ponto de partida:** HU19 na `main` (PR #32, `3510dea`).

---

## 2. Decisões

**D1. Responsável ou `ATIVIDADE_EDITAR`** *(decidido pelo autor em 29/11/2026)*. Como na Especificação da API: o responsável muda o status da própria atividade mesmo sem a permissão; os demais precisam dela. A regra fica na rota: `@PreAuthorize("hasAuthority('ATIVIDADE_EDITAR') or @responsavelDaAtividade.eh(#id)")`. O `ResponsavelDaAtividade` compara o usuário do token com o responsável; atividade de outro escritório nunca é dele. O `ControleDeAcessoTest` passou a aceitar essa única regra de recurso (`REGRAS_DE_RECURSO`); qualquer outra chamada a bean continua reprovada. Ser responsável não libera outras operações (editar, delegar, excluir). Nos grupos padrão todos têm `ATIVIDADE_EDITAR`, então a regra do responsável vale para grupos personalizados sem a permissão; a nota "a confirmar" da Matriz de Permissões foi resolvida assim.

**D2. Uma ação por rota** *(decidido pelo autor em 29/11/2026)*. `POST /api/atividades/{id}/iniciar`, `/concluir`, `/reabrir`, `/retomar`, `/bloquear`, `/desbloquear` e `/cancelar`, com os nomes do diagrama de estados, como suspender, desativar e reativar do processo (HU14). Substitui o `POST /{id}/status` previsto na especificação. Responde `200` com a atividade, inclusive o `statusAnterior` quando bloqueada.

**D3. Concluída e cancelada congeladas** *(decidido pelo autor em 29/11/2026)*. Editar (`PUT`) e delegar uma atividade `CONCLUIDA` ou `CANCELADA` → `422` (`/problemas/atividade-finalizada`); reabrir libera a concluída. Excluir continua permitido com `ATIVIDADE_EXCLUIR`.

**D4. Fluxo no agregado.** `Atividade.aplicar(AcaoDeStatus)` tem a tabela da RN15; ação inválida → `TransicaoDeStatusInvalidaException` (`422`, `/problemas/transicao-de-status-invalida`). A ação cujo destino já é o status atual (ex.: concluir uma concluída, bloquear uma bloqueada) não muda nada, como o status do processo (HU14); desbloquear uma atividade não bloqueada é inválido, porque não há para onde voltar. O `CHECK` da `V14` já garante no banco que o status anterior só existe no bloqueio.

**D5. Evento e auditoria.** `AtividadeStatusAlteradoEvent` (ação, status anterior e atual) só quando muda; auditoria `ATIVIDADE_STATUS_ALTERADO` com `{ status }` antes e `{ status, acao }` depois.

**Fora do escopo:** "minhas atividades" e filtros (HU21), histórico próprio da atividade (RF23, desejável), notificações.

---

## 3. Contrato

```
POST /api/atividades/{id}/iniciar       A_FAZER → EM_ANDAMENTO
POST /api/atividades/{id}/concluir      EM_ANDAMENTO → CONCLUIDA
POST /api/atividades/{id}/reabrir       CONCLUIDA → REFAZER
POST /api/atividades/{id}/retomar       REFAZER → EM_ANDAMENTO
POST /api/atividades/{id}/bloquear      A_FAZER | EM_ANDAMENTO | REFAZER → BLOQUEADA (guarda o anterior)
POST /api/atividades/{id}/desbloquear   BLOQUEADA → status anterior
POST /api/atividades/{id}/cancelar      A_FAZER | EM_ANDAMENTO | REFAZER | BLOQUEADA → CANCELADA

200 | 403 | 404 | 422        ATIVIDADE_EDITAR ou responsável
PUT e delegar em CONCLUIDA ou CANCELADA → 422 atividade-finalizada
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `atividade`
| Pacote | Classes |
|---|---|
| raiz (API) | `AtividadeStatusAlteradoEvent` |
| `dominio.modelo` | `AcaoDeStatus`, `Atividade.aplicar`, `TransicaoDeStatusInvalidaException`, `AtividadeFinalizadaException` (agora também na edição) |
| `aplicacao.casodeuso` | `MudarStatusDaAtividadeCasoDeUso` |
| `aplicacao.consulta` | `ConsultarAtividadesCasoDeUso.ehResponsavel`; `DadosDaAtividade.statusAnterior` |
| `adaptador.entrada.web` | sete rotas no `AtividadeController`, `ResponsavelDaAtividade` (regra de acesso), `AtividadeResponse.statusAnterior` |

### `auditoria`
- `ATIVIDADE_STATUS_ALTERADO` em `AcaoAuditoria` e o método no `AuditoriaListener`.

### Testes de arquitetura
- `ControleDeAcessoTest`: `REGRAS_DE_RECURSO` com `@responsavelDaAtividade.eh(#id)`.

### Banco
- Sem migração; a próxima continua sendo a `V15`.

---

## 5. Testes

- `AtividadeTest`: fluxo principal com reabertura e retomada, desbloqueio para cada status de origem, cancelada final, transições fora do fluxo, ação repetida e edição congelada.
- `MudarStatusDaAtividadeCasoDeUsoTest`: evento com ação e status, ação sem efeito sem gravar, transição inválida e `404`.
- `StatusDaAtividadeIT` (PostgreSQL real, 8 cenários): CT35, CT36, CT37 e CT51; edição e delegação congeladas; responsável sem a permissão muda só a própria; usuário com a permissão muda qualquer uma; `404` e `403` com atividade de outro escritório; auditoria.
- `ControleDeAcessoIT`: as sete rotas entram na tabela e no teste de `404`; `ControleDeAcessoTest`: a regra de recurso aceita e uma parecida recusada.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU20.
- `regras-de-negocio.md`: RN15 implementada.
- `casos-de-teste.md`: CT35 a CT37 e CT51 detalhados e CT115.
- `especificacao-da-api.md`: rotas de status no lugar de `POST /{id}/status` e seção "Status da atividade (HU20)".
- `matriz-de-permissoes.md`: nota do `ATIVIDADE_EDITAR` resolvida.
- `diagramas-uml.md`: métodos de status da `Atividade`.
- Backend: `CLAUDE.md`.

---

## 7. Situação (30/11/2026)
- Implementada na branch `feat/status-atividade`, a partir da `main` (`3510dea`).
- `./mvnw verify` verde: 246 testes unitários/arquitetura e 226 de integração (`StatusDaAtividadeIT` com 8).
