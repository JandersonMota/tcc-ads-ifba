# Plano de Implementação – HU17 (Processos do cliente)

> **Escopo:** MVP (TCC) · **Status:** Concluída (PR #30, `5b54c5c`) · **Criado em:** 29/11/2026 · **Atualizado em:** 29/11/2026

## 1. A história

> **HU17:** Como advogado, quero ver os processos de um cliente para ter a visão completa do atendimento. *(EP06, 2 pontos)*

**Critérios de aceitação** (escritos nesta HU, porque o backlog só tinha a história; decisões do autor em 29/11/2026, ver D1 e D2)
1. Dado que tenho `PROCESSO_VISUALIZAR`, quando consulto os processos de um cliente, então vejo os processos em que ele está vinculado (HU15), em todos os status, do cadastrado mais recente ao mais antigo, paginados.
2. A lista aceita os mesmos filtros e a mesma ordenação da lista de processos (`busca`, `status`, `sort`) e traz a mesma resposta.
3. Cliente sem processos → lista vazia; cliente desativado continua mostrando os processos dele.
4. Cliente inexistente ou de outro escritório → `404` (RN02).

**Requisitos relacionados:** RF13 (listar os processos de um cliente), RN02, RN12, Especificação da API.

**Ponto de partida:** HU16 na `main` (PR #29, `db6942a`).

---

## 2. Decisões

**D1. Cliente inexistente → `404`** *(decidido pelo autor em 29/11/2026)*. `404` (`/problemas/cliente-nao-encontrado`, o mesmo tipo do `GET /api/clientes/{id}`) distingue o cliente sem processos (lista vazia) do cliente errado. Desativado não é erro: a visão do atendimento continua disponível.

**D2. Mesma lista de `/api/processos`** *(decidido pelo autor em 29/11/2026)*. Mesma resposta (`ProcessoResponse`), paginação (20 por página), ordenação permitida e filtros `busca` e `status`, todos os status por padrão. O frontend reaproveita a tabela de processos na tela do cliente.

**D3. A rota fica no módulo `processo`.** O caminho é o da Especificação da API (`GET /api/clientes/{id}/processos`, `PROCESSO_VISUALIZAR`), mas quem responde é o `ProcessosDoClienteController` do módulo `processo`, dono do vínculo: o `cliente` continua sem depender do `processo` (a dependência segue `processo → cliente`, HU15). A existência do cliente é conferida pela `ClienteApi.resumos`, sem método novo.

**D4. Filtro por vínculo.** `FiltroProcessos` ganhou o `clienteId`; a consulta usa `isMember` sobre `clienteIds`, que vira uma subconsulta em `processo_cliente` e não repete processos. O índice `(tenant_id, cliente_id)` da `V12` já atende a consulta: não há migração nesta HU.

**Fora do escopo:** coluna "Cliente(s)" e busca por nome de cliente na lista de processos (wireframe §4), contagem de processos na lista de clientes.

---

## 3. Contrato

```
GET /api/clientes/{id}/processos?busca=&status=&page=&size=&sort=     200 | 400 | 404     PROCESSO_VISUALIZAR

resposta  igual a GET /api/processos: { content: [ProcessoResponse], page: { size, number, totalElements, totalPages } }
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `processo`
| Pacote | Classes |
|---|---|
| `dominio.modelo` | `FiltroProcessos` (`clienteId`, `doCliente`) |
| `aplicacao.consulta` | `ConsultarProcessosDoClienteCasoDeUso`, `ClienteNaoEncontradoException` |
| `adaptador.entrada.web` | `ProcessosDoClienteController`; `ProcessoController.comOrdenacaoPermitida` compartilhada |
| `adaptador.saida.persistencia` | `JpaProcessoRepositorio`: filtro por cliente vinculado |

### Banco
- Sem migração; a próxima continua sendo a `V14`.

---

## 5. Testes

- `ConsultarProcessosDoClienteCasoDeUsoTest`: filtro pelo cliente mantendo busca e status; cliente inexistente sem consultar processos.
- `ProcessosDoClienteIT` (PostgreSQL real, RLS, 5 cenários): só os processos do cliente, em todo status e do mais recente; processo com dois clientes; filtros `status` e `busca`; cliente sem processos e desativado; desvincular tira o processo da lista; `404` para inexistente e de outro escritório.
- `ControleDeAcessoIT`: a rota entra na tabela e no teste de `404`.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU17.
- `casos-de-teste.md`: CT106 a CT108.
- `especificacao-da-api.md`: seção "Processos do cliente (HU17)".
- `matriz-de-permissoes.md`: `PROCESSO_VISUALIZAR` inclui os processos do cliente.
- Backend: `CLAUDE.md`.

---

## 7. Situação (29/11/2026)
- Implementada na branch `feat/processos-do-cliente`, a partir da `main` (`db6942a`).
- `./mvnw verify` verde: 221 testes unitários/arquitetura e 202 de integração (`ProcessosDoClienteIT` com 5).
