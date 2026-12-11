# Plano de Implementação – HU27 (Prazos e audiências do processo)

> **Escopo:** desejável (TCC) · **Status:** Concluída (PR #40, `12dae89`, branch `feat/prazos-audiencias` mantida) · **Criado em:** 01/12/2026 · **Atualizado em:** 01/12/2026

## 1. A história

> **HU27:** Como advogado, quero gerenciar os prazos e as audiências do processo para não perder nenhum compromisso. *(EP07)*

**Critérios de aceitação:** em [Backlog do Produto §3](../../02-requisitos-e-backlog/backlog-do-produto.md). O backlog só tinha a história; os critérios foram escritos nesta HU, com as decisões D1 a D4 do autor em 01/12/2026.

**Requisitos relacionados:** RF16, RF17, RF24, RN02, Matriz de Permissões, Especificação da API, Modelo de Dados.

**Ponto de partida:** HU26 na `main` (PR #39, `1592b87`).

---

## 2. Decisões

**D1. Desejável** *(decidido pelo autor em 01/12/2026)*. RF16 e RF17 deixam de ser "a classificar". O EP07 entra junto com as desejáveis.

**D2. Dentro do agregado processo** *(decidido pelo autor em 01/12/2026)*.
- `Prazo` e `Audiencia` são entidades do `Processo`, como as partes (`@OneToMany`, `orphanRemoval`).
- Mudam só pelos métodos do processo, que conferem as regras.
- Cada operação trava o processo (`buscarParaAlterar`).
- Limite de 500 prazos e 500 audiências por processo.

**D3. Com status** *(decidido pelo autor em 01/12/2026)*.
- **Prazo:** `PENDENTE`, `CUMPRIDO` ou `CANCELADO`. "Vencido" é calculado na leitura (pendente com data final antes de hoje, fuso `America/Sao_Paulo`), como o `ATRASADA` das contas.
- **Audiência:** `AGENDADA`, `REALIZADA` ou `CANCELADA`. Só é realizada depois da data e hora.
- **Rotas de ação:** `cumprir`, `realizar`, `cancelar` e `reabrir`. A ação cujo destino já é o status atual não muda nada.
- **Edição:** só do prazo pendente e da audiência agendada. Redesignar é editar a data.

**D4. Bloco `agenda` no dashboard** *(decidido pelo autor em 01/12/2026)*.
- O `GET /api/painel` ganha `agenda`, com:
  - os prazos pendentes vencidos e os dos próximos 7 dias;
  - as audiências agendadas dos próximos 7 dias, com as 5 primeiras.
- Entram só os processos ativos.
- `atividades.prazos` continua igual, sem quebrar o contrato.
- Os dados vêm pela nova `ProcessoApi.agenda`.

**D5. Processo inativo.**
- Agendar, editar e reabrir exigem processo ativo (`processo-nao-ativo`).
- Cumprir, cancelar, realizar e remover valem em qualquer status, para encerrar o que ficou pendente.

**D6. Responsável.**
- Precisa ser um usuário ativo do escritório (`IdentidadeApi.usuarios`, `responsavel-nao-vinculavel`).
- Sem informar, é quem agenda. Na edição, sem informar, fica o atual.
- Quem já era responsável continua, mesmo desativado.

**D7. Permissões.**
- Usa `PROCESSO_VISUALIZAR` e `PROCESSO_EDITAR`, como partes e movimentações. Nenhuma permissão nova.

**D8. Auditoria.**
- Na entidade `PROCESSO`, com o `prazoId` ou `audienciaId`.
- Ações: `PRAZO_REGISTRADO`, `PRAZO_ALTERADO`, `PRAZO_STATUS_ALTERADO`, `PRAZO_REMOVIDO`, `AUDIENCIA_AGENDADA`, `AUDIENCIA_ALTERADA`, `AUDIENCIA_STATUS_ALTERADO`, `AUDIENCIA_REMOVIDA`.

**Fora do escopo:**
- agenda geral do escritório fora do dashboard;
- contagem de prazos em dias úteis e feriados;
- notificações de prazo e audiência (HU34);
- o responsável cumprir o próprio prazo sem `PROCESSO_EDITAR`.

---

## 3. Contrato

```
GET    /api/processos/{id}/prazos?status=                       PROCESSO_VISUALIZAR
GET    /api/processos/{id}/prazos/{prazoId}                     PROCESSO_VISUALIZAR
POST   /api/processos/{id}/prazos                               PROCESSO_EDITAR  201
PUT    /api/processos/{id}/prazos/{prazoId}                     PROCESSO_EDITAR
POST   /api/processos/{id}/prazos/{prazoId}/cumprir|cancelar|reabrir   PROCESSO_EDITAR
DELETE /api/processos/{id}/prazos/{prazoId}                     PROCESSO_EDITAR  204
(o mesmo para /audiencias, com realizar|cancelar|reabrir)

GET /api/painel → … agenda { ate, prazos { vencidos, proximos }, audiencias { proximas, lista[] } }
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código

| Camada | Classes |
|---|---|
| Migração | `V19__criar_prazo_audiencia.sql` (tabelas `prazo` e `audiencia`, `CHECK`s, índices, RLS) |
| Domínio | `Prazo`, `Audiencia`, `PrioridadePrazo`, `StatusPrazo`, `AcaoDoPrazo`, `TipoAudiencia`, `StatusAudiencia`, `AcaoDaAudiencia`, `ContagemDePrazos` |
| Exceções do domínio | `PrazoNaoEncontradoException`, `AudienciaNaoEncontradaException`, `CompromissoFinalizadoException`, `TransicaoDeCompromissoInvalidaException`; `ProcessoNaoAtivoException` agora recebe a regra violada |
| Métodos no `Processo` | `registrarPrazo`, `alterarPrazo`, `mudarStatusDoPrazo`, `removerPrazo`, `agendarAudiencia`, `alterarAudiencia`, `mudarStatusDaAudiencia`, `removerAudiencia` |
| Aplicação | `PrazosDoProcessoCasoDeUso`, `AudienciasDoProcessoCasoDeUso`, `ConferenciaDoResponsavel`, `ResponsavelNaoVinculavelException`, `ConsultarCompromissosCasoDeUso`, `DadosDoPrazo`, `DadosDaAudiencia`, comandos |
| Web | `PrazoController`, `AudienciaController`, requests e responses |
| API pública | `ProcessoApi.agenda`, `AgendaJuridica`, `AudienciaResumo`, `DadosPrazo`, `DadosAudiencia`, eventos `ProcessoPrazo*Event` e `ProcessoAudiencia*Event` |
| Persistência | `ProcessoRepositorio.contarPrazosPendentes`, `contarAudienciasAgendadas` e `audienciasAgendadas` |
| Painel | bloco `agenda` em `DadosDoPainel` e `PainelResponse` |
| Auditoria | 8 valores em `AcaoAuditoria` e os métodos no `AuditoriaListener` |

---

## 5. Testes

- **`PrazosEAudienciasDoProcessoTest` (13 testes):**
  - padrões do prazo e validações;
  - vencido;
  - fluxo de status;
  - edição só do pendente ou agendado;
  - processo inativo;
  - ordem;
  - audiência realizada só depois da hora.
- **`CompromissosCasosDeUsoTest` (5 testes):**
  - responsável padrão e responsável inválido;
  - eventos com o antes e o depois;
  - salvar sem mudança não gera evento;
  - "hoje" no fuso do escritório.
- **`PrazosEAudienciasIT` (PostgreSQL real, RLS):**
  - CRUD e filtros;
  - 400, 404 e 422;
  - responsável desativado;
  - processo suspenso;
  - outro escritório;
  - cascata na exclusão do processo;
  - auditoria.
- **`PainelIT`:** bloco `agenda`, incluindo o processo suspenso e o outro escritório.
- **`ConsultarPainelCasoDeUsoTest`:** chamada da `agenda`.
- **`ControleDeAcessoIT`:** as 16 rotas novas entram na tabela.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: EP07 desejável e critérios da HU27.
- `documento-de-requisitos.md`: RF16 e RF17 classificados.
- `README.md`: pendência retirada.
- `visao-do-produto.md`.
- `especificacao-da-api.md`: rotas, seção "Prazos e audiências" e bloco `agenda` do dashboard.
- `modelo-de-dados.md`: tabelas `prazo` e `audiencia`.
- `casos-de-teste.md`: CT146 a CT153.
- `matriz-de-permissoes.md`.
- `diagramas-uml.md`.
- Backend: `CLAUDE.md`, `README.md` e a skill `arquitetura-gestao-juridica`.
