# Plano de Implementação – HU19 (Delegar atividade)

> **Escopo:** MVP (TCC) · **Status:** Concluída (PR #32, `3510dea`) · **Criado em:** 29/11/2026 · **Atualizado em:** 29/11/2026

## 1. A história

> **HU19:** Como gerente, quero delegar uma atividade a um usuário para distribuir o trabalho. *(EP08, 3 pontos)*

**Critérios de aceitação** (os três primeiros já estavam no backlog; os demais foram escritos na implementação, com a orientação do autor em 29/11/2026: delegam o proprietário, o gerente e o advogado)
1. Sem `ATIVIDADE_DELEGAR` → `403`. Nos grupos padrão, a permissão é do Proprietário, do Gerente e do Advogado; o Estagiário e o Usuário recebem `403`.
2. Responsável de outro escritório, desativado ou inexistente → `422` (erro de validação, RN16).
3. A delegação publica `AtividadeDelegadaEvent` e é registrada na auditoria.
4. O novo responsável é qualquer usuário ativo do escritório, de qualquer grupo; o status da atividade não muda.
5. Atividade concluída ou cancelada não é delegada (`422`); delegar a quem já é o responsável não muda nada nem gera registro.
6. Atividade de outro escritório → `404` (RN02).

**Requisitos relacionados:** RF19, RN02, RN15, RN16, RN17 (notificação, quando o RF37 existir), Matriz de Permissões.

**Ponto de partida:** HU18 na `main` (PR #31, `f1a72fe`).

---

## 2. Decisões

**D1. Quem delega: a permissão, com os grupos padrão do autor** *(orientação do autor em 29/11/2026: proprietário, gerente e advogado)*. A rota exige `ATIVIDADE_DELEGAR` (RN16, HU11). A Matriz de Permissões já dava essa permissão ao Proprietário, ao Gerente e ao Advogado, e não ao Estagiário e ao Usuário: o `GrupoPadrao` não mudou, e o `DelegacaoIT` confere os cinco grupos. Como as permissões são configuráveis (HU09), o proprietário pode concedê-la a outro grupo ou a um grupo personalizado.

**D2. Quem recebe.** Qualquer usuário ativo do escritório, de qualquer grupo, conferido pela `IdentidadeApi.usuarios` (HU15). Desativado, de outro escritório ou inexistente → `422` (`/problemas/responsavel-nao-delegavel`).

**D3. Status.** Delegar não muda o status. Atividade `CONCLUIDA` ou `CANCELADA` não é delegada (`422`, `/problemas/atividade-finalizada`): a concluída pode ser reaberta (HU20) e então delegada; a cancelada é final (RN15).

**D4. Rota.** `POST /api/atividades/{id}/delegar` com `{ "responsavelId" }`, como na Especificação da API; responde `200` com a atividade. Delegar a quem já é o responsável responde `200` sem gravar nem gerar evento.

**D5. Evento e auditoria.** `AtividadeDelegadaEvent` (responsável anterior, novo responsável, quem delegou e o título, para a futura notificação do RN17). Auditoria `ATIVIDADE_DELEGADA` com `{ responsavelId }` antes e depois.

**Fora do escopo:** notificação ao responsável (RN17, RF37), delegação a equipes (RF21, desejável), mudança de status (HU20).

---

## 3. Contrato

```
POST /api/atividades/{id}/delegar   { "responsavelId": uuid }   200 | 400 | 403 | 404 | 422   ATIVIDADE_DELEGAR
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `atividade`
| Pacote | Classes |
|---|---|
| raiz (API) | `AtividadeDelegadaEvent` |
| `dominio.modelo` | `Atividade.delegar`, `AtividadeFinalizadaException` |
| `aplicacao.casodeuso` | `DelegarAtividadeCasoDeUso`, `ResponsavelNaoDelegavelException` |
| `adaptador.entrada.web` | `AtividadeController.delegar`, `DelegarAtividadeRequest` |

O módulo passa a depender da `IdentidadeApi`; `identidade` não depende de `atividade`.

### `auditoria`
- `ATIVIDADE_DELEGADA` em `AcaoAuditoria` e o método no `AuditoriaListener`.

### Banco
- Sem migração; a próxima continua sendo a `V15`.

---

## 5. Testes

- `AtividadeTest`: delegação sem mudar o status, dizendo se mudou; concluída e cancelada recusadas.
- `DelegarAtividadeCasoDeUsoTest`: usuário ativo recebe e o evento leva antes e depois; desativado e inexistente recusados sem gravar; mesmo responsável sem consulta nem evento; `404`.
- `DelegacaoIT` (PostgreSQL real, 5 cenários): os cinco grupos padrão (Proprietário, Gerente e Advogado delegam; Estagiário e Usuário `403`), qualquer usuário ativo recebe, `422` para desativado, de outro escritório e inexistente, `400` sem responsável, `404` entre escritórios e auditoria só quando muda.
- `ControleDeAcessoIT`: a rota entra na tabela e no teste de `404`.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU19.
- `regras-de-negocio.md`: RN16 implementada.
- `casos-de-teste.md`: CT08, CT33 e CT34 detalhados e CT114.
- `especificacao-da-api.md`: seção "Delegar atividade (HU19)".
- `matriz-de-permissoes.md`: `ATIVIDADE_DELEGAR` e os grupos que a têm.
- Backend: `CLAUDE.md`.

---

## 7. Situação (29/11/2026)
- Implementada na branch `feat/delegar-atividade`, a partir da `main` (`f1a72fe`).
- `./mvnw verify` verde: 238 testes unitários/arquitetura e 218 de integração (`DelegacaoIT` com 5).
