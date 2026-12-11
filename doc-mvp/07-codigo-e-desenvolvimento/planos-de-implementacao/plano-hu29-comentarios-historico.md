# Plano de Implementação – HU29 (Comentários e histórico da atividade)

> **Escopo:** MVP (TCC), desejável · **Status:** Concluída (PR #42, `b6d911a`) · **Criado em:** 02/12/2026 · **Atualizado em:** 02/12/2026

## 1. A história

> **HU29:** Comentar em atividades e ver seu histórico. *(EP09 – Colaboração, RF22 e RF23, desejável)*

O backlog só tinha o título. Os critérios de aceitação foram escritos na implementação e estão no [Backlog do Produto §3](../../02-requisitos-e-backlog/backlog-do-produto.md).

**Requisitos relacionados:** RF22, RF23, RF10 (auditoria), RN02, RN24.

**Ponto de partida:** HU28 na `main` (PR #41, `29db278`).

---

## 2. Decisões

**D1. Histórico lido da auditoria** *(decidido pelo autor em 02/12/2026)*. O `registro_auditoria` já guarda, para a entidade `ATIVIDADE`, quem, quando, a ação e o antes/depois de cada mudança (HU12, HU18 a HU20, HU28). O histórico (RF23) é a consulta desses registros, sem a tabela `atividade_historico` do diagrama de classes e sem duplicar dados. A rota `GET /api/atividades/{id}/historico` é respondida pelo módulo `auditoria` (dono dos registros; o `atividade` não depende da `auditoria`), com `ATIVIDADE_VISUALIZAR` em vez de `AUDITORIA_VISUALIZAR`: quem vê a atividade vê o histórico dela. A atividade é conferida pela nova `AtividadeApi.existe` (`404` para inexistente ou de outro escritório). Consequência aceita: a auditoria grava depois do commit (`@Async`), então uma mudança leva alguns instantes para aparecer.

**D2. Comentar com `ATIVIDADE_VISUALIZAR`** *(decidido pelo autor em 02/12/2026)*. Quem vê a atividade comenta, em qualquer status, inclusive concluída ou cancelada. Assim o estagiário e o usuário também comentam.

**D3. Comentário imutável** *(decidido pelo autor em 02/12/2026)*. Não há `PUT` nem `DELETE`; o comentário só sai junto com a atividade (`ON DELETE CASCADE`).

**D4. Comentário como agregado próprio.** `ComentarioAtividade` fica ligado à atividade pelo ID, como a movimentação ao processo (HU16): uma atividade acumula comentários sem limite, e carregá-los a cada mudança não escala. Nasce em `Atividade.comentar(texto)` (texto obrigatório, até 5.000 caracteres). O autor e o momento vêm de `created_by`/`created_at`. A atividade é travada `FOR UPDATE` ao comentar, para não ser excluída no meio.

**D5. Ordem.** Comentários do mais antigo para o mais recente (conversa); histórico do mais recente para o mais antigo (como a auditoria). `sort` é ignorado nos dois.

**D6. Evento e auditoria.** `AtividadeComentadaEvent` (também para a futura notificação, HU34) → `ATIVIDADE_COMENTADA`, com `comentarioId` e `texto` em `depois`. Assim os comentários aparecem no histórico.

**Fora do escopo:** menções (@usuário), anexos em comentário (HU33), notificação de comentário (HU34), editar ou excluir comentário (D3), histórico de atividade excluída por esta rota (continua em `GET /api/auditoria`).

---

## 3. Contrato

```
GET  /api/atividades/{id}/comentarios                    200 | 404               ATIVIDADE_VISUALIZAR
GET  /api/atividades/{id}/comentarios/{comentarioId}     200 | 404               ATIVIDADE_VISUALIZAR
POST /api/atividades/{id}/comentarios   { texto }        201 | 400 | 404         ATIVIDADE_VISUALIZAR
GET  /api/atividades/{id}/historico                      200 | 404               ATIVIDADE_VISUALIZAR
```

Detalhes em [Especificação da API](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md), seção "Comentários e histórico da atividade (HU29)".

---

## 4. Código por módulo

### `atividade`
| Pacote | Classes |
|---|---|
| raiz (API) | `AtividadeComentadaEvent`; `AtividadeApi.existe` |
| `dominio.modelo` | `ComentarioAtividade`, `ComentarioNaoEncontradoException`; `Atividade.comentar` |
| `dominio.repositorio` | `ComentarioRepositorio` |
| `aplicacao.casodeuso` | `ComentarAtividadeCasoDeUso` |
| `aplicacao.consulta` | `ConsultarComentariosCasoDeUso`, `DadosDoComentario`; `AtividadeFachada.existe` |
| `adaptador.entrada.web` | `ComentarioController`, `ComentarioRequest`, `ComentarioResponse` |
| `adaptador.saida.persistencia` | `JpaComentarioRepositorio`, `SpringComentarioRepositorio` |

### `auditoria`
- `ATIVIDADE_COMENTADA` em `AcaoAuditoria` e o método no `AuditoriaListener`.
- `ConsultarHistoricoDaAtividadeServico` e `HistoricoDaAtividadeController` (usa a `AtividadeApi`).

### Banco
- `V21__criar_comentario_atividade.sql`: `atividade_comentario` com RLS e `ON DELETE CASCADE`. Próxima migração: `V22`.

---

## 5. Testes

- `AtividadeTest`: comenta em qualquer status com o texto sem espaços; texto vazio ou longo recusado.
- `ComentariosEHistoricoIT` (PostgreSQL real, 8 cenários, CT159 a CT162): comentar pelo grupo Usuário, ordem, `Location`; atividade cancelada; `400`; imutável (`405`); `404` de outra atividade e de outro escritório (comentários e histórico); cascata; histórico completo pelo grupo Usuário sem `AUDITORIA_VISUALIZAR`; só a atividade pedida.
- `ControleDeAcessoIT`: as quatro rotas novas na tabela e no teste de `404` entre escritórios.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU29.
- `especificacao-da-api.md`: rotas e seção "Comentários e histórico da atividade (HU29)".
- `modelo-de-dados.md`: `atividade_comentario` e o histórico vindo da auditoria.
- `matriz-de-permissoes.md`: o que `ATIVIDADE_VISUALIZAR` libera.
- `casos-de-teste.md`: CT159 a CT162.
- `manual-do-usuario.md`: seção "Comentários e histórico".
- Backend: `CLAUDE.md`.

---

## 7. Situação (02/12/2026)
- Implementada na branch `feat/comentarios-historico`, a partir da `main` (`29db278`): commit `712634e`, mergeada na `main` pelo PR #42 (`b6d911a`) em 02/12/2026.
- `./mvnw verify` verde: 343 testes unitários/arquitetura e 304 de integração (`ComentariosEHistoricoIT` com 8).
