# Especificação da API REST

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 27/10/2026

A especificação definitiva é gerada a partir do código em **OpenAPI 3** com **SpringDoc OpenAPI 3.2.0** ([ADR-011](adrs.md#adr-011)): JSON em `/v3/api-docs` e interface **Swagger UI** em `/swagger-ui.html`, com autenticação Bearer (JWT). Essas rotas ficam disponíveis nos perfis `local` e `demo` e desativadas em produção. Este documento define convenções e o mapa de endpoints.

## 1. Convenções

| Item | Convenção |
|---|---|
| Base | `/api` |
| Formato | JSON, UTF-8 |
| Autenticação | `Authorization: Bearer <JWT>` (exceto cadastro e login) |
| Tenant | **Nunca** enviado pelo cliente; extraído do JWT. Campos `tenantId` em requisições são ignorados |
| Recursos | Substantivos no plural, em inglês (`/clients`, `/processes`) |
| Paginação | `?page=0&size=20&sort=nome,asc` |
| Datas | ISO-8601 (`2026-10-10`, `2026-10-10T14:00:00-03:00`) |
| Valores | Decimal em string ou número com 2 casas (`"1500.00"`) |
| Criação | `201 Created` + cabeçalho `Location` |
| Erros | **Problem Details** (RFC 9457) |

### Códigos de status

| Código | Quando |
|---|---|
| 200 / 201 / 204 | Sucesso |
| 400 | Dados inválidos |
| 401 | Sem token ou token inválido |
| 403 | Sem permissão |
| 404 | Inexistente **ou de outro escritório** |
| 409 | Conflito (ex.: número CNJ duplicado) |
| 422 | Regra de negócio violada (ex.: pagamento acima do saldo) |
| 429 | Muitas tentativas de login |

### Exemplo de erro
```json
{
  "type": "https://<dominio>/problems/numero-cnj-duplicado",
  "title": "Número CNJ já cadastrado",
  "status": 409,
  "detail": "Já existe um processo com o número 0001234-56.2026.8.05.0001.",
  "instance": "/api/processes"
}
```

## 2. Endpoints

### Identidade e escritório
| Método | Caminho | Descrição | Permissão |
|---|---|---|---|
| POST | `/api/auth/signup` | Cadastra escritório + proprietário | Pública |
| POST | `/api/auth/login` | Autentica e retorna JWT | Pública |
| POST | `/api/auth/logout` | Encerra sessão | Autenticado |
| GET | `/api/me` | Dados e permissões efetivas do usuário | Autenticado |
| GET/PUT | `/api/tenant` | Dados do escritório | Proprietário |

### Usuários, grupos e permissões
| Método | Caminho | Permissão |
|---|---|---|
| GET/POST | `/api/users` | `USUARIO_VISUALIZAR` / `USUARIO_GERENCIAR` |
| GET/PUT | `/api/users/{id}` | `USUARIO_VISUALIZAR` / `USUARIO_GERENCIAR` |
| POST | `/api/users/{id}/deactivate` | `USUARIO_GERENCIAR` |
| GET/POST | `/api/groups` | Proprietário |
| PUT/DELETE | `/api/groups/{id}` | Proprietário |
| PUT | `/api/groups/{id}/permissions` | Proprietário |
| PUT | `/api/users/{id}/permissions` | Proprietário *(desejável)* |
| GET | `/api/permissions` | Catálogo de permissões — Proprietário |

### Clientes
| Método | Caminho | Permissão |
|---|---|---|
| GET | `/api/clients` | `CLIENTE_VISUALIZAR` |
| POST | `/api/clients` | `CLIENTE_CRIAR` |
| GET | `/api/clients/{id}` | `CLIENTE_VISUALIZAR` |
| PUT | `/api/clients/{id}` | `CLIENTE_EDITAR` |
| DELETE | `/api/clients/{id}` | `CLIENTE_EXCLUIR` |
| GET | `/api/clients/{id}/processes` | `PROCESSO_VISUALIZAR` |

### Processos
| Método | Caminho | Permissão |
|---|---|---|
| GET/POST | `/api/processes` | `PROCESSO_VISUALIZAR` / `PROCESSO_CRIAR` |
| GET/PUT/DELETE | `/api/processes/{id}` | `PROCESSO_VISUALIZAR` / `PROCESSO_EDITAR` / `PROCESSO_EXCLUIR` |
| PUT | `/api/processes/{id}/clients` | `PROCESSO_EDITAR` |
| PUT | `/api/processes/{id}/lawyers` | `PROCESSO_EDITAR` |
| GET/POST | `/api/processes/{id}/parties` | `PROCESSO_VISUALIZAR` / `PROCESSO_EDITAR` |
| GET/POST | `/api/processes/{id}/movements` | `PROCESSO_VISUALIZAR` / `PROCESSO_EDITAR` |
| GET/POST | `/api/processes/{id}/deadlines` | *a classificar* |
| GET/POST | `/api/processes/{id}/hearings` | *a classificar* |

### Atividades
| Método | Caminho | Permissão |
|---|---|---|
| GET | `/api/activities?assignee=me&status=&priority=` | `ATIVIDADE_VISUALIZAR` |
| POST | `/api/activities` | `ATIVIDADE_CRIAR` |
| GET/PUT/DELETE | `/api/activities/{id}` | `ATIVIDADE_VISUALIZAR` / `ATIVIDADE_EDITAR` / `ATIVIDADE_EXCLUIR` |
| POST | `/api/activities/{id}/delegate` | `ATIVIDADE_DELEGAR` |
| POST | `/api/activities/{id}/status` | `ATIVIDADE_EDITAR` ou responsável |

### Financeiro
| Método | Caminho | Permissão |
|---|---|---|
| GET/POST | `/api/finance/fees` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` |
| GET/POST | `/api/finance/receivables` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` |
| GET/POST | `/api/finance/payables` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` |
| POST | `/api/finance/receivables/{id}/payments` | `FINANCEIRO_PAGAMENTO_REGISTRAR` |
| POST | `/api/finance/payables/{id}/payments` | `FINANCEIRO_PAGAMENTO_REGISTRAR` |
| GET/POST | `/api/finance/revenues` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` |
| GET/POST | `/api/finance/expenses` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` |

### Dashboard, auditoria e dados
| Método | Caminho | Permissão |
|---|---|---|
| GET | `/api/dashboard` | `DASHBOARD_VISUALIZAR` (bloco financeiro exige `FINANCEIRO_VISUALIZAR`) |
| GET | `/api/audit?entity=&user=&from=&to=` | `AUDITORIA_VISUALIZAR` (padrão: proprietário) |
| POST | `/api/data/backups` | Proprietário *(desejável)* |
| POST | `/api/data/exports` | Proprietário *(desejável)* |
| GET | `/api/data/{jobId}/download` | Proprietário *(desejável)* |

Catálogo completo de permissões e grupos padrão: [Matriz de Permissões](../10-seguranca-e-conformidade/matriz-de-permissoes.md).
