# Plano de Implementação – HU21 (Minhas atividades)

> **Escopo:** MVP (TCC) · **Status:** Concluída (PR #34, `104fe3c`) · **Criado em:** 30/11/2026 · **Atualizado em:** 30/11/2026

## 1. A história

> **HU21:** Como usuário, quero ver as atividades atribuídas a mim, filtrando por status e prioridade. *(EP08, 3 pontos)*

**Critérios de aceitação** (escritos nesta HU, porque o backlog só tinha a história; decisões do autor em 30/11/2026, ver D1 a D3)
1. Dado que tenho `ATIVIDADE_VISUALIZAR`, quando peço `responsavel=eu`, vejo as atividades que estão comigo (criadas por mim ou delegadas a mim); com `responsavel=<id>`, as de outro usuário do escritório.
2. Filtro por `status` e por `prioridade`, cada um com um ou mais valores, combináveis com os filtros de responsável, cliente e processo.
3. Sem `status`, a lista traz só as pendentes (sem `CONCLUIDA` e `CANCELADA`).
4. A lista vem do prazo mais próximo para o mais distante, com as sem prazo no fim; no mesmo prazo, da prioridade `ALTA` para a `BAIXA`; `sort` explícito substitui essa ordem.
5. Valor inválido em `responsavel`, `status` ou `prioridade` → `400`. Responsável de outro escritório não traz nada (RN02).

**Requisitos relacionados:** RF18, RF20, RN02, Especificação da API, Mapa de Telas (Minhas atividades, quadro com filtros).

**Ponto de partida:** HU20 na `main` (PR #33, `b5178e8`).

---

## 2. Decisões

**D1. `responsavel=eu` ou o ID de um usuário** *(decidido pelo autor em 30/11/2026)*. `eu` é o usuário do token; o ID permite ao gerente acompanhar o que delegou (jornada de delegação). Outro valor → `400`.

**D2. Vários status; padrão pendentes** *(decidido pelo autor em 30/11/2026)*. `status` e `prioridade` aceitam vários valores (`status=A_FAZER&status=EM_ANDAMENTO` ou `status=A_FAZER,EM_ANDAMENTO`). Sem `status`, só as pendentes (`A_FAZER`, `EM_ANDAMENTO`, `REFAZER`, `BLOQUEADA`), em toda a lista de atividades, não só em "minhas": para ver concluídas e canceladas, peça esses status. Sem `prioridade`, todas.

**D3. Ordem por prazo e prioridade** *(decidido pelo autor em 30/11/2026)*. Padrão de toda a lista: prazo mais próximo primeiro, sem prazo no fim; no mesmo prazo, `ALTA`, `MEDIA`, `BAIXA`; depois a mais recente e o ID (desempate estável). Feita por `CASE` na consulta (o banco ordenaria a prioridade por ordem alfabética). `sort=titulo|prazo|criadaEm` continua disponível e substitui a ordem padrão. Muda a ordem padrão da HU18 (antes, a mais recente primeiro).

**D4. Índice.** `V15` cria `(tenant_id, responsavel_id, status, prazo)` para "minhas atividades". A próxima migração passa a ser a `V16`.

**D5. Permissão.** A lista continua com `ATIVIDADE_VISUALIZAR`; o filtro de responsável não restringe quem vê o quê (todo usuário com a permissão já vê as atividades do escritório).

**Fora do escopo:** quadro por status no backend (o frontend agrupa a lista), contagem por status para o dashboard (HU do dashboard), equipes.

---

## 3. Contrato

```
GET /api/atividades?responsavel=eu|<id>&status=...&prioridade=...&clienteId=&processoId=&page=&size=&sort=
    200 | 400        ATIVIDADE_VISUALIZAR
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `atividade`
| Pacote | Classes |
|---|---|
| `dominio.modelo` | `FiltroAtividades` (responsável, status com padrão `PENDENTES`, prioridades) |
| `adaptador.entrada.web` | `AtividadeController.listar` (`responsavel`, `status`, `prioridade`) |
| `adaptador.saida.persistencia` | `JpaAtividadeRepositorio`: filtros e ordem padrão |

### Banco
- `V15__indice_atividade_responsavel.sql`.

---

## 5. Testes

- `FiltroAtividadesTest`: padrão pendentes e todas as prioridades; valores informados substituem o padrão.
- `MinhasAtividadesIT` (PostgreSQL real, 6 cenários): minhas (criadas e delegadas) e de outro usuário, ordem por prazo e prioridade e `sort` explícito, padrão pendentes e vários status, prioridade combinada, `400` e responsável de outro escritório.
- `AtividadesIT` (HU18) continua verde com a nova ordem padrão.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU21.
- `casos-de-teste.md`: CT116 a CT118.
- `especificacao-da-api.md`: filtros e ordem da lista de atividades.
- `modelo-de-dados.md`: índice da `V15` e a ordem das migrações.
- Backend: `CLAUDE.md`.

---

## 7. Situação (30/11/2026)
- Implementada na branch `feat/minhas-atividades`, a partir da `main` (`b5178e8`).
- `./mvnw verify` verde: 248 testes unitários/arquitetura e 232 de integração (`MinhasAtividadesIT` com 6).
