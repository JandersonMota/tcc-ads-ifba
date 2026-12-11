# Plano de Implementação – HU16 (Movimentações do processo)

> **Escopo:** MVP (TCC) · **Status:** Concluída (PR #29, `db6942a`) · **Criado em:** 29/11/2026 · **Atualizado em:** 29/11/2026

## 1. A história

> **HU16:** Como advogado, quero registrar movimentações e vê-las em linha do tempo para acompanhar o andamento. *(EP06, 3 pontos)*

**Critérios de aceitação** (escritos nesta HU, porque o backlog só tinha a história; decisões do autor em 29/11/2026, ver D1 a D3)
1. Dado que tenho `PROCESSO_EDITAR`, quando registro uma movimentação com data e descrição em um processo ativo, então ela entra na linha do tempo como manual (RN14), com quem registrou e quando.
2. A data não pode estar no futuro nem antes do ano do ajuizamento (AAAA do número CNJ); descrição vazia ou com mais de 2.000 caracteres → `400`.
3. Dado que tenho `PROCESSO_EDITAR`, edito a data e a descrição de uma movimentação ou a removo de vez.
4. Registrar, editar ou remover em processo suspenso ou desativado → `422`; a linha do tempo continua visível em qualquer status.
5. Dado que tenho `PROCESSO_VISUALIZAR`, vejo a linha do tempo da data mais recente para a mais antiga (CT32), paginada; na mesma data, a registrada por último vem antes.
6. Excluir o processo leva as movimentações. Movimentação de outro processo → `404`; processo de outro escritório → `404` em toda rota (RN02). Cada mudança fica na auditoria do processo (HU12).

**Requisitos relacionados:** RF15, RN02, RN14, Matriz de Permissões.

**Ponto de partida:** HU15 na `main` (PR #28, `298253a`).

---

## 2. Decisões

**D1. Editar e excluir** *(decidido pelo autor em 29/11/2026)*. A história só fala em registrar, mas um andamento digitado errado precisa ser corrigido, como nos sistemas jurídicos de mercado. `PUT` substitui a data e a descrição; `DELETE` remove de vez. A auditoria guarda o antes e o depois, e o que saiu.

**D2. Só em processo ativo** *(decidido pelo autor em 29/11/2026)*. Registrar, editar e remover exigem processo `ATIVO`; suspenso ou desativado → `422` (`/problemas/processo-nao-ativo`), com a orientação de reativá-lo. A regra vale para as três operações (para que a linha do tempo de um processo parado não mude), e a leitura vale em qualquer status.

**D3. Data até hoje** *(decidido pelo autor em 29/11/2026)*. Movimentação é algo que já aconteceu; datas futuras são prazos e audiências (a classificar). "Hoje" é o do fuso dos escritórios (`America/Sao_Paulo`), como na data de distribuição (HU14). A data também não fica antes do ano do ajuizamento, pela mesma regra da distribuição.

**D4. Agregado próprio.** O diagrama de classes punha `Movimentacao` dentro do agregado `Processo`, mas um processo acumula andamentos sem limite (Modelo de Negócio), e carregá-los todos a cada mudança no processo não escala. `Movimentacao` é um agregado do módulo `processo`, ligado pelo `processoId` (com chave estrangeira, porque a tabela é do mesmo módulo). As regras que dependem do processo (status e datas) continuam no `Processo`: a movimentação nasce em `Processo.registrarMovimentacao` e muda por `Processo.alterarMovimentacao`.

**D5. Concorrência.** Registrar, editar e remover travam o processo (`FOR UPDATE`, `buscarParaAlterar` da HU15): o processo não é suspenso nem desativado no meio da operação.

**D6. Linha do tempo paginada, com ordem fixa.** `GET /movimentacoes` usa a paginação padrão (20 por página) e ignora `sort`: data decrescente, depois o registro mais recente, depois o ID (desempate estável). O índice `idx_movimentacao_linha_do_tempo` segue essa ordem.

**D7. Quem registrou e quando.** Vêm das colunas de controle (`created_by`, `created_at`), sem coluna nova; a resposta devolve `registradaPor` (ID do usuário) e `registradaEm`.

**D8. Auditoria.** A entidade é o processo, como nos envolvidos: `MOVIMENTACAO_REGISTRADA`, `MOVIMENTACAO_ALTERADA` (só os campos que mudaram; sem mudança, sem registro) e `MOVIMENTACAO_REMOVIDA`, sempre com o `movimentacaoId`. Os nomes não têm o prefixo `PROCESSO_` porque a coluna `acao` tem 30 caracteres.

**Fora do escopo:** integração com tribunais e outras origens além da manual (RN14), prazos e audiências (a classificar), processos do cliente (HU17), nome de quem registrou na resposta (o frontend resolve pelo ID).

---

## 3. Contrato

```
GET    /api/processos/{id}/movimentacoes                    200 | 404               PROCESSO_VISUALIZAR
GET    /api/processos/{id}/movimentacoes/{movimentacaoId}   200 | 404               PROCESSO_VISUALIZAR
POST   /api/processos/{id}/movimentacoes                    201 | 400 | 404 | 422   PROCESSO_EDITAR
PUT    /api/processos/{id}/movimentacoes/{movimentacaoId}   200 | 400 | 404 | 422   PROCESSO_EDITAR
DELETE /api/processos/{id}/movimentacoes/{movimentacaoId}   204 | 404 | 422         PROCESSO_EDITAR

pedido    { data (AAAA-MM-DD), descricao }
resposta  { id, data, descricao, origem (MANUAL), registradaPor, registradaEm }
lista     { content: [...], page: { size, number, totalElements, totalPages } }
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `processo`
| Pacote | Classes |
|---|---|
| raiz (API) | `DadosMovimentacao`, `ProcessoMovimentacaoRegistradaEvent`, `ProcessoMovimentacaoAlteradaEvent`, `ProcessoMovimentacaoRemovidaEvent` |
| `dominio.modelo` | `Movimentacao`, `OrigemMovimentacao`, `Processo` (`registrarMovimentacao`, `alterarMovimentacao`, `removerMovimentacao`), `MovimentacaoNaoEncontradaException`, `ProcessoNaoAtivoException` |
| `dominio.repositorio` | `MovimentacaoRepositorio` |
| `aplicacao.comando` | `SalvarMovimentacaoComando` |
| `aplicacao.casodeuso` | `RegistrarMovimentacaoCasoDeUso`, `AlterarMovimentacaoCasoDeUso`, `RemoverMovimentacaoCasoDeUso` |
| `aplicacao.consulta` | `ConsultarMovimentacoesCasoDeUso`, `DadosDaMovimentacao` |
| `adaptador.entrada.web` | `MovimentacaoController`, `MovimentacaoRequest`, `MovimentacaoResponse` |
| `adaptador.saida.persistencia` | `JpaMovimentacaoRepositorio`, `SpringMovimentacaoRepositorio` |

### `auditoria`
- `MOVIMENTACAO_REGISTRADA`, `MOVIMENTACAO_ALTERADA` e `MOVIMENTACAO_REMOVIDA` em `AcaoAuditoria` e os métodos no `AuditoriaListener`.

### Banco
- `V13__criar_movimentacao.sql`: tabela `movimentacao` com `tenant_id`, `ON DELETE CASCADE` para o processo, `CHECK` da descrição e da origem, índice da linha do tempo e RLS. A próxima migração passa a ser a `V14`.

---

## 5. Testes

- `MovimentacoesDoProcessoTest`: registro manual sem espaços nas pontas, data futura, antes do ano do número ou ausente, descrição vazia ou longa, edição dizendo se mudou, edição inválida sem efeito, só processo ativo e movimentação de outro processo.
- `MovimentacoesCasosDeUsoTest`: eventos com os dados certos, "hoje" no fuso dos escritórios, processo inexistente ou não ativo sem gravar, sem evento quando nada muda, remoção.
- `MovimentacoesIT` (PostgreSQL real, RLS, 8 cenários): CT32 e paginação com ordem fixa, registro e detalhe, `400`, edição e remoção, `422` em processo suspenso e desativado, `404` de outro processo, exclusão do processo levando as movimentações e auditoria.
- `ControleDeAcessoIT`: as cinco rotas entram na tabela e no teste de `404`; `RlsTodaTabelaNegocioIT`: `movimentacao` entra na lista conhecida.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU16.
- `regras-de-negocio.md`: RN14 implementada.
- `casos-de-teste.md`: CT32 detalhado e CT101 a CT105.
- `especificacao-da-api.md`: rotas e seção "Movimentações do processo (HU16)".
- `modelo-de-dados.md`: tabela `movimentacao` e a ordem das migrações.
- `matriz-de-permissoes.md`: o que `PROCESSO_VISUALIZAR` e `PROCESSO_EDITAR` liberam nas movimentações.
- `diagramas-uml.md`: `Movimentacao` como agregado próprio.
- Backend: `CLAUDE.md`.

---

## 7. Situação (29/11/2026)
- Implementada na branch `feat/movimentacoes`, a partir da `main` (`298253a`).
- `./mvnw verify` verde: 219 testes unitários/arquitetura e 197 de integração (`MovimentacoesIT` com 8).
