# Plano de Implementação – HU34 (Central de notificações)

> **Escopo:** MVP (TCC), desejável · **Status:** Concluída (PR #49) · **Criado em:** 03/12/2026 · **Atualizado em:** 03/12/2026

## 1. A história

> **HU34:** Central de notificações. *(EP13, RF37, desejável)*

O backlog só tinha o título, o RF37 ("central de notificações no sistema, ex.: atividade delegada") e o RN17 ("atividade delegada gera notificação ao responsável"). Os critérios foram escritos na implementação, com as decisões do autor abaixo.

**Requisitos relacionados:** RF37, RN17, RN02, HU19, HU27, HU28, HU29, CT192 a CT199.

**Ponto de partida:** HU33 concluída na `main` (PR #48, `a2ea386`).

---

## 2. Decisões

**D1. Gatilhos: atividades e agenda** *(decidido pelo autor em 03/12/2026)*. Atividade delegada a mim (RN17) ou à fila de uma equipe minha (os membros ativos), comentário em atividade de que sou o responsável, prazo ou audiência atribuídos a mim (ao agendar ou ao trocar o responsável) e audiência minha redesignada (outra data e hora). Nunca notifica quem fez a ação. Lembretes de prazos próximos (rotina diária) ficam fora.

**D2. Só no sistema** *(decidido pelo autor em 03/12/2026)*. A central é consultada pela API; o e-mail fica para os planos pagos (Modelo de Negócio §3.2), e o pacote `adaptador.saida.email` continua vazio.

**D3. Ler, marcar e limpar** *(decidido pelo autor em 03/12/2026)*. Listar (todas, lidas ou não lidas), contar as não lidas, marcar uma ou todas como lidas (a primeira leitura fica), excluir. As lidas há mais de 90 dias são apagadas por uma rotina agendada (`juridora.notificacoes.retencao-das-lidas`; no mínimo 30 dias, garantido pelo banco).

**D4. Gerada pelos eventos, depois do commit.** O `NotificacoesListener` (`@Async` + `@TransactionalEventListener`, entrega garantida pelo Event Publication Registry, como a auditoria) chama o `GerarNotificacoesServico` no escritório do evento. O `AtividadeComentadaEvent` passou a levar o `responsavelId`. Para montar o texto e achar os destinatários, o serviço usa as APIs públicas: `AtividadeApi.existe`/`equipe` (nova, `EquipeResumo`), `ProcessoApi.resumo` (nova, para o número) e `IdentidadeApi.usuarios` (membros ativos).

**D5. Mensagem pronta e texto puro.** A mensagem é montada na hora (título, trecho do comentário até 200 caracteres, número do processo, datas no fuso `America/Sao_Paulo`), até 500 caracteres. O cliente exibe como texto, não HTML. Para onde leva: `entidade` (`ATIVIDADE`/`PROCESSO`) + `entidadeId` e `itemId` (prazo, audiência ou comentário).

**D6. Sem duplicar e sem órfãs.** O mesmo evento entregue de novo não duplica (`uk_notificacao_evento` com `NULLS NOT DISTINCT`, conferido antes de gravar). Excluída a atividade ou o processo, ou removido o prazo ou a audiência, as notificações deles saem; se o registro já não existe quando o evento chega, nada é gravado.

**D7. Só do próprio usuário, sem permissão e sem auditoria.** As rotas exigem `isAuthenticated()`, como o perfil; a notificação de outro usuário ou escritório responde `404`. Ler e limpar a própria central não altera dados do escritório.

**Fora do escopo:** e-mail, push, WhatsApp e preferências por tipo; lembretes de prazos próximos ou vencidos; notificações em tempo real (SSE/WebSocket: o cliente consulta a contagem); menções em comentários; notificação de movimentação nova e de documento anexado.

---

## 3. Contrato da API

```
GET    /api/notificacoes?lida=&page=&size=             200                isAuthenticated()
GET    /api/notificacoes/contagem                      200 {naoLidas}      isAuthenticated()
GET    /api/notificacoes/{id}                          200 | 404           isAuthenticated()
POST   /api/notificacoes/{id}/marcar-como-lida         200 | 404           isAuthenticated()
POST   /api/notificacoes/marcar-todas-como-lidas       200 {marcadas}      isAuthenticated()
DELETE /api/notificacoes/{id}                          204 | 404           isAuthenticated()
```

Detalhes em [Especificação da API](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md), seção "Notificações (HU34)".

---

## 4. Código

| Pacote | Classes |
|---|---|
| `notificacao.dominio` | `Notificacao`, `TipoNotificacao`, `EntidadeNotificada`, `NotificacaoRepositorio`, `NotificacaoNaoEncontradaException` |
| `notificacao.aplicacao` | `GerarNotificacoesServico`, `CentralDeNotificacoesServico`, `MensagensDeNotificacao`, `DadosDaNotificacao` |
| `notificacao.adaptador.entrada.web` | `NotificacaoController`, `NotificacaoResponse` |
| `notificacao.adaptador.entrada.evento` | `NotificacoesListener` |
| `notificacao.adaptador.entrada.agendamento` | `LimpezaNotificacoesAgendamento` |
| `notificacao.adaptador.saida.persistencia` | `JpaNotificacaoRepositorio`, `SpringNotificacaoRepositorio` |
| Outros módulos | `AtividadeApi.equipe` + `EquipeResumo`, `ProcessoApi.resumo`, `AtividadeComentadaEvent.responsavelId` |

Migração `V27__criar_notificacao.sql` (tabela, RLS e a função `remover_notificacoes_lidas`); a próxima é a `V28`. Propriedades `juridora.notificacoes.retencao-das-lidas` (90d) e `intervalo-limpeza` (6h).

---

## 5. Testes

- `NotificacaoTest` (2), `MensagensDeNotificacaoTest` (2) e `GerarNotificacoesServicoTest` (7).
- `NotificacoesIT` (PostgreSQL real, CT192 a CT199).
- `ControleDeAcessoIT`: a central responde a quem não tem nenhuma permissão.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios da HU34.
- `documento-de-requisitos.md`: RF37. `regras-de-negocio.md`: RN17.
- `especificacao-da-api.md`: rotas e seção "Notificações (HU34)"; eventos da delegação e do comentário.
- `modelo-de-dados.md`: tabela `notificacao` e `V27`. `documento-de-arquitetura.md`: módulo `notificacao`. `diagramas-uml.md`: classe `Notificacao`, `NotificacoesListener`.
- `matriz-de-permissoes.md`: a central não exige permissão.
- `casos-de-teste.md`: CT192 a CT199.
- `manual-do-usuario.md`: §10 Notificações.
- Backend: `CLAUDE.md`.

---

## 7. Situação (03/12/2026)
- Implementada na branch `feat/notificacoes`, a partir da `main` (`a2ea386`): commit `eaa682c`, mergeada na `main` pelo PR #49 (`1df6812`) com o CI verde. HU34 concluída.
