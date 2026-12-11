# Plano de Implementação – HU28 (Equipes e delegação a equipes)

> **Escopo:** MVP (TCC), desejável · **Status:** Concluída (PR #41, `29db278`) · **Criado em:** 01/12/2026 · **Atualizado em:** 01/12/2026

## 1. A história

> **HU28:** Criar equipes e delegar atividades a equipes. *(EP09 – Colaboração, RF21, desejável)*

O backlog só tinha o título. Os critérios de aceitação foram escritos na implementação e estão no [Backlog do Produto §3](../../02-requisitos-e-backlog/backlog-do-produto.md).

**Requisitos relacionados:** RF21, RF19, RN02, RN15, RN16, RN17 (notificação, quando o RF37 existir), Glossário ("Equipe", "Delegação"), Matriz de Permissões.

**Ponto de partida:** HU27 na `main` (PR #40, `12dae89`).

---

## 2. Decisões

**D1. Fila da equipe** *(decidido pelo autor em 01/12/2026)*. A atividade delegada só a uma equipe fica na fila dela, sem responsável (`responsavel_id` nulo). Um membro a **assume** (`POST /assumir`) e passa a ser o responsável, e a atividade continua na equipe. Assim, "minhas atividades" (HU21), o dashboard (HU26) e a regra do responsável na mudança de status (HU20) continuam iguais: valem para quem assumiu. Na fila, só quem tem `ATIVIDADE_EDITAR` muda o status.

**D2. Permissão nova `EQUIPE_GERENCIAR`** *(decidido pelo autor em 01/12/2026)*. Criar, renomear, definir os membros e excluir equipes exige `EQUIPE_GERENCIAR`, que nos grupos padrão vai para o Proprietário (sempre, RN04) e o Gerente. Ver as equipes exige `ATIVIDADE_VISUALIZAR`: quem vê as atividades vê para quem elas podem ir. Delegar a uma equipe continua exigindo `ATIVIDADE_DELEGAR` (RN16). Nos escritórios que já existiam, o Gerente não recebe a permissão por migração (os grupos padrão podem ter sido renomeados ou alterados, HU09); o proprietário a concede pela gestão de grupos, como na HU19.

**D3. Sem trava de plano** *(decidido pelo autor em 01/12/2026)*. O Modelo de Negócio (§3.2) põe "delegação para equipes" fora do Free, mas os planos pagos estão fora do escopo do MVP e só existe o Free. A funcionalidade fica liberada; a trava entra junto com os planos pagos.

**D4. Equipe no módulo `atividade`.** Como no Documento de Arquitetura e no diagrama de classes, `Equipe` é um agregado próprio do módulo `atividade`, ligado à atividade só pelo `equipeId` (FK, porque é o mesmo módulo). Os membros são IDs de usuário da `identidade` (`@ElementCollection` em `equipe_membro`), conferidos pela `IdentidadeApi.usuarios`: membro novo é usuário ativo do escritório (`422` `membro-nao-vinculavel`); quem já era continua, mesmo desativado (como os advogados do processo, HU15). Até 100 membros. Nome até 100 caracteres, único no escritório sem diferenciar maiúsculas (índice como o do grupo, V8; `409` `equipe-ja-existe`).

**D5. Uma rota de delegação.** `POST /api/atividades/{id}/delegar` passa a aceitar `{ responsavelId, equipeId }`:
- só o usuário: como na HU19, e a atividade sai da equipe;
- só a equipe: vai para a fila; a equipe precisa existir no escritório e ter algum membro ativo (`422` `equipe-nao-delegavel`);
- os dois: o usuário precisa ser membro (`422` `responsavel-fora-da-equipe`).

A equipe é travada `FOR SHARE` durante a delegação (não é excluída nem muda de membros no meio), e a atividade `FOR UPDATE`.

**D6. Assumir.** `POST /api/atividades/{id}/assumir`, com `ATIVIDADE_VISUALIZAR` na rota (HU11) e a pertença à equipe no caso de uso (`403` `sem-permissao` para quem não é membro). Só a atividade na fila é assumida: com responsável, `422` `atividade-nao-assumivel` (tomar a atividade de um colega é delegar, com `ATIVIDADE_DELEGAR`). A atividade é travada `FOR UPDATE`, para dois membros não a assumirem ao mesmo tempo.

**D7. Excluir equipe.** Com atividade na fila, `422` `equipe-com-atividades-na-fila`: ela ficaria sem ninguém (o `CHECK ck_atividade_responsavel_ou_equipe` também impede). As atividades já assumidas perdem a equipe e ficam com o responsável. A equipe é travada `FOR UPDATE` antes da conferência.

**D8. Filtros.** `GET /api/atividades` ganha `equipe=<id>`, `equipe=minhas` (equipes de que o usuário do token é membro, por subconsulta em `equipe_membro`) e `responsavel=nenhum` (fila). A resposta da atividade ganha `equipeId`.

**D9. Eventos e auditoria.** `EquipeCriadaEvent`, `EquipeAlteradaEvent`, `EquipeMembrosAlteradosEvent`, `EquipeExcluidaEvent` (entidade `EQUIPE`) e `AtividadeAssumidaEvent` (`ATIVIDADE_ASSUMIDA`). `AtividadeDelegadaEvent` ganha a equipe anterior e a nova; a auditoria só grava `equipeId` quando a delegação envolve uma equipe, e o registro da HU19 continua igual.

**Fora do escopo:** notificação aos membros da equipe (RN17, HU34), líder de equipe, criar a atividade já na equipe (cria-se e delega-se), devolver à fila sem `ATIVIDADE_DELEGAR`, indicador da fila no dashboard, trava por plano (D3).

---

## 3. Contrato

```
GET    /api/equipes                         200                         ATIVIDADE_VISUALIZAR
GET    /api/equipes/{id}                    200 | 404                   ATIVIDADE_VISUALIZAR
POST   /api/equipes                         201 | 400 | 409 | 422       EQUIPE_GERENCIAR
PUT    /api/equipes/{id}                    200 | 400 | 404 | 409       EQUIPE_GERENCIAR
PUT    /api/equipes/{id}/membros            200 | 400 | 404 | 422       EQUIPE_GERENCIAR
DELETE /api/equipes/{id}                    204 | 404 | 422             EQUIPE_GERENCIAR
POST   /api/atividades/{id}/delegar         { responsavelId?, equipeId? } 200 | 400 | 404 | 422   ATIVIDADE_DELEGAR
POST   /api/atividades/{id}/assumir         200 | 403 | 404 | 422       ATIVIDADE_VISUALIZAR + membro
GET    /api/atividades?equipe=minhas&responsavel=nenhum                 ATIVIDADE_VISUALIZAR
```

Detalhes em [Especificação da API](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md), seção "Equipes e delegação a equipes (HU28)".

---

## 4. Código por módulo

### `atividade`
| Pacote | Classes |
|---|---|
| raiz (API) | `EquipeCriadaEvent`, `EquipeAlteradaEvent`, `EquipeMembrosAlteradosEvent`, `EquipeExcluidaEvent`, `AtividadeAssumidaEvent`; `AtividadeDelegadaEvent` com a equipe |
| `dominio.modelo` | `Equipe`, `EquipeNaoEncontradaException`, `NomeDeEquipeJaUsadoException`, `AtividadeNaoAssumivelException`; `Atividade.delegar(responsavel, equipe)`, `assumir`, `equipeId`; `FiltroAtividades` com `equipeId`, `membroId` e `semResponsavel` |
| `dominio.repositorio` | `EquipeRepositorio`; `AtividadeRepositorio.buscarParaAlterar`, `possuiNaFilaDaEquipe`, `desvincularEquipe` |
| `aplicacao.casodeuso` | `CriarEquipeCasoDeUso`, `AlterarEquipeCasoDeUso` (dados e membros), `ExcluirEquipeCasoDeUso`, `AssumirAtividadeCasoDeUso`, `ConferenciaDosMembros`; `DelegarAtividadeCasoDeUso` com a equipe; exceções `MembroNaoVinculavelException`, `EquipeNaoDelegavelException`, `ResponsavelForaDaEquipeException`, `EquipeComAtividadesNaFilaException` |
| `aplicacao.consulta` | `ConsultarEquipesCasoDeUso`, `DadosDaEquipe`; `DadosDaAtividade.equipeId` |
| `adaptador.entrada.web` | `EquipeController`, `CriarEquipeRequest`, `AlterarEquipeRequest`, `DefinirMembrosRequest`, `EquipeResponse`; `AtividadeController.assumir` e os filtros |
| `adaptador.saida.persistencia` | `JpaEquipeRepositorio`, `SpringEquipeRepositorio`; subconsulta das minhas equipes no `JpaAtividadeRepositorio` |

### `autorizacao`
- `Permissao.EQUIPE_GERENCIAR`; `GrupoPadrao.GERENTE` com ela.

### `auditoria`
- `EntidadeAuditada.EQUIPE`; `EQUIPE_CRIADA`, `EQUIPE_ALTERADA`, `EQUIPE_MEMBROS_ALTERADOS`, `EQUIPE_EXCLUIDA` e `ATIVIDADE_ASSUMIDA` em `AcaoAuditoria` e no `AuditoriaListener`.

### Banco
- `V20__criar_equipe.sql`: `equipe` e `equipe_membro` com RLS; `atividade.equipe_id`, `responsavel_id` opcional, `CHECK` responsável ou equipe e índice `(tenant_id, equipe_id)`. Próxima migração: `V21`.

---

## 5. Testes

- `EquipeTest`: nome e descrição, alterar dizendo se mudou, membros pelo conjunto inteiro, limites.
- `AtividadeTest`: fila e assumir; não assume fora de equipe nem a já assumida; finalizada na fila; delegar só ao usuário tira da equipe; sem nenhum → validação.
- `DelegarAtividadeCasoDeUsoTest`: fila com o evento; equipe inexistente, vazia ou só com desativados; responsável precisa ser membro; sem nenhum.
- `EquipesIT` (PostgreSQL real, 10 cenários, CT154 a CT158).
- `ControleDeAcessoIT`: rotas novas na tabela e no teste de `404` entre escritórios.
- `GrupoPadraoTest` (Gerente com 20 permissões) e `LoginIT` (23 permissões no catálogo).

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU28.
- `matriz-de-permissoes.md`: `EQUIPE_GERENCIAR`, ver equipes e assumir.
- `especificacao-da-api.md`: rotas e seção "Equipes e delegação a equipes (HU28)".
- `modelo-de-dados.md`: `equipe`, `equipe_membro` e as colunas novas de `atividade`.
- `casos-de-teste.md`: CT154 a CT158.
- `manual-do-usuario.md`: seção "Equipes".
- `regras-de-negocio.md`: RN16 com a delegação a equipes.
- Backend: `CLAUDE.md`.

---

## 7. Situação (01/12/2026)
- Implementada na branch `feat/equipes`, a partir da `main` (`12dae89`): commit `1662cca`, mergeada na `main` pelo PR #41 (`29db278`) em 02/12/2026.
- `./mvnw verify` verde: 341 testes unitários/arquitetura e 296 de integração (`EquipesIT` com 10).
