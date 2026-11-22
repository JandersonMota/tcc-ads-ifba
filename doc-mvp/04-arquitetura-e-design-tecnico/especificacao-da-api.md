# Especificação da API REST

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 21/11/2026

A especificação definitiva é gerada a partir do código em **OpenAPI 3** com **SpringDoc OpenAPI 3.2.0** ([ADR-011](adrs.md#adr-011)): JSON em `/v3/api-docs` e interface **Swagger UI** em `/swagger-ui.html`, com autenticação Bearer (JWT). Essas rotas ficam disponíveis nos perfis `local` e `demo` e desativadas em produção. Este documento define convenções e o mapa de endpoints.

## 1. Convenções

| Item | Convenção |
|---|---|
| Base | `/api` |
| Formato | JSON, UTF-8 |
| Autenticação | `Authorization: Bearer <JWT>` (exceto cadastro e login) |
| Tenant | **Nunca** enviado pelo cliente; extraído do JWT. Campos `tenantId` em requisições são ignorados |
| Recursos | Substantivos em **português**, minúsculas, sem acentos, no plural e com hífen entre palavras (`/clientes`, `/processos`, `/contas-receber`); ações como verbo no infinitivo (`/delegar`, `/desativar`) |
| Campos JSON | Português, *camelCase* (`nomeEscritorio`, `numeroCnj`) |
| Paginação | `?page=0&size=20&sort=nome,asc` (nomes padrão do Spring Data, mantidos) |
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
  "instance": "/api/processos"
}
```

## 2. Endpoints

### Identidade e escritório
| Método | Caminho | Descrição | Permissão |
|---|---|---|---|
| POST | `/api/autenticacao/cadastro` | Cadastra escritório + proprietário | Pública |
| POST | `/api/autenticacao/login` | Autentica e retorna JWT | Pública |
| POST | `/api/autenticacao/sair` | Encerra sessão | Autenticado |
| GET | `/api/perfil` | Dados e permissões efetivas do usuário | Autenticado |
| GET/PUT | `/api/escritorio` | Dados do escritório | Proprietário |

### Usuários, grupos e permissões
| Método | Caminho | Permissão |
|---|---|---|
| GET/POST | `/api/usuarios` | `USUARIO_VISUALIZAR` / `USUARIO_GERENCIAR` |
| GET/PUT | `/api/usuarios/{id}` | `USUARIO_VISUALIZAR` / `USUARIO_GERENCIAR` |
| POST | `/api/usuarios/{id}/desativar` | `USUARIO_GERENCIAR` |
| GET/POST | `/api/grupos` | Proprietário |
| PUT/DELETE | `/api/grupos/{id}` | Proprietário |
| PUT | `/api/grupos/{id}/permissoes` | Proprietário |
| PUT | `/api/usuarios/{id}/permissoes` | Proprietário *(desejável)* |
| GET | `/api/permissoes` | Catálogo de permissões — Proprietário |

### Clientes
| Método | Caminho | Permissão |
|---|---|---|
| GET | `/api/clientes` | `CLIENTE_VISUALIZAR` |
| POST | `/api/clientes` | `CLIENTE_CRIAR` |
| GET | `/api/clientes/{id}` | `CLIENTE_VISUALIZAR` |
| PUT | `/api/clientes/{id}` | `CLIENTE_EDITAR` |
| DELETE | `/api/clientes/{id}` | `CLIENTE_EXCLUIR` |
| GET | `/api/clientes/{id}/processos` | `PROCESSO_VISUALIZAR` |

### Processos
| Método | Caminho | Permissão |
|---|---|---|
| GET/POST | `/api/processos` | `PROCESSO_VISUALIZAR` / `PROCESSO_CRIAR` |
| GET/PUT/DELETE | `/api/processos/{id}` | `PROCESSO_VISUALIZAR` / `PROCESSO_EDITAR` / `PROCESSO_EXCLUIR` |
| PUT | `/api/processos/{id}/clientes` | `PROCESSO_EDITAR` |
| PUT | `/api/processos/{id}/advogados` | `PROCESSO_EDITAR` |
| GET/POST | `/api/processos/{id}/partes` | `PROCESSO_VISUALIZAR` / `PROCESSO_EDITAR` |
| GET/POST | `/api/processos/{id}/movimentacoes` | `PROCESSO_VISUALIZAR` / `PROCESSO_EDITAR` |
| GET/POST | `/api/processos/{id}/prazos` | *a classificar* |
| GET/POST | `/api/processos/{id}/audiencias` | *a classificar* |

### Atividades
| Método | Caminho | Permissão |
|---|---|---|
| GET | `/api/atividades?responsavel=eu&status=&prioridade=` | `ATIVIDADE_VISUALIZAR` |
| POST | `/api/atividades` | `ATIVIDADE_CRIAR` |
| GET/PUT/DELETE | `/api/atividades/{id}` | `ATIVIDADE_VISUALIZAR` / `ATIVIDADE_EDITAR` / `ATIVIDADE_EXCLUIR` |
| POST | `/api/atividades/{id}/delegar` | `ATIVIDADE_DELEGAR` |
| POST | `/api/atividades/{id}/status` | `ATIVIDADE_EDITAR` ou responsável |

### Financeiro
| Método | Caminho | Permissão |
|---|---|---|
| GET/POST | `/api/financeiro/honorarios` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` |
| GET/POST | `/api/financeiro/contas-receber` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` |
| GET/POST | `/api/financeiro/contas-pagar` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` |
| POST | `/api/financeiro/contas-receber/{id}/pagamentos` | `FINANCEIRO_PAGAMENTO_REGISTRAR` |
| POST | `/api/financeiro/contas-pagar/{id}/pagamentos` | `FINANCEIRO_PAGAMENTO_REGISTRAR` |
| GET/POST | `/api/financeiro/receitas` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` |
| GET/POST | `/api/financeiro/despesas` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` |

### Dashboard, auditoria e dados
| Método | Caminho | Permissão |
|---|---|---|
| GET | `/api/painel` | `DASHBOARD_VISUALIZAR` (bloco financeiro exige `FINANCEIRO_VISUALIZAR`) |
| GET | `/api/auditoria?entidade=&usuario=&de=&ate=` | `AUDITORIA_VISUALIZAR` (padrão: proprietário) |
| POST | `/api/portabilidade/backups` | Proprietário *(desejável)* |
| POST | `/api/portabilidade/exportacoes` | Proprietário *(desejável)* |
| GET | `/api/portabilidade/{tarefaId}/download` | Proprietário *(desejável)* |

Catálogo completo de permissões e grupos padrão: [Matriz de Permissões](../10-seguranca-e-conformidade/matriz-de-permissoes.md).

## 3. Detalhamento

### `POST /api/autenticacao/cadastro` (HU05)

Pública. Cria o escritório no plano Free, os cinco grupos padrão e o usuário Proprietário, em uma única transação.

```json
{ "nomeEscritorio": "Silva Advogados", "nome": "Ana Silva", "email": "ana@silva.adv.br", "senha": "senha-forte-123" }
```

| Campo | Regra |
|---|---|
| `nomeEscritorio` | obrigatório, até 200 caracteres |
| `nome` | obrigatório, até 200 caracteres |
| `email` | obrigatório, formato válido, até 254 caracteres; gravado em minúsculas e único na plataforma |
| `senha` | obrigatória, 8 a 72 caracteres (limite do BCrypt) |

Campos extras (inclusive `tenantId`) são ignorados: o tenant é gerado pelo sistema ([ADR-013](adrs.md#adr-013)).

| Resposta | Quando |
|---|---|
| `201 Created`, `Location: /api/escritorio`, corpo `{ "escritorioId": "...", "usuarioId": "..." }` | cadastro válido (o token só vem no login, HU06) |
| `400` – Problem Details com a lista `campos` | dados inválidos |
| `409` – Problem Details, `type` `/problemas/email-ja-cadastrado` | e-mail já cadastrado (sem diferenciar maiúsculas/minúsculas) |

### `POST /api/autenticacao/login` (HU06)

Pública. Confere e-mail e senha e devolve o JWT ([ADR-014](adrs.md#adr-014)), que vai no cabeçalho `Authorization: Bearer <token>` das demais requisições.

```json
{ "email": "ana@silva.adv.br", "senha": "senha-forte-123" }
```

| Resposta | Quando |
|---|---|
| `200 OK`, corpo `{ "token": "<JWT>", "tipo": "Bearer", "expiraEm": 900 }` | credenciais válidas (`expiraEm` em segundos) |
| `400` – Problem Details com a lista `campos` | e-mail ou senha vazios, ou e-mail mal formado |
| `401` – Problem Details, `type` `/problemas/credenciais-invalidas`, "E-mail ou senha inválidos." | senha errada, e-mail inexistente ou usuário desativado (mesma resposta para os três) |
| `429` – Problem Details, `type` `/problemas/muitas-tentativas`, cabeçalho `Retry-After` (segundos) | 5 falhas do mesmo e-mail em 15 minutos: bloqueado por 15 minutos, mesmo com a senha certa |

Claims do token: `iss` (`juridora`), `sub` (ID do usuário), `tenant_id`, `proprietario`, `permissoes` (lista `RECURSO_ACAO`), `iat`, `exp` (15 minutos) e `jti`.

### `GET /api/perfil` (HU06)

Autenticado. Não recebe identificador: usuário e escritório vêm do token.

| Resposta | Quando |
|---|---|
| `200 OK`, corpo `{ "id", "nome", "email", "escritorioId", "proprietario", "permissoes": [...] }` | token válido; as permissões são lidas do banco, não do token |
| `401` – Problem Details, `type` `/problemas/nao-autenticado` | sem token; token expirado, adulterado, de outra chave ou de outro emissor; usuário desativado depois do login |

Toda rota sem regra explícita exige token (`401` sem ele); `403` (`/problemas/sem-permissao`) responde à falta de permissão (HU11).
