# Especificação da API REST

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 28/12/2026

A especificação definitiva é gerada a partir do código em **OpenAPI 3** com **SpringDoc OpenAPI 3.2.1** ([ADR-011](adrs.md#adr-011)): JSON em `/v3/api-docs` e interface **Swagger UI** em `/swagger-ui.html`, com autenticação Bearer (JWT). Elas só existem no perfil `local` e nos testes; sem perfil, como em produção, ficam desligadas ([ADR-011](adrs.md#adr-011)). Este documento define convenções e o mapa de endpoints.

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
| 410 | Não está mais disponível (arquivo de backup ou exportação expirado, HU35) |
| 413 | Arquivo grande demais (documentos, HU33) |
| 415 | Tipo de arquivo não aceito (documentos, HU33) |
| 422 | Regra de negócio violada (ex.: pagamento acima do saldo) |
| 429 | Muitas tentativas de login |

### Exemplo de erro
```json
{
  "type": "/problemas/numero-cnj-ja-cadastrado",
  "title": "Conflito com dado existente",
  "status": 409,
  "detail": "Já existe um processo com este número CNJ no escritório.",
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
| POST | `/api/autenticacao/renovar` | Troca o token válido por um novo (ADR-018) | Autenticado |
| GET | `/api/perfil` | Dados e permissões efetivas do usuário | Autenticado |
| GET | `/api/escritorio` | Dados, plano e limites do escritório do token (HU05) | Autenticado |
| PUT | `/api/escritorio` | Alterar o nome do escritório do token (HU05) | Proprietário |

### Usuários, grupos e permissões
| Método | Caminho | Permissão |
|---|---|---|
| GET/POST | `/api/usuarios` | `USUARIO_VISUALIZAR` / `USUARIO_CRIAR` |
| GET/PUT | `/api/usuarios/{id}` | `USUARIO_VISUALIZAR` / `USUARIO_EDITAR` |
| PUT | `/api/usuarios/{id}/grupo` | `USUARIO_GRUPO_TROCAR` (HU10: trocar o grupo) |
| POST | `/api/usuarios/{id}/desativar` | `USUARIO_DESATIVAR` |
| POST | `/api/usuarios/{id}/reativar` | `USUARIO_DESATIVAR` |
| GET | `/api/grupos` | `USUARIO_CRIAR`, `USUARIO_GRUPO_TROCAR` ou `USUARIO_PERMISSOES_CONFIGURAR` (escolher o grupo) |
| POST | `/api/grupos` | `USUARIO_PERMISSOES_CONFIGURAR` |
| GET/PUT/DELETE | `/api/grupos/{id}` | `USUARIO_PERMISSOES_CONFIGURAR` |
| PUT | `/api/grupos/{id}/permissoes` | `USUARIO_PERMISSOES_CONFIGURAR` |
| GET/PUT | `/api/usuarios/{id}/permissoes` | `USUARIO_PERMISSOES_CONFIGURAR` (HU30: permissões individuais) |
| GET | `/api/permissoes` | Catálogo de permissões — `USUARIO_PERMISSOES_CONFIGURAR` |

### Clientes
| Método | Caminho | Permissão |
|---|---|---|
| GET | `/api/clientes` | `CLIENTE_VISUALIZAR` |
| POST | `/api/clientes` | `CLIENTE_CRIAR` |
| GET | `/api/clientes/{id}` | `CLIENTE_VISUALIZAR` |
| PUT | `/api/clientes/{id}` | `CLIENTE_EDITAR` |
| POST | `/api/clientes/{id}/desativar` | `CLIENTE_EDITAR` (HU13) |
| POST | `/api/clientes/{id}/reativar` | `CLIENTE_EDITAR` (HU13) |
| DELETE | `/api/clientes/{id}` | `CLIENTE_EXCLUIR` |
| GET | `/api/clientes/{id}/processos` | `PROCESSO_VISUALIZAR` (HU17) |

### Processos
| Método | Caminho | Permissão |
|---|---|---|
| GET/POST | `/api/processos` | `PROCESSO_VISUALIZAR` / `PROCESSO_CRIAR` |
| GET/PUT/DELETE | `/api/processos/{id}` | `PROCESSO_VISUALIZAR` / `PROCESSO_EDITAR` / `PROCESSO_EXCLUIR` |
| POST | `/api/processos/{id}/suspender`, `/desativar`, `/reativar` | `PROCESSO_EDITAR` (HU14) |
| GET | `/api/processos/{id}/envolvidos` | `PROCESSO_VISUALIZAR` (HU15) |
| PUT | `/api/processos/{id}/clientes` | `PROCESSO_EDITAR` (HU15) |
| PUT | `/api/processos/{id}/advogados` | `PROCESSO_EDITAR` (HU15) |
| GET/POST | `/api/processos/{id}/partes` | `PROCESSO_VISUALIZAR` / `PROCESSO_EDITAR` (HU15) |
| PUT/DELETE | `/api/processos/{id}/partes/{parteId}` | `PROCESSO_EDITAR` (HU15) |
| GET/POST | `/api/processos/{id}/movimentacoes` | `PROCESSO_VISUALIZAR` / `PROCESSO_EDITAR` (HU16) |
| GET/PUT/DELETE | `/api/processos/{id}/movimentacoes/{movimentacaoId}` | `PROCESSO_VISUALIZAR` / `PROCESSO_EDITAR` (HU16) |
| GET/POST | `/api/processos/{id}/prazos` | `PROCESSO_VISUALIZAR` / `PROCESSO_EDITAR` (HU27) |
| GET/PUT/DELETE | `/api/processos/{id}/prazos/{prazoId}` | `PROCESSO_VISUALIZAR` / `PROCESSO_EDITAR` (HU27) |
| POST | `/api/processos/{id}/prazos/{prazoId}/cumprir`, `/cancelar`, `/reabrir` | `PROCESSO_EDITAR` (HU27) |
| GET/POST | `/api/processos/{id}/audiencias` | `PROCESSO_VISUALIZAR` / `PROCESSO_EDITAR` (HU27) |
| GET/PUT/DELETE | `/api/processos/{id}/audiencias/{audienciaId}` | `PROCESSO_VISUALIZAR` / `PROCESSO_EDITAR` (HU27) |
| POST | `/api/processos/{id}/audiencias/{audienciaId}/realizar`, `/cancelar`, `/reabrir` | `PROCESSO_EDITAR` (HU27) |

### Atividades
| Método | Caminho | Permissão |
|---|---|---|
| GET | `/api/atividades?responsavel=eu&equipe=minhas&status=&prioridade=&clienteId=&processoId=` | `ATIVIDADE_VISUALIZAR` (HU18, HU21, HU28) |
| POST | `/api/atividades` | `ATIVIDADE_CRIAR` (HU18) |
| GET/PUT/DELETE | `/api/atividades/{id}` | `ATIVIDADE_VISUALIZAR` / `ATIVIDADE_EDITAR` / `ATIVIDADE_EXCLUIR` (HU18) |
| POST | `/api/atividades/{id}/delegar` | `ATIVIDADE_DELEGAR` (HU19, HU28) |
| POST | `/api/atividades/{id}/assumir` | `ATIVIDADE_VISUALIZAR` e ser membro da equipe (HU28) |
| POST | `/api/atividades/{id}/iniciar`, `/concluir`, `/reabrir`, `/retomar`, `/bloquear`, `/desbloquear`, `/cancelar` | `ATIVIDADE_EDITAR` ou responsável (HU20) |
| GET | `/api/equipes`, `/api/equipes/{id}` | `ATIVIDADE_VISUALIZAR` (HU28) |
| POST | `/api/equipes` | `EQUIPE_CRIAR` (HU28) |
| PUT | `/api/equipes/{id}` | `EQUIPE_EDITAR` (HU28) |
| PUT | `/api/equipes/{id}/membros` | `EQUIPE_MEMBROS_DEFINIR` (HU28) |
| DELETE | `/api/equipes/{id}` | `EQUIPE_EXCLUIR` (HU28) |
| GET/POST | `/api/atividades/{id}/comentarios` | `ATIVIDADE_VISUALIZAR` (HU29) |
| GET | `/api/atividades/{id}/comentarios/{comentarioId}` | `ATIVIDADE_VISUALIZAR` (HU29) |
| GET | `/api/atividades/{id}/historico` | `ATIVIDADE_VISUALIZAR` (HU29) |

### Financeiro
| Método | Caminho | Permissão |
|---|---|---|
| GET/POST | `/api/financeiro/honorarios?clienteId=&processoId=&tipo=&contratoId=` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` (HU22) |
| GET/PUT/DELETE | `/api/financeiro/honorarios/{id}` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_EDITAR` / `FINANCEIRO_EXCLUIR` (HU22) |
| GET/POST | `/api/financeiro/contratos?clienteId=&processoId=&status=&vencido=` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` (HU31) |
| GET/PUT/DELETE | `/api/financeiro/contratos/{id}` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_EDITAR` / `FINANCEIRO_EXCLUIR` (HU31) |
| POST | `/api/financeiro/contratos/{id}/encerrar`, `/cancelar`, `/reabrir` | `FINANCEIRO_EDITAR` (HU31) |
| GET/POST | `/api/financeiro/contas-receber?status=&vencimentoDe=&vencimentoAte=&clienteId=&honorarioId=&categoriaId=&centroCustoId=&parcelamentoId=` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` (HU23, HU31) |
| GET/PUT/DELETE | `/api/financeiro/contas-receber/{id}` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_EDITAR` / `FINANCEIRO_EXCLUIR` (HU23) |
| POST | `/api/financeiro/contas-receber/{id}/cancelar` | `FINANCEIRO_EDITAR` (HU23) |
| PUT | `/api/financeiro/contas-receber/{id}/classificacao` | `FINANCEIRO_EDITAR` (HU31) |
| POST | `/api/financeiro/contas-receber/parcelamentos` | `FINANCEIRO_CRIAR` (HU31) |
| GET/DELETE | `/api/financeiro/contas-receber/parcelamentos/{id}` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_EXCLUIR` (HU31) |
| GET/POST | `/api/financeiro/contas-pagar?status=&vencimentoDe=&vencimentoAte=&busca=&categoriaId=&centroCustoId=&parcelamentoId=` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` (HU23, HU31) |
| GET/PUT/DELETE | `/api/financeiro/contas-pagar/{id}` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_EDITAR` / `FINANCEIRO_EXCLUIR` (HU23) |
| POST | `/api/financeiro/contas-pagar/{id}/cancelar` | `FINANCEIRO_EDITAR` (HU23) |
| PUT | `/api/financeiro/contas-pagar/{id}/classificacao` | `FINANCEIRO_EDITAR` (HU31) |
| POST | `/api/financeiro/contas-pagar/parcelamentos` | `FINANCEIRO_CRIAR` (HU31) |
| GET/DELETE | `/api/financeiro/contas-pagar/parcelamentos/{id}` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_EXCLUIR` (HU31) |
| GET/POST | `/api/financeiro/contas-receber/{id}/pagamentos` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_PAGAMENTO_REGISTRAR` (HU24) |
| DELETE | `/api/financeiro/contas-receber/{id}/pagamentos/{pagamentoId}` | `FINANCEIRO_PAGAMENTO_REGISTRAR` (HU24, estorno) |
| GET/POST | `/api/financeiro/contas-pagar/{id}/pagamentos` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_PAGAMENTO_REGISTRAR` (HU24) |
| DELETE | `/api/financeiro/contas-pagar/{id}/pagamentos/{pagamentoId}` | `FINANCEIRO_PAGAMENTO_REGISTRAR` (HU24, estorno) |
| GET/POST | `/api/financeiro/receitas?dataDe=&dataAte=&origem=&categoriaId=&centroCustoId=` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` (HU25, HU31) |
| GET/PUT/DELETE | `/api/financeiro/receitas/{id}` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_EDITAR` / `FINANCEIRO_EXCLUIR` (HU25) |
| GET/POST | `/api/financeiro/despesas?dataDe=&dataAte=&origem=&categoriaId=&centroCustoId=` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` (HU25, HU31) |
| GET/PUT/DELETE | `/api/financeiro/despesas/{id}` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_EDITAR` / `FINANCEIRO_EXCLUIR` (HU25) |
| GET/POST | `/api/financeiro/categorias?tipo=`, `/api/financeiro/centros-custo` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_CRIAR` (HU31) |
| GET/PUT/DELETE | `/api/financeiro/categorias/{id}`, `/api/financeiro/centros-custo/{id}` | `FINANCEIRO_VISUALIZAR` / `FINANCEIRO_EDITAR` / `FINANCEIRO_EXCLUIR` (HU31) |
| GET | `/api/financeiro/relatorios/fluxo-de-caixa?dataDe=&dataAte=&agrupamento=&formato=`, `/por-categoria?dataDe=&dataAte=&formato=`, `/por-centro-custo?dataDe=&dataAte=&formato=` | `FINANCEIRO_VISUALIZAR` (HU32) |

### Documentos
| Método | Caminho | Permissão |
|---|---|---|
| GET/POST | `/api/{dono}/{id}/documentos` (`POST` em multipart) | ver / editar o dono (HU33) |
| GET/DELETE | `/api/{dono}/{id}/documentos/{documentoId}` | ver / editar o dono (HU33) |
| GET | `/api/{dono}/{id}/documentos/{documentoId}/conteudo` | ver o dono (HU33) |

`{dono}` é `clientes` (`CLIENTE_VISUALIZAR` / `CLIENTE_EDITAR`), `processos` (`PROCESSO_*`), `atividades` (`ATIVIDADE_*`) ou `financeiro/contratos` (`FINANCEIRO_*`).

### Notificações
| Método | Caminho | Permissão |
|---|---|---|
| GET | `/api/notificacoes?lida=` | autenticado, só as suas (HU34) |
| GET | `/api/notificacoes/contagem` | autenticado (HU34) |
| GET/DELETE | `/api/notificacoes/{id}` | autenticado, só as suas (HU34) |
| POST | `/api/notificacoes/{id}/marcar-como-lida` | autenticado, só as suas (HU34) |
| POST | `/api/notificacoes/marcar-todas-como-lidas` | autenticado (HU34) |

### Dashboard, auditoria e dados
| Método | Caminho | Permissão |
|---|---|---|
| GET | `/api/painel?dataDe=&dataAte=` | `DASHBOARD_VISUALIZAR` (bloco financeiro exige `FINANCEIRO_VISUALIZAR`) (HU26) |
| GET | `/api/auditoria?entidade=&usuario=&de=&ate=` | `AUDITORIA_VISUALIZAR` (padrão: proprietário) |
| POST | `/api/portabilidade/backups` | Proprietário (HU35) |
| POST | `/api/portabilidade/exportacoes` | Proprietário (HU35) |
| GET | `/api/portabilidade/solicitacoes` | Proprietário (HU35) |
| GET | `/api/portabilidade/solicitacoes/{id}` | Proprietário (HU35) |
| GET | `/api/portabilidade/solicitacoes/{id}/arquivo` | Proprietário (HU35) |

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
| `401` – Problem Details, `type` `/problemas/nao-autenticado` | sem token; token expirado, adulterado, de outra chave, de outro emissor ou encerrado no logout; usuário desativado depois do login (vale para qualquer rota, HU08) |

### `GET /api/escritorio` (HU05)

Autenticado: qualquer usuário do escritório, como o perfil. Não recebe identificador: o escritório vem do token. É o endereço do `Location` devolvido pelo cadastro.

| Resposta | Quando |
|---|---|
| `200 OK`, corpo abaixo | token válido |
| `401` – Problem Details, `type` `/problemas/nao-autenticado` | sem token ou token inválido |

```json
{ "id": "…", "nome": "Silva & Souza Advogados", "plano": "FREE", "ativo": true,
  "cadastradoEm": "2026-11-21T14:00:00Z",
  "limites": { "usuariosAtivos": 2, "clientes": 50, "processos": 50, "armazenamentoBytes": 1073741824 } }
```

`limites` são os do plano (RN09, `juridora.planos.<plano>`): usuários ativos contando o proprietário, clientes e processos cadastrados (em qualquer situação) e o espaço dos documentos (HU33).

### `PUT /api/escritorio` (HU05)

Só o proprietário (`hasRole('PROPRIETARIO')`, RN04). Sem identificador: altera o escritório do token. Troca só o nome; plano e situação não mudam por aqui.

```json
{ "nome": "Silva & Souza Advogados" }
```

| Resposta | Quando |
|---|---|
| `200 OK`, corpo igual ao do `GET` | nome válido (espaços nas pontas são removidos); o mesmo nome responde `200` sem alterar nada |
| `400` – Problem Details | nome vazio ou com mais de 200 caracteres |
| `401` – Problem Details, `type` `/problemas/nao-autenticado` | sem token ou token inválido |
| `403` – Problem Details, `type` `/problemas/sem-permissao` | usuário que não é o proprietário |

A mudança entra na auditoria como `ESCRITORIO_ALTERADO` (entidade `ESCRITORIO`), com o nome antes e depois.

### `POST /api/autenticacao/sair` (HU07)

Autenticado, sem corpo. Encerra o token enviado no cabeçalho `Authorization` até ele expirar ([ADR-016](adrs.md#adr-016)). Outros logins do mesmo usuário continuam valendo.

| Resposta | Quando |
|---|---|
| `204 No Content` | token válido: a partir daqui ele responde `401` em qualquer rota |
| `401` – Problem Details, `type` `/problemas/nao-autenticado` | sem token, token inválido ou já encerrado |

### `POST /api/autenticacao/renovar`

Autenticado, sem corpo. Troca o token do cabeçalho `Authorization`, ainda válido, por um novo, sem pedir a senha ([ADR-018](adrs.md#adr-018)). O token usado é revogado (uso único) e o novo traz as permissões atuais. A sessão dura no máximo 12 horas desde o login (`juridora.seguranca.jwt.duracao-maxima-sessao`): perto do limite, o `expiraEm` vem menor que 900.

| Resposta | Quando |
|---|---|
| `200 OK`, corpo `{ "token": "<JWT>", "tipo": "Bearer", "expiraEm": 900 }` | token válido: o antigo passa a responder `401` |
| `401` – Problem Details, `type` `/problemas/nao-autenticado` | sem token, token inválido, encerrado ou já renovado, usuário desativado |
| `401` – Problem Details, `type` `/problemas/sessao-expirada` | a sessão chegou à duração máxima: é preciso entrar de novo |

### Gestão de usuários (HU08)

Usuário de outro escritório responde `404` (`/problemas/usuario-nao-encontrado`) em todas as operações. Ler exige `USUARIO_VISUALIZAR`; cadastrar, `USUARIO_CRIAR`; editar, `USUARIO_EDITAR`; trocar o grupo, `USUARIO_GRUPO_TROCAR`; desativar e reativar, `USUARIO_DESATIVAR` (sem a permissão: `403`). Até as V29/V30, todas eram `USUARIO_GERENCIAR`.

**`GET /api/usuarios?page=0&size=20&sort=nome,asc`**: página `{ "content": [...], "page": { "size", "number", "totalElements", "totalPages" } }`. Cada usuário vem como `{ "id", "nome", "email", "grupoId", "proprietario", "ativo" }`, ativos e desativados juntos. A ordenação aceita `nome`, `email` e `ativo` (outros campos são ignorados), e o tamanho máximo da página é 100.

**`GET /api/usuarios/{id}`**: `200` com o usuário.

**`POST /api/usuarios`**: a senha inicial é definida por quem cadastra, porque o MVP não envia e-mail.
```json
{ "nome": "Bruno Costa", "email": "bruno@silva.adv.br", "senha": "senha-inicial-123", "grupoId": "<GET /api/grupos>" }
```

| Resposta | Quando |
|---|---|
| `201 Created`, `Location: /api/usuarios/{id}`, corpo com o usuário | usuário criado ativo, nunca como proprietário |
| `400` – Problem Details com `campos` | dados inválidos (mesmas regras do cadastro, HU05) ou grupo que não é do escritório |
| `409` – `/problemas/email-ja-cadastrado` | e-mail já usado na plataforma |
| `422` – `/problemas/limite-do-plano` | o plano já tem o máximo de usuários ativos (Free: 2, contando o proprietário; RN09) |
| `422` – `/problemas/grupo-reservado-ao-proprietario` | o grupo escolhido é o Proprietário, reservado ao dono (HU10) |

**`PUT /api/usuarios/{id}`** com `{ "nome", "email" }`: `200` com o usuário. O e-mail é o login, então o login muda junto. Respostas de erro: `409` (e-mail já usado) e `403` (o cadastro do proprietário só é alterado por ele mesmo). O grupo é trocado pela rota abaixo.

**`PUT /api/usuarios/{id}/grupo`** com `{ "grupoId" }` (HU10): `200` com o usuário. As permissões do grupo novo valem na próxima renovação da sessão (em até 15 minutos) ou no próximo login, porque ficam no token (ADR-018). Escolher o grupo atual responde `200` sem mudar nada. Respostas de erro: `400` (grupo ausente ou que não é do escritório), `404` (usuário de outro escritório) e `422`:
- `/problemas/grupo-reservado-ao-proprietario`: o usuário é o proprietário, que não sai do grupo Proprietário, ou o grupo escolhido é o Proprietário;
- `/problemas/auto-troca-de-grupo`: ninguém troca o próprio grupo.

**`POST /api/usuarios/{id}/desativar`**: `204`, mesmo se o usuário já estava desativado. O usuário não entra mais, e os tokens que já tinha passam a receber `401` na próxima requisição; os registros dele permanecem (RN08). Erros `422`:
- `/problemas/proprietario-nao-desativavel`: o proprietário não pode ser desativado;
- `/problemas/auto-desativacao`: ninguém desativa a si mesmo.

**`POST /api/usuarios/{id}/reativar`**: `204`, mesmo se o usuário já estava ativo. Erro `422` (`/problemas/limite-do-plano`) quando o plano já está no limite. Os tokens emitidos antes da desativação continuam inválidos.

**`GET /api/grupos`**: `200` com `[{ "id", "nome", "padrao" }]`, em ordem de nome, com `USUARIO_CRIAR`, `USUARIO_GRUPO_TROCAR` ou `USUARIO_PERMISSOES_CONFIGURAR`.

### Grupos e permissões (HU09)

Criar, consultar, renomear, editar permissões e excluir grupos exigem `USUARIO_PERMISSOES_CONFIGURAR`, que nos grupos padrão só o Proprietário tem (até 16/12/2026, eram exclusivas do proprietário, `ROLE_PROPRIETARIO`). Sem ela, `403` (`/problemas/sem-permissao`), mesmo com todas as outras. Quem a tem sem ser o proprietário só dá ou tira permissões que tem: no `POST` e no `PUT /permissoes`, uma permissão que entra ou sai e falta a quem chama responde `403` ("Fora do seu alcance: …"), e as que ele não tem ficam onde estão. Grupo de outro escritório responde `404` (`/problemas/grupo-nao-encontrado`) em todas as operações.

**`GET /api/permissoes`**: `200` com o catálogo (`["CLIENTE_VISUALIZAR", ...]`), na ordem da Matriz de Permissões.

**`GET /api/grupos/{id}`**: `200` com `{ "id", "nome", "padrao", "permissoes": [...] }`, permissões na ordem do catálogo.

**`POST /api/grupos`** com `{ "nome": "Financeiro", "permissoes": ["FINANCEIRO_VISUALIZAR"] }` (permissões opcionais; o grupo pode nascer vazio):

| Resposta | Quando |
|---|---|
| `201 Created`, `Location: /api/grupos/{id}`, corpo com o grupo | grupo personalizado criado |
| `400` – Problem Details | nome vazio ou com mais de 50 caracteres, ou permissão fora do catálogo |
| `409` – `/problemas/grupo-ja-existe` | já existe grupo com o nome no escritório, sem diferenciar maiúsculas (inclusive os padrão) |

**`PUT /api/grupos/{id}`** com `{ "nome" }`: `200` com o grupo. Vale para grupos padrão e personalizados (o padrão continua com `padrao: true`). Grupo Proprietário: `422` (`/problemas/grupo-proprietario-protegido`). Nome repetido, inclusive o de outro grupo padrão: `409`.

**`PUT /api/grupos/{id}/permissoes`** com `{ "permissoes": [...] }`: substitui o conjunto inteiro (`[]` retira todas; sem o campo, `400`) e responde `200` com o grupo. Vale para grupos padrão e personalizados, exceto o Proprietário, que mantém todas as permissões (`422`, `/problemas/grupo-proprietario-protegido`). As permissões ficam no token, então a mudança chega aos usuários do grupo no próximo login, em até 15 minutos (ADR-014).

**`DELETE /api/grupos/{id}`**: `204`, para grupo padrão ou personalizado sem usuários (RN07). Erros `422`:
- `/problemas/grupo-proprietario-protegido`: o grupo Proprietário não é excluído (RN04);
- `/problemas/grupo-com-usuarios`: há usuários no grupo, inclusive desativados (eles mantêm o grupo e podem ser reativados).

### Permissões individuais (HU30)

Com `USUARIO_PERMISSOES_CONFIGURAR` (por padrão, só o proprietário). Quem configura só concede ou revoga o que tem e não altera as próprias exceções. Permissões efetivas = as do grupo + as concedidas − as revogadas (RN06); elas vão para a claim `permissoes` do token e para `GET /api/perfil`.

**`GET /api/usuarios/{id}/permissoes`**: `200` com as permissões do usuário, na ordem do catálogo.

```json
{ "usuarioId": "…", "grupoId": "…",
  "doGrupo": ["CLIENTE_VISUALIZAR", "PROCESSO_VISUALIZAR", "ATIVIDADE_VISUALIZAR", "ATIVIDADE_EDITAR", "USUARIO_VISUALIZAR", "DASHBOARD_VISUALIZAR"],
  "concedidas": ["FINANCEIRO_VISUALIZAR"],
  "revogadas": ["ATIVIDADE_EDITAR"],
  "efetivas": ["CLIENTE_VISUALIZAR", "PROCESSO_VISUALIZAR", "ATIVIDADE_VISUALIZAR", "FINANCEIRO_VISUALIZAR", "USUARIO_VISUALIZAR", "DASHBOARD_VISUALIZAR"] }
```

**`PUT /api/usuarios/{id}/permissoes`** com `{ "concedidas": [...], "revogadas": [...] }`: substitui as duas listas (`[]` limpa) e responde `200` no mesmo formato. Concedida que o grupo já dá ou revogada que ele não dá é aceita e guardada: continua valendo se o grupo do usuário mudar. A mudança chega ao usuário na próxima renovação da sessão (em até 15 minutos) ou no próximo login (como as do grupo). Gravar as mesmas listas não gera registro.

| Resposta | Quando |
|---|---|
| `400` | lista ausente, permissão fora do catálogo ou a mesma nas duas listas |
| `403` – `/problemas/sem-permissao` | quem chama não tem `USUARIO_PERMISSOES_CONFIGURAR`, ou uma permissão concedida ou revogada falta a ele ("Fora do seu alcance: …") |
| `404` – `/problemas/usuario-nao-encontrado` | usuário inexistente ou de outro escritório |
| `422` – `/problemas/permissoes-do-proprietario` | o usuário é o proprietário, que tem sempre todas as permissões (RN04) |
| `422` – `/problemas/auto-alteracao-de-permissoes` | o usuário é quem chama: ninguém altera as próprias exceções |

Auditoria: `USUARIO_PERMISSOES_ALTERADAS` na entidade `USUARIO`, com `concedidas` e `revogadas` antes e depois.

### Clientes (HU13)

Cliente de outro escritório responde `404` (`/problemas/cliente-nao-encontrado`) em todas as operações. Documento, CEP e telefones chegam com ou sem pontuação e voltam só com `[0-9A-Z]`; a máscara é do frontend.

```json
{ "tipo": "PF", "nome": "Ana Souza", "documento": "529.982.247-25",
  "nacionalidade": "brasileira", "estadoCivil": "CASADO", "profissao": "Engenheira",
  "email": "ana@exemplo.com", "telefones": ["(71) 99999-0000", "(71) 3333-4444"],
  "endereco": { "cep": "40000-000", "logradouro": "Av. Sete de Setembro", "numero": "100",
                "complemento": null, "bairro": "Centro", "cidade": "Salvador", "uf": "BA" } }
```

`tipo` (`PF` ou `PJ`), `nome` e `documento` são obrigatórios; o resto é opcional, e `endereco` pode ser omitido. `nacionalidade`, `estadoCivil` (`SOLTEIRO`, `CASADO`, `SEPARADO`, `DIVORCIADO`, `VIUVO` ou `UNIAO_ESTAVEL`) e `profissao` formam a qualificação das peças (CPC, art. 319, II) e são só de PF: enviados para PJ → `400`. `telefones` aceita até 5, com DDD; vazios e repetidos são descartados, e o primeiro é o principal. O documento é um CPF (PF) ou CNPJ (PJ, inclusive alfanumérico) com dígitos verificadores válidos. A resposta traz `{ "id", "tipo", "nome", "documento", "nacionalidade", "estadoCivil", "profissao", "email", "telefones", "endereco", "ativo", "cadastradoEm" }`, com `telefones` vazia e `endereco` nulo quando não informados.

**`GET /api/clientes?busca=&situacao=ATIVO&page=0&size=20&sort=nome,asc`**: página de clientes. `situacao` é `ATIVO` (padrão), `DESATIVADO` ou `TODOS`; `busca` procura o trecho no nome (sem diferenciar maiúsculas) ou no documento (com ou sem pontuação). A ordenação aceita `nome`, `tipo` e `documento`.

**`GET /api/clientes/{id}`**: `200` com o cliente, ativo ou desativado.

**`POST /api/clientes`**:

| Resposta | Quando |
|---|---|
| `201 Created`, `Location: /api/clientes/{id}`, corpo com o cliente | cliente criado ativo |
| `400` – Problem Details | dados inválidos (documento, e-mail, telefone, mais de 5 telefones, estado civil desconhecido, qualificação em PJ, CEP, UF, tipo ausente ou desconhecido) |
| `409` – `/problemas/documento-ja-cadastrado` | documento já usado por outro cliente do escritório, ativo ou desativado |
| `422` – `/problemas/limite-do-plano` | o escritório já tem o máximo de clientes do plano, ativos e desativados (Free: 50; RN09) |

**`PUT /api/clientes/{id}`** com o mesmo corpo: `200` com o cliente. Substitui o cadastro inteiro (campo opcional omitido fica vazio) e vale para cliente desativado. Erros: `400`, `404` e `409`.

**`POST /api/clientes/{id}/desativar`**: `204`, mesmo se já estava desativado. O cliente sai da lista padrão, mas continua consultável, editável e contando no limite do plano: só a exclusão libera vaga.

**`POST /api/clientes/{id}/reativar`**: `204`, mesmo se já estava ativo. Não confere o limite, porque o desativado já conta nele.

**`DELETE /api/clientes/{id}`**: `204`. Apaga o cliente de vez e libera o documento e a vaga no plano. Cliente vinculado a processo, em qualquer status, responde `422` (`/problemas/cliente-vinculado-a-processo`, RN13, HU15): desvincule-o ou desative-o.

### Processos (HU14)

Processo de outro escritório responde `404` (`/problemas/processo-nao-encontrado`) em todas as operações. O número CNJ chega com ou sem pontuação e volta formatado (`NNNNNNN-DD.AAAA.J.TR.OOOO`).

```json
{ "numeroCnj": "0001234-91.2026.8.05.0001", "comarca": "Salvador", "vara": "1ª Vara Cível",
  "classe": "Procedimento Comum Cível", "assunto": "Indenização por Dano Moral",
  "valorCausa": 15000.00, "dataDistribuicao": "2026-03-10" }
```

Só `numeroCnj` é obrigatório; o resto pode ser completado depois. O número precisa ter o dígito verificador certo e um segmento e tribunal que existam (RN11). O tribunal não é enviado: sai do `J.TR` do número (`8.05` → `TJBA`, `5.05` → `TRT5`, `4.01` → `TRF1`). `valorCausa` não é negativo e tem até 2 casas; `dataDistribuicao` não fica no futuro nem antes do ano do número. A resposta traz `{ "id", "numeroCnj", "tribunal", "comarca", "vara", "classe", "assunto", "valorCausa", "dataDistribuicao", "status", "cadastradoEm", "clientes" }`, com `status` `ATIVO`, `SUSPENSO` ou `DESATIVADO` e `clientes` com os clientes vinculados (HU15) resumidos, `[{ "id", "nome" }]` em ordem de nome, ativos e desativados (vazio se não houver).

**`GET /api/processos?busca=&status=&page=0&size=20&sort=cadastradoEm,desc`**: página de processos, de todos os status por padrão, do cadastrado mais recente ao mais antigo. `status` filtra um status; `busca` procura o trecho no número (com ou sem pontuação), na classe, no assunto ou no nome de um cliente vinculado (sem diferenciar maiúsculas; o módulo `cliente` resolve o nome em IDs, sem JOIN entre módulos). A ordenação aceita `numeroCnj`, `tribunal`, `status`, `dataDistribuicao` e `cadastradoEm`.

**`GET /api/processos/{id}`**: `200` com o processo, em qualquer status.

**`POST /api/processos`**:

| Resposta | Quando |
|---|---|
| `201 Created`, `Location: /api/processos/{id}`, corpo com o processo | processo criado ativo |
| `400` – Problem Details | número ausente, fora do formato, com dígito verificador errado, de tribunal inexistente ou de ano futuro; valor negativo ou com mais de 2 casas; data no futuro ou antes do ano do número |
| `409` – `/problemas/numero-cnj-ja-cadastrado` | número já usado por outro processo do escritório, em qualquer status |
| `422` – `/problemas/limite-do-plano` | o escritório já tem o máximo de processos do plano, em qualquer status (Free: 50; RN09) |

**`PUT /api/processos/{id}`** com o mesmo corpo: `200` com o processo. Substitui os dados inteiros (campo opcional omitido fica vazio), inclusive o número, e vale em qualquer status; o status não muda. Erros: `400`, `404` e `409`.

**`POST /api/processos/{id}/suspender`**, **`/desativar`** e **`/reativar`** (volta para `ATIVO`, de suspenso ou de desativado): `204`, mesmo se o processo já estava no status pedido. Não conferem o limite, porque todo processo já conta nele.

**`DELETE /api/processos/{id}`**: `204`. Apaga o processo de vez, com os vínculos e as partes (HU15), e libera o número e a vaga no plano.

### Envolvidos do processo (HU15)

Clientes, advogados responsáveis e partes (RN12). Valem para processo em qualquer status; processo de outro escritório responde `404` (`/problemas/processo-nao-encontrado`) em todas as rotas. Ler exige `PROCESSO_VISUALIZAR`; mudar, `PROCESSO_EDITAR`. Nenhum envolvido é obrigatório, e o processo tem até 50 de cada.

**`GET /api/processos/{id}/envolvidos`**: `200` com os três grupos. Clientes e advogados em ordem de nome; partes por polo (`ATIVO`, `PASSIVO`, `TERCEIRO`) e nome. Desativado continua aparecendo, com `ativo: false`.

```json
{ "clientes":  [ { "id": "…", "tipo": "PF", "nome": "Ana Souza", "documento": "52998224725", "ativo": true } ],
  "advogados": [ { "id": "…", "nome": "Helena", "email": "helena@exemplo.com", "ativo": true } ],
  "partes":    [ { "id": "…", "nome": "Ana Souza", "tipoPessoa": "PF", "documento": "52998224725", "polo": "ATIVO" },
                 { "id": "…", "nome": "Banco Exemplo S.A.", "tipoPessoa": "PJ", "documento": null, "polo": "PASSIVO" } ] }
```

**`PUT /api/processos/{id}/clientes`** com `{ "clienteIds": [...] }`: substitui o conjunto inteiro (`[]` desvincula todos; IDs repetidos contam uma vez) e responde `200` com os clientes vinculados. **`PUT /api/processos/{id}/advogados`** com `{ "advogadoIds": [...] }`: o mesmo para os usuários responsáveis, de qualquer grupo.

| Resposta | Quando |
|---|---|
| `400` – Problem Details | campo ausente, item vazio ou ID inválido; mais de 50 |
| `422` – `/problemas/cliente-nao-vinculavel` | cliente novo desativado, inexistente ou de outro escritório; quem já estava vinculado continua, mesmo desativado |
| `422` – `/problemas/advogado-nao-vinculavel` | usuário novo desativado, inexistente ou de outro escritório; quem já era responsável continua |

**`GET /api/processos/{id}/partes`**: `200` com as partes, na mesma ordem dos envolvidos. **`POST /api/processos/{id}/partes`** com `{ "nome", "tipoPessoa", "documento", "polo" }`: `201`, `Location: /api/processos/{id}/partes/{parteId}`. **`PUT /api/processos/{id}/partes/{parteId}`** com o mesmo corpo: `200`, substitui os dados inteiros. **`DELETE /api/processos/{id}/partes/{parteId}`**: `204`. Parte de outro processo: `404` (`/problemas/parte-nao-encontrada`).

Nome (até 200), `tipoPessoa` (`PF` ou `PJ`) e `polo` são obrigatórios. O documento é opcional; quando vem, com ou sem pontuação, é um CPF (PF) ou CNPJ (PJ, inclusive alfanumérico) válido e volta sem pontuação. Erros: `400` (dado ausente ou inválido) e `409` (`/problemas/documento-da-parte-repetido`, documento de outra parte do mesmo processo; em outro processo é permitido).

### Movimentações do processo (HU16)

A linha do tempo do processo (RF15). No MVP toda movimentação é manual (RN14). Ler vale em qualquer status, com `PROCESSO_VISUALIZAR`; registrar, editar e remover exigem `PROCESSO_EDITAR` e processo ativo. Processo de outro escritório responde `404` (`/problemas/processo-nao-encontrado`) em todas as rotas.

**`GET /api/processos/{id}/movimentacoes`**: `200` com a página (20 por padrão), da data mais recente para a mais antiga; na mesma data, a registrada por último vem antes. A ordem é fixa: `sort` é ignorado. **`GET .../movimentacoes/{movimentacaoId}`**: `200` com uma movimentação.

```json
{ "content": [ { "id": "…", "data": "2026-08-20", "descricao": "Sentença publicada", "origem": "MANUAL",
    "registradaPor": "…", "registradaEm": "2026-08-20T17:41:03.112Z" } ],
  "page": { "size": 20, "number": 0, "totalElements": 1, "totalPages": 1 } }
```

**`POST /api/processos/{id}/movimentacoes`** com `{ "data": "2026-08-20", "descricao": "Sentença publicada" }`: `201`, `Location: /api/processos/{id}/movimentacoes/{movimentacaoId}`. **`PUT .../movimentacoes/{movimentacaoId}`** com o mesmo corpo: `200`, substitui a data e a descrição. **`DELETE .../movimentacoes/{movimentacaoId}`**: `204`, remove de vez.

| Resposta | Quando |
|---|---|
| `400` – Problem Details | data ausente, inválida, no futuro (fuso `America/Sao_Paulo`) ou antes do ano do número CNJ; descrição vazia ou com mais de 2.000 caracteres |
| `404` – `/problemas/movimentacao-nao-encontrada` | movimentação inexistente ou de outro processo |
| `422` – `/problemas/processo-nao-ativo` | processo suspenso ou desativado (no `POST`, `PUT` e `DELETE`); reative-o para continuar |

Excluir o processo leva as movimentações. Na auditoria do processo: `MOVIMENTACAO_REGISTRADA`, `MOVIMENTACAO_ALTERADA` (só os campos que mudaram) e `MOVIMENTACAO_REMOVIDA`, sempre com o `movimentacaoId`.

### Prazos e audiências do processo (HU27)

Prazos (RF16) e audiências (RF17) do processo, entidades do agregado processo. Ler vale em qualquer status, com `PROCESSO_VISUALIZAR`; o resto exige `PROCESSO_EDITAR`. Agendar, editar e reabrir exigem processo ativo; cumprir, cancelar, realizar e remover valem em qualquer status. O responsável é um usuário ativo do escritório; sem informar, é quem agenda (na edição, mantém o atual). Processo de outro escritório responde `404` em todas as rotas.

**`GET /api/processos/{id}/prazos?status=`**: `200` com a lista (sem paginação), da data final mais próxima; `status` aceita vários valores. `vencido` é calculado: pendente com a data final antes de hoje (fuso `America/Sao_Paulo`). **`GET .../prazos/{prazoId}`**: `200` com um prazo.

```json
[ { "id": "…", "processoId": "…", "descricao": "Apresentar contestação", "responsavelId": "…",
    "dataInicio": "2026-12-01", "dataFim": "2026-12-16", "prioridade": "ALTA", "status": "PENDENTE",
    "vencido": false } ]
```

**`POST /api/processos/{id}/prazos`** com `{ "descricao", "dataFim", "dataInicio"?, "prioridade"? (BAIXA, MEDIA, ALTA; padrão MEDIA), "responsavelId"? }`: `201` `PENDENTE`. **`PUT .../prazos/{prazoId}`**: `200`, substitui os dados do prazo pendente. **`POST .../prazos/{prazoId}/cumprir`**, **`/cancelar`** (de `PENDENTE`) e **`/reabrir`** (de `CUMPRIDO` ou `CANCELADO`): `200`; a ação cujo destino já é o status atual não muda nada. **`DELETE .../prazos/{prazoId}`**: `204`.

**`GET /api/processos/{id}/audiencias?status=`**: `200` com a lista, por data e hora. **`POST /api/processos/{id}/audiencias`** com `{ "tipo" (CONCILIACAO, MEDIACAO, INSTRUCAO, JULGAMENTO, INSTRUCAO_E_JULGAMENTO, UNA, JUSTIFICACAO, OUTRA), "dataHora" (ISO 8601 com fuso), "local"?, "responsavelId"?, "observacoes"? }`: `201` `AGENDADA`. **`PUT .../audiencias/{audienciaId}`**: `200`, substitui os dados da agendada (redesignar é mudar `dataHora`). **`POST .../realizar`** (só depois da data e hora), **`/cancelar`** e **`/reabrir`**: `200`. **`DELETE`**: `204`. A resposta traz `dataHora` no fuso do escritório.

| Resposta | Quando |
|---|---|
| `400` – Problem Details | descrição vazia ou com mais de 500 caracteres; data final ausente; data inicial depois da final; tipo ou data e hora ausentes; local acima de 300 ou observações acima de 2.000 caracteres; valor de enum desconhecido |
| `404` – `/problemas/prazo-nao-encontrado`, `/problemas/audiencia-nao-encontrada` | item inexistente ou de outro processo |
| `422` – `/problemas/processo-nao-ativo` | agendar, editar ou reabrir em processo suspenso ou desativado |
| `422` – `/problemas/prazo-finalizado`, `/problemas/audiencia-finalizada` | editar prazo cumprido ou cancelado, audiência realizada ou cancelada |
| `422` – `/problemas/transicao-de-status-invalida` | ação fora do fluxo (cumprir prazo cancelado, cancelar audiência realizada) ou realizar audiência que ainda não aconteceu |
| `422` – `/problemas/responsavel-nao-vinculavel` | responsável novo inexistente no escritório ou desativado |

Até 500 prazos e 500 audiências por processo. Excluir o processo leva prazos e audiências. Na auditoria do processo: `PRAZO_REGISTRADO`, `PRAZO_ALTERADO`, `PRAZO_STATUS_ALTERADO`, `PRAZO_REMOVIDO`, `AUDIENCIA_AGENDADA`, `AUDIENCIA_ALTERADA`, `AUDIENCIA_STATUS_ALTERADO` e `AUDIENCIA_REMOVIDA`, com o `prazoId` ou `audienciaId`.

### Processos do cliente (HU17)

**`GET /api/clientes/{id}/processos`** com `PROCESSO_VISUALIZAR`: `200` com os processos em que o cliente está vinculado (RF13), na mesma resposta, paginação, ordenação (`sort`) e filtros (`busca`, `status`) de `GET /api/processos`; todos os status por padrão, do cadastrado mais recente ao mais antigo. Cliente sem processos: lista vazia; cliente desativado continua listando. Cliente inexistente ou de outro escritório: `404` (`/problemas/cliente-nao-encontrado`); `status` desconhecido: `400`. A rota fica sob o cliente, mas é respondida pelo módulo `processo`, dono do vínculo.

### Atividades (HU18)

Atividades do escritório (RF18). Atividade de outro escritório responde `404` (`/problemas/atividade-nao-encontrada`) e nunca aparece na lista.

**`POST /api/atividades`** com `ATIVIDADE_CRIAR`: `201`, `Location: /api/atividades/{id}`. Nasce `A_FAZER`, com quem criou como responsável (delegar é a HU19).

```json
{ "titulo": "Protocolar contestação", "descricao": "Prazo de 15 dias", "tipo": "Petição",
  "prioridade": "ALTA", "prazo": "2026-12-05", "clienteId": "…", "processoId": "…" }
```

Só o título é obrigatório (até 200). Descrição até 5.000, tipo em texto livre até 60, `prioridade` `ALTA`, `MEDIA` (padrão) ou `BAIXA`, prazo em qualquer data. Cliente e processo são opcionais e independentes: o cliente não precisa estar vinculado ao processo.

**`PUT /api/atividades/{id}`** com `ATIVIDADE_EDITAR` e o mesmo corpo: `200`, substitui os dados inteiros (cliente ou processo ausente desvincula). Status e responsável não mudam aqui. **`DELETE /api/atividades/{id}`** com `ATIVIDADE_EXCLUIR`: `204`, exclui de vez.

**`GET /api/atividades`** com `ATIVIDADE_VISUALIZAR`: `200` com a página (20 por padrão). Filtros opcionais, combináveis (HU18, HU21):
- `responsavel=eu` (o usuário do token: "minhas atividades") ou `responsavel=<id>` (outro usuário do escritório);
- `status`, com um ou mais valores (`status=A_FAZER&status=EM_ANDAMENTO` ou `status=A_FAZER,EM_ANDAMENTO`); **sem `status`, só as pendentes** (`A_FAZER`, `EM_ANDAMENTO`, `REFAZER`, `BLOQUEADA`);
- `prioridade`, com um ou mais valores; sem ela, todas;
- `clienteId` e `processoId`.

Ordem padrão: prazo mais próximo primeiro, sem prazo no fim; no mesmo prazo, `ALTA`, `MEDIA`, `BAIXA`; depois a criada mais recente. `sort` (`titulo`, `prazo`, `criadaEm`) substitui essa ordem. `responsavel` que não é `eu` nem UUID, ou `status`/`prioridade` desconhecidos: `400`. **`GET /api/atividades/{id}`**: `200`.

```json
{ "id": "…", "titulo": "Protocolar contestação", "descricao": "Prazo de 15 dias", "tipo": "Petição",
  "status": "A_FAZER", "prioridade": "ALTA", "prazo": "2026-12-05", "clienteId": "…", "processoId": "…",
  "responsavelId": "…", "criadaPor": "…", "criadaEm": "2026-11-29T18:02:11.204Z", "atualizadaEm": "…" }
```

| Resposta | Quando |
|---|---|
| `400` – Problem Details | título ausente ou longo; prioridade desconhecida; prazo ou ID inválido |
| `422` – `/problemas/cliente-nao-vinculavel` | cliente novo desativado, inexistente ou de outro escritório; quem já estava vinculado continua |
| `422` – `/problemas/processo-nao-vinculavel` | processo novo desativado, inexistente ou de outro escritório; suspenso entra |

Excluir o cliente ou o processo tira o vínculo das atividades, que continuam (alguns instantes depois, porque roda após o commit). Na auditoria (entidade `ATIVIDADE`): `ATIVIDADE_CRIADA`, `ATIVIDADE_ALTERADA` (só os campos que mudaram) e `ATIVIDADE_EXCLUIDA`.

### Delegar atividade (HU19)

**`POST /api/atividades/{id}/delegar`** com `ATIVIDADE_DELEGAR` e `{ "responsavelId": "…" }`: `200` com a atividade e o novo responsável; o status não muda. Nos grupos padrão, delegam o Proprietário, o Gerente e o Advogado; o Estagiário e o Usuário recebem `403` (RN16, Matriz de Permissões). O novo responsável é qualquer usuário ativo do escritório, de qualquer grupo. Delegar a quem já é o responsável responde `200` sem mudar nada.

| Resposta | Quando |
|---|---|
| `400` – Problem Details | `responsavelId` ausente ou inválido |
| `404` – `/problemas/atividade-nao-encontrada` | atividade inexistente ou de outro escritório |
| `422` – `/problemas/responsavel-nao-delegavel` | usuário desativado, inexistente ou de outro escritório |
| `422` – `/problemas/atividade-finalizada` | atividade concluída (reabra antes, HU20) ou cancelada |

Publica `AtividadeDelegadaEvent` (notificação do RN17, HU34) e registra `ATIVIDADE_DELEGADA` na auditoria, com o `responsavelId` antes e depois (e o `equipeId`, quando a delegação envolve uma equipe, HU28).

### Equipes e delegação a equipes (HU28)

**Equipes.** `GET /api/equipes` (em ordem de nome) e `GET /api/equipes/{id}` com `ATIVIDADE_VISUALIZAR`; `POST /api/equipes` (`201`) com `EQUIPE_CRIAR`; `PUT /api/equipes/{id}` com `EQUIPE_EDITAR`; `PUT /api/equipes/{id}/membros` com `EQUIPE_MEMBROS_DEFINIR`; `DELETE /api/equipes/{id}` (`204`) com `EQUIPE_EXCLUIR` (até as V29/V30, todas eram `EQUIPE_GERENCIAR`).

```json
POST /api/equipes
{ "nome": "Equipe Trabalhista", "descricao": "Varas do trabalho", "membroIds": ["…"] }

200/201
{ "id": "…", "nome": "Equipe Trabalhista", "descricao": "Varas do trabalho",
  "membros": [ { "id": "…", "nome": "Helena", "email": "…", "ativo": true } ],
  "criadaEm": "…", "atualizadaEm": "…" }
```

`PUT /{id}` recebe `{ nome, descricao }`; `PUT /{id}/membros` recebe `{ "membroIds": [...] }` com o conjunto inteiro (`[]` retira todos). Quem sai continua responsável pelas atividades que já assumiu.

| Resposta | Quando |
|---|---|
| `400` | nome vazio ou acima de 100 caracteres, descrição acima de 500, lista de membros ausente (no `PUT /membros`), com item vazio ou acima de 100 |
| `404` – `/problemas/equipe-nao-encontrada` | equipe inexistente ou de outro escritório |
| `409` – `/problemas/equipe-ja-existe` | nome já usado no escritório, sem diferenciar maiúsculas |
| `422` – `/problemas/membro-nao-vinculavel` | membro novo desativado, inexistente ou de outro escritório; quem já era membro continua |
| `422` – `/problemas/equipe-com-atividades-na-fila` | excluir equipe com atividade na fila (sem responsável); as já assumidas perdem a equipe |

**Delegar a equipe.** `POST /api/atividades/{id}/delegar` aceita `{ "responsavelId", "equipeId" }`, ao menos um (`400` sem nenhum):

| Corpo | Resultado |
|---|---|
| só `responsavelId` | o usuário é o responsável; a atividade sai da equipe (HU19) |
| só `equipeId` | a atividade vai para a fila da equipe: `responsavelId = null` |
| os dois | o usuário, membro da equipe, é o responsável dentro dela |

Respostas a mais: `422` `/problemas/equipe-nao-delegavel` (equipe inexistente, de outro escritório ou sem membro ativo) e `422` `/problemas/responsavel-fora-da-equipe`.

**Assumir.** `POST /api/atividades/{id}/assumir`, sem corpo, com `ATIVIDADE_VISUALIZAR`: um membro da equipe assume a atividade da fila e vira o responsável; ela continua na equipe. Assumir a que já é sua responde `200` sem mudar nada. Quem não é membro → `403` `/problemas/sem-permissao`; atividade sem equipe ou que já tem responsável → `422` `/problemas/atividade-nao-assumivel`; concluída ou cancelada → `422` `/problemas/atividade-finalizada`; de outro escritório → `404`.

**Filtros da lista.** `equipe=<id>` (atividades da equipe), `equipe=minhas` (das equipes de que o usuário é membro) e `responsavel=nenhum` (só as que estão na fila). A fila das minhas equipes é `equipe=minhas&responsavel=nenhum`. A atividade passa a ter `equipeId` na resposta.

Auditoria: entidade `EQUIPE` com `EQUIPE_CRIADA`, `EQUIPE_ALTERADA` (só os campos que mudaram), `EQUIPE_MEMBROS_ALTERADOS` e `EQUIPE_EXCLUIDA`; na atividade, `ATIVIDADE_ASSUMIDA` (pelo membro que assumiu).

### Comentários e histórico da atividade (HU29)

**Comentários.** `GET /api/atividades/{id}/comentarios` (paginado, do mais antigo para o mais recente; `sort` ignorado), `GET /{comentarioId}` e `POST` com `{ "texto": "…" }` (`201`, `Location`), todos com `ATIVIDADE_VISUALIZAR`, em qualquer status da atividade. O comentário é imutável: não há `PUT` nem `DELETE`; sai junto com a atividade.

```json
201
{ "id": "…", "atividadeId": "…", "texto": "Documentos recebidos.", "autorId": "…", "criadoEm": "…" }
```

| Resposta | Quando |
|---|---|
| `400` | texto ausente, vazio ou acima de 5.000 caracteres |
| `404` – `/problemas/atividade-nao-encontrada` | atividade inexistente ou de outro escritório |
| `404` – `/problemas/comentario-nao-encontrado` | comentário inexistente ou de outra atividade |

Publica `AtividadeComentadaEvent` (notificação ao responsável, HU34) e registra `ATIVIDADE_COMENTADA` na auditoria (`depois`: `comentarioId` e `texto`).

**Histórico.** `GET /api/atividades/{id}/historico` com `ATIVIDADE_VISUALIZAR` (sem precisar de `AUDITORIA_VISUALIZAR`): os registros de auditoria da atividade (entidade `ATIVIDADE`), do mais recente para o mais antigo, no mesmo formato de `GET /api/auditoria` (`usuarioId`, `acao`, `ocorridoEm`, `antes`, `depois`). Inclui criação, edição, delegação, assumir, mudança de status e comentários. Respondida pelo módulo `auditoria`, que confere a atividade pela `AtividadeApi.existe` (`404` `/problemas/atividade-nao-encontrada`). Como a auditoria grava logo depois do commit, uma mudança pode levar alguns instantes para aparecer. A atividade excluída não tem histórico por esta rota (`404`); os registros continuam em `GET /api/auditoria`.

### Status da atividade (HU20)

Uma rota por ação do diagrama de estados (RN15), todas `POST` sem corpo, respondendo `200` com a atividade. Pode o responsável pela atividade ou quem tem `ATIVIDADE_EDITAR`; sem nenhum dos dois, `403`. Ser responsável não libera editar, delegar nem excluir.

| Ação | De | Para |
|---|---|---|
| `/api/atividades/{id}/iniciar` | `A_FAZER` | `EM_ANDAMENTO` |
| `/concluir` | `EM_ANDAMENTO` | `CONCLUIDA` |
| `/reabrir` | `CONCLUIDA` | `REFAZER` |
| `/retomar` | `REFAZER` | `EM_ANDAMENTO` |
| `/bloquear` | `A_FAZER`, `EM_ANDAMENTO`, `REFAZER` | `BLOQUEADA` (guarda o status em `statusAnterior`) |
| `/desbloquear` | `BLOQUEADA` | o `statusAnterior` (que volta a `null`) |
| `/cancelar` | `A_FAZER`, `EM_ANDAMENTO`, `REFAZER`, `BLOQUEADA` | `CANCELADA` (final) |

Pedir a ação cujo destino já é o status atual (ex.: concluir uma concluída) responde `200` sem mudar nada. Atividade `CONCLUIDA` ou `CANCELADA` não é editada (`PUT`) nem delegada: `422` (`/problemas/atividade-finalizada`); reabrir libera a concluída, e excluir continua valendo.

| Resposta | Quando |
|---|---|
| `403` – `/problemas/sem-permissao` | sem `ATIVIDADE_EDITAR` e sem ser o responsável (também para atividade de outro escritório) |
| `404` – `/problemas/atividade-nao-encontrada` | com a permissão, atividade inexistente ou de outro escritório |
| `422` – `/problemas/transicao-de-status-invalida` | ação que não vale para o status atual (ex.: retomar uma cancelada) |

Na auditoria: `ATIVIDADE_STATUS_ALTERADO`, com `{ status }` antes e `{ status, acao }` depois.

### Honorários (HU22)

Honorários combinados com os clientes nos processos (RF25). Honorário de outro escritório responde `404` (`/problemas/honorario-nao-encontrado`) e nunca aparece na lista.

**`POST /api/financeiro/honorarios`** com `FINANCEIRO_CRIAR`: `201`, `Location: /api/financeiro/honorarios/{id}`.

```json
{ "clienteId": "…", "processoId": "…", "tipo": "PARCELADO", "valor": 4500.00,
  "descricao": "Ação trabalhista: 3 parcelas mensais", "contratoId": null }
```

`contratoId` (HU31) é opcional: contrato vigente do mesmo cliente (e do mesmo processo, se o contrato tiver um), com os honorários dele somando até o valor do contrato; nulo deixa o honorário sem contrato (no `PUT`, tira-o do contrato). Ver "Contratos (HU31)".

Cliente (quem paga) e processo obrigatórios; o processo precisa ter o cliente entre os seus (HU15). `tipo` é `FIXO`, `PARCELADO` ou `POR_ETAPA`; `valor` é o total combinado, maior que zero, com até duas casas decimais (RN22; número ou texto, ex.: `4500`, `4500.5`, `"4500.50"`); descrição obrigatória, até 500. As parcelas e etapas, com vencimento, são contas a receber (HU23).

**`PUT /api/financeiro/honorarios/{id}`** com `FINANCEIRO_EDITAR` e o mesmo corpo: `200`, substitui os dados inteiros; cliente e processo continuam obrigatórios. **`DELETE /api/financeiro/honorarios/{id}`** com `FINANCEIRO_EXCLUIR`: `204`, exclui de vez.

**`GET /api/financeiro/honorarios`** com `FINANCEIRO_VISUALIZAR`: `200` com a página (20 por padrão), do registrado mais recente para o mais antigo; filtros `clienteId`, `processoId`, `tipo` e `contratoId` (HU31); `sort` aceita `descricao`, `valor` e `criadoEm`. **`GET /api/financeiro/honorarios/{id}`**: `200`.

```json
{ "id": "…", "clienteId": "…", "processoId": "…", "tipo": "PARCELADO", "valor": 4500.00,
  "descricao": "Ação trabalhista: 3 parcelas mensais", "contratoId": null, "criadoPor": "…",
  "criadoEm": "2026-11-30T14:02:11.204Z", "atualizadoEm": "…" }
```

| Resposta | Quando |
|---|---|
| `400` – Problem Details | cliente, processo, tipo, valor ou descrição ausentes; tipo desconhecido; valor zero, negativo, com mais de duas casas ou mais de 13 dígitos inteiros; descrição longa |
| `422` – `/problemas/cliente-nao-vinculavel` | cliente novo desativado, inexistente ou de outro escritório; quem já estava vinculado continua |
| `422` – `/problemas/processo-nao-vinculavel` | processo novo desativado, inexistente ou de outro escritório; suspenso entra |
| `422` – `/problemas/cliente-fora-do-processo` | o cliente não está vinculado ao processo (conferido sempre que um dos dois muda) |

Cliente ou processo com honorário não é excluído: `DELETE /api/clientes/{id}` → `422` `/problemas/cliente-com-honorarios`; `DELETE /api/processos/{id}` → `422` `/problemas/processo-com-honorarios`. Desativar continua valendo. Na auditoria (entidade `HONORARIO`): `HONORARIO_REGISTRADO`, `HONORARIO_ALTERADO` (só os campos que mudaram) e `HONORARIO_EXCLUIDO`; o valor aparece com duas casas (`"1500.00"`).

Com contas a receber (HU23), o honorário não é excluído nem muda de cliente (`422` `/problemas/honorario-com-contas`, mesmo com as contas canceladas) e o valor dele não fica abaixo da soma das contas não canceladas (`422` `/problemas/honorario-abaixo-das-contas`).

### Contas a receber e a pagar (HU23)

Contas com vencimento (RF28, RF29). Conta de outro escritório responde `404` (`/problemas/conta-nao-encontrada`) e nunca aparece na lista.

**`POST /api/financeiro/contas-receber`** com `FINANCEIRO_CRIAR`: `201`, `Location: /api/financeiro/contas-receber/{id}`.

```json
{ "clienteId": "…", "honorarioId": "…", "descricao": "Parcela 1/3 dos honorários",
  "valor": 1500.00, "vencimento": "2026-12-10" }
```

Cliente ativo obrigatório. Honorário opcional (sem ele, cobrança avulsa); se informado, é do mesmo cliente, e as contas não canceladas dele somam no máximo o valor total. `valor` maior que zero, com até duas casas decimais (RN22); `vencimento` em ISO-8601; descrição obrigatória, até 500.

**`POST /api/financeiro/contas-pagar`** com `FINANCEIRO_CRIAR`: `201`, com `{ "fornecedor": "Imobiliária Centro", "descricao": "Aluguel de dezembro", "valor": 2300.00, "vencimento": "2026-12-05" }`. Fornecedor obrigatório, até 200.

**`PUT /{id}`** com `FINANCEIRO_EDITAR` e o mesmo corpo: `200`, substitui os dados inteiros (honorário ausente desvincula); só conta aberta ou atrasada (RN21). **`POST /{id}/cancelar`** com `FINANCEIRO_EDITAR`: `200` com a conta `CANCELADA`, mesmo se já estava; cancelada sai da soma do honorário. **`DELETE /{id}`** com `FINANCEIRO_EXCLUIR`: `204`, exclui de vez, se a conta não tiver pagamento (HU24).

**`GET`** (lista) com `FINANCEIRO_VISUALIZAR`: `200` com a página (20 por padrão), do vencimento mais próximo para o mais distante. Filtros: `status` (um ou mais de `ABERTA`, `ATRASADA`, `PAGA`, `CANCELADA`), `vencimentoDe` e `vencimentoAte` (inclusive); nas contas a receber, `clienteId` e `honorarioId`; nas a pagar, `busca` (fornecedor ou descrição, sem diferenciar maiúsculas). `sort` aceita `vencimento`, `valor`, `descricao` e `criadoEm`. **`GET /{id}`**: `200`.

```json
{ "id": "…", "clienteId": "…", "honorarioId": "…", "descricao": "Parcela 1/3 dos honorários",
  "valor": 1500.00, "valorPago": 500.00, "saldo": 1000.00, "vencimento": "2026-12-10",
  "status": "ATRASADA", "criadoPor": "…", "criadoEm": "2026-12-01T14:02:11.204Z", "atualizadoEm": "…" }
```

`status` é como o usuário vê: conta `ABERTA` com o vencimento antes de hoje (fuso `America/Sao_Paulo`) aparece como `ATRASADA` (RN18). No banco ficam só `ABERTA`, `PAGA` e `CANCELADA`; `PAGA` vem dos pagamentos (HU24). `valorPago` e `saldo` somam os pagamentos (HU24).

| Resposta | Quando |
|---|---|
| `400` – Problem Details | cliente, fornecedor, descrição, valor ou vencimento ausentes; valor zero, negativo ou com mais de duas casas; data inválida; status desconhecido no filtro |
| `422` – `/problemas/cliente-nao-vinculavel` | cliente novo desativado, inexistente ou de outro escritório; quem já estava continua |
| `422` – `/problemas/honorario-nao-vinculavel` | honorário inexistente ou de outro escritório |
| `422` – `/problemas/honorario-de-outro-cliente` | o honorário não é do cliente da conta |
| `422` – `/problemas/contas-excedem-honorario` | as contas não canceladas do honorário passariam do valor total (o `detail` diz quanto ainda cabe) |
| `422` – `/problemas/conta-nao-editavel` | editar ou cancelar conta paga, ou editar conta cancelada (RN21) |
| `422` – `/problemas/conta-com-pagamentos` | cancelar ou excluir conta com pagamento, ou baixar o valor abaixo do que já foi pago (HU24) |

Cliente com conta a receber não é excluído: `DELETE /api/clientes/{id}` → `422` `/problemas/cliente-com-contas`. Na auditoria (entidades `CONTA_RECEBER` e `CONTA_PAGAR`): `CONTA_RECEBER_REGISTRADA`, `_ALTERADA` (só os campos que mudaram), `_CANCELADA` (status de `ABERTA` para `CANCELADA`) e `_EXCLUIDA`, e o mesmo com `CONTA_PAGAR_`.

### Pagamentos das contas (HU24)

Baixa das contas (RF30). O mesmo vale em `/api/financeiro/contas-receber/{id}/pagamentos` (recebimentos) e `/api/financeiro/contas-pagar/{id}/pagamentos`. Conta de outro escritório responde `404` (`/problemas/conta-nao-encontrada`); pagamento de outra conta, `404` (`/problemas/pagamento-nao-encontrado`).

**`POST`** com `FINANCEIRO_PAGAMENTO_REGISTRAR`: `201`, `Location: …/pagamentos/{pagamentoId}`.

```json
{ "data": "2026-12-01", "valor": 500.00, "forma": "PIX" }
```

`data` obrigatória e não futura (fuso `America/Sao_Paulo`); `valor` maior que zero, com até duas casas, até o saldo (RN20); `forma` é `PIX`, `BOLETO`, `CARTAO`, `DINHEIRO` ou `TRANSFERENCIA`. Pode ser parcial; quando os pagamentos somam o valor, a conta passa a `PAGA`. O recebimento gera uma **receita**; o pagamento de conta a pagar, uma **despesa** (RN19), com a descrição da conta e a data e o valor do pagamento.

```json
{ "id": "…", "contaId": "…", "data": "2026-12-01", "valor": 500.00, "forma": "PIX",
  "criadoPor": "…", "criadoEm": "2026-12-01T14:05:00.000Z" }
```

**`GET`** com `FINANCEIRO_VISUALIZAR`: `200` com os pagamentos da conta, do mais antigo para o mais recente (sem paginação).

**`DELETE /{pagamentoId}`** com `FINANCEIRO_PAGAMENTO_REGISTRAR`: `204`, estorna o pagamento: ele sai com a receita ou a despesa dele, e a conta paga volta a `ABERTA`.

| Resposta | Quando |
|---|---|
| `400` – Problem Details | data, valor ou forma ausentes; data futura ou inválida; valor zero, negativo ou com mais de duas casas; forma desconhecida |
| `422` – `/problemas/conta-nao-permite-pagamento` | conta paga ou cancelada (RN21) |
| `422` – `/problemas/pagamento-acima-do-saldo` | o valor passa do saldo (RN20; o `detail` diz o saldo) |

Na auditoria, na entidade da conta: `RECEBIMENTO_REGISTRADO` e `RECEBIMENTO_ESTORNADO` (`CONTA_RECEBER`), `PAGAMENTO_REGISTRADO` e `PAGAMENTO_ESTORNADO` (`CONTA_PAGAR`), com o pagamento (`pagamentoId`, `data`, `valor`, `forma`) e o status da conta depois dele (`statusDaConta`).

### Receitas e despesas (HU25)

Entradas e saídas do caixa (RF26, RF27): as avulsas, lançadas à mão, e as geradas por pagamento de conta (RN19, HU24). O mesmo vale em `/api/financeiro/receitas` e `/api/financeiro/despesas`. Lançamento de outro escritório responde `404` (`/problemas/receita-nao-encontrada` ou `/problemas/despesa-nao-encontrada`) e nunca aparece na lista.

**`POST`** com `FINANCEIRO_CRIAR`: `201`, `Location: …/{id}`, com `{ "descricao": "Venda de móveis usados", "valor": 350.00, "data": "2026-12-01" }`. Descrição obrigatória, até 500; `valor` maior que zero, com até duas casas (RN22); `data` é o dia em que entrou ou saiu do caixa e não pode ser futura (o previsto é conta a receber ou a pagar).

**`PUT /{id}`** com `FINANCEIRO_EDITAR` e o mesmo corpo: `200`, substitui os dados inteiros. **`DELETE /{id}`** com `FINANCEIRO_EXCLUIR`: `204`, exclui de vez. Só para as avulsas: a gerada por pagamento responde `422` `/problemas/lancamento-de-pagamento` e sai pelo estorno do pagamento na conta.

**`GET`** (lista) com `FINANCEIRO_VISUALIZAR`: `200` com a página (20 por padrão), da data mais recente para a mais antiga. Filtros: `dataDe` e `dataAte` (inclusive) e `origem` (`AVULSA` ou `PAGAMENTO`). `sort` aceita `data`, `valor`, `descricao` e `criadoEm`. **`GET /{id}`**: `200`.

```json
{ "id": "…", "descricao": "Parcela 1/3 dos honorários", "valor": 1500.00, "data": "2026-12-01",
  "origem": "PAGAMENTO", "pagamentoId": "…", "criadoPor": "…",
  "criadoEm": "2026-12-01T14:05:00.000Z", "atualizadoEm": "…" }
```

Na auditoria (entidades `RECEITA` e `DESPESA`): `RECEITA_REGISTRADA`, `RECEITA_ALTERADA` (só os campos que mudaram) e `RECEITA_EXCLUIDA`, e o mesmo com `DESPESA_`. As geradas por pagamento ficam na auditoria da conta (HU24).

### Categorias e centros de custo (HU31)

Classificação do dinheiro (RF32, RF33). A **categoria** é de receita ou de despesa (ex.: Honorários, Aluguel); o **centro de custo** é a área onde o dinheiro se concentra (ex.: Trabalhista). Registro de outro escritório responde `404` (`/problemas/categoria-nao-encontrada` ou `/problemas/centro-custo-nao-encontrado`).

**`POST /api/financeiro/categorias`** com `FINANCEIRO_CRIAR`: `201`, com `{ "nome": "Honorários", "tipo": "RECEITA" }`. Nome obrigatório, até 100, único por tipo no escritório sem diferenciar maiúsculas (`409` `/problemas/categoria-ja-existe`); `tipo` é `RECEITA` ou `DESPESA` e não muda depois. **`POST /api/financeiro/centros-custo`**: `201`, com `{ "nome": "Trabalhista" }`, nome único (`409` `/problemas/centro-custo-ja-existe`).

**`PUT /{id}`** com `FINANCEIRO_EDITAR` e `{ "nome": "…" }`: `200`, renomeia (as contas e os lançamentos continuam com ela). **`DELETE /{id}`** com `FINANCEIRO_EXCLUIR`: `204`, só sem uso; se alguma conta, receita ou despesa a usar, `422` `/problemas/categoria-em-uso` (ou `centro-custo-em-uso`). **`GET`** com `FINANCEIRO_VISUALIZAR`: `200` com a lista inteira, em ordem de nome (`?tipo=` nas categorias); **`GET /{id}`**: `200`.

```json
{ "id": "…", "nome": "Honorários", "tipo": "RECEITA", "criadoPor": "…",
  "criadoEm": "2026-12-02T12:00:00.000Z", "atualizadoEm": "…" }
```

**Classificação.** Contas a receber e a pagar e receitas e despesas avulsas aceitam `categoriaId` e `centroCustoId` opcionais no `POST` e no `PUT` (ausente tira) e os trazem na resposta. Contas a receber e receitas usam categoria de receita; contas a pagar e despesas, de despesa. A receita ou despesa gerada por um pagamento (HU24) herda a classificação da conta e acompanha cada mudança dela. As listas filtram por `categoriaId` e `centroCustoId`.

**`PUT /api/financeiro/contas-receber/{id}/classificacao`** (e `/contas-pagar/{id}/classificacao`) com `FINANCEIRO_EDITAR` e `{ "categoriaId": "…", "centroCustoId": "…" }`: `200` com a conta. Troca só a classificação, em qualquer status, inclusive paga ou cancelada (classificar não muda valores; a edição continua restrita pela RN21).

| Resposta | Quando |
|---|---|
| `400` – Problem Details | nome ausente ou longo; tipo ausente ou desconhecido |
| `409` – `/problemas/categoria-ja-existe`, `/problemas/centro-custo-ja-existe` | nome repetido (por tipo, nas categorias) |
| `422` – `/problemas/categoria-nao-vinculavel` | categoria nova inexistente, de outro escritório ou do outro tipo |
| `422` – `/problemas/centro-custo-nao-vinculavel` | centro de custo novo inexistente ou de outro escritório |
| `422` – `/problemas/categoria-em-uso`, `/problemas/centro-custo-em-uso` | excluir o que ainda classifica algum registro |

Na auditoria: `CATEGORIA_CRIADA`, `CATEGORIA_RENOMEADA` e `CATEGORIA_EXCLUIDA` (entidade `CATEGORIA`), `CENTRO_CUSTO_CRIADO`, `_RENOMEADO` e `_EXCLUIDO` (`CENTRO_CUSTO`). Classificar a conta registra `CONTA_*_ALTERADA` com `categoriaId` e `centroCustoId` antes e depois; na avulsa, `RECEITA_ALTERADA` ou `DESPESA_ALTERADA`.

### Parcelamentos (HU31)

Divide um valor em contas com vencimentos mensais (RF35). Cada parcela é uma conta comum, com vencimento, status e pagamentos próprios, editada, cancelada e paga pelas rotas das contas. Parcelamento de outro escritório, ou buscado pela rota do outro tipo de conta, responde `404` `/problemas/parcelamento-nao-encontrado`.

**`POST /api/financeiro/contas-receber/parcelamentos`** com `FINANCEIRO_CRIAR`: `201`, com `Location`.

```json
{ "clienteId": "…", "honorarioId": null, "descricao": "Honorários", "valorTotal": 1000.00,
  "parcelas": 3, "primeiroVencimento": "2027-01-31", "categoriaId": null, "centroCustoId": null }
```

**`POST /api/financeiro/contas-pagar/parcelamentos`**: o mesmo com `fornecedor` no lugar de `clienteId` e `honorarioId`.

- `parcelas` de 2 a 120; `descricao` até 490 caracteres (cada parcela recebe `" (n/N)"` no fim).
- O valor total é dividido em partes iguais com a diferença de centavos na primeira (1000,00 em 3 = 333,34 + 333,33 + 333,33); precisa dar ao menos R$ 0,01 por parcela.
- A parcela *n* vence `primeiroVencimento` + (*n* − 1) meses; num mês mais curto, no último dia (31/01 → 28/02 → 31/03).
- Cliente ativo; honorário opcional do mesmo cliente, com o total somado às demais contas não canceladas dele até o valor do honorário; categoria (do tipo da conta) e centro de custo opcionais, iguais em todas as parcelas.

```json
{ "id": "…", "descricao": "Honorários", "valorTotal": 1000.00, "quantidade": 3, "primeiroVencimento": "2027-01-31",
  "parcelas": [ { "id": "…", "descricao": "Honorários (1/3)", "valor": 333.34, "vencimento": "2027-01-31",
                  "status": "ABERTA", "parcelamentoId": "…", "parcela": 1, "…": "…" } ],
  "criadoPor": "…", "criadoEm": "2026-12-03T12:00:00.000Z" }
```

**`GET /{id}`** com `FINANCEIRO_VISUALIZAR`: `200` com o mesmo corpo, as parcelas da primeira à última. `valorTotal` é o informado ao parcelar (as parcelas podem ser ajustadas depois).

**`DELETE /{id}`** com `FINANCEIRO_EXCLUIR`: `204`; exclui o parcelamento e todas as parcelas, inclusive as canceladas, se nenhuma tiver pagamento.

As contas (`GET /api/financeiro/contas-receber` e `/contas-pagar`, e o detalhe) trazem `parcelamentoId` e `parcela` (nulos na conta avulsa), e as listas filtram por `parcelamentoId`. No `PUT` da parcela a receber, o cliente e o honorário não mudam; o `DELETE` da parcela é recusado.

| Resposta | Quando |
|---|---|
| `400` – Problem Details | quantidade fora de 2 a 120 ou ausente; valor total com mais de duas casas, zero, ou menor que R$ 0,01 por parcela; descrição ausente ou longa |
| `422` – `/problemas/cliente-nao-vinculavel`, `/problemas/honorario-nao-vinculavel`, `/problemas/honorario-de-outro-cliente`, `/problemas/contas-excedem-honorario` | como numa conta a receber (HU23) |
| `422` – `/problemas/categoria-nao-vinculavel`, `/problemas/centro-custo-nao-vinculavel` | classificação inválida (HU31) |
| `422` – `/problemas/parcela-de-parcelamento` | excluir uma parcela sozinha, ou trocar o cliente ou o honorário dela |
| `422` – `/problemas/conta-com-pagamentos` | excluir o parcelamento com alguma parcela paga ou com pagamento parcial (estorne antes) |

Na auditoria: uma linha `CONTA_RECEBER_REGISTRADA` (ou `CONTA_PAGAR_REGISTRADA`) por parcela, com `parcelamentoId` e `parcela`; ao excluir o parcelamento, uma `CONTA_*_EXCLUIDA` por parcela.

### Contratos (HU31)

Contratos de prestação de serviços com os clientes (RF31), com os honorários ligados a eles. Contrato de outro escritório responde `404` (`/problemas/contrato-nao-encontrado`) e nunca aparece na lista. O arquivo assinado fica para a HU33.

**`POST /api/financeiro/contratos`** com `FINANCEIRO_CRIAR`: `201`, `Location: /api/financeiro/contratos/{id}`; nasce `VIGENTE`.

```json
{ "clienteId": "…", "processoId": null, "objeto": "Prestação de serviços na ação trabalhista",
  "valor": 12000.00, "inicio": "2026-12-01", "fim": "2027-11-30" }
```

Cliente ativo obrigatório; processo opcional, não desativado e com o cliente entre os seus; `objeto` até 500 caracteres; `valor` maior que zero com até duas casas (RN22); `fim` opcional, não antes do `inicio`.

**`PUT /api/financeiro/contratos/{id}`** com `FINANCEIRO_EDITAR` e o mesmo corpo: `200`, substitui os dados do contrato vigente. Com honorários, não muda de cliente nem de processo, e o valor não fica abaixo da soma deles.

**`POST /{id}/encerrar`**, **`/cancelar`** e **`/reabrir`** com `FINANCEIRO_EDITAR`: `200` com o contrato. Encerrar e cancelar só o vigente; reabrir volta o encerrado ou cancelado a `VIGENTE`; ação cujo destino já é o status atual responde `200` sem mudar nada. Os honorários continuam no contrato.

**`DELETE /api/financeiro/contratos/{id}`** com `FINANCEIRO_EXCLUIR`: `204`, só sem honorários.

**`GET /api/financeiro/contratos`** com `FINANCEIRO_VISUALIZAR`: `200` com a página (20 por padrão), do início mais recente para o mais antigo; filtros `clienteId`, `processoId`, `status` (um ou mais de `VIGENTE`, `ENCERRADO`, `CANCELADO`) e `vencido` (`true`: vigentes com o fim já passado; `false`: os demais); `sort` aceita `inicio`, `fim`, `valor`, `objeto` e `criadoEm`. **`GET /{id}`**: `200`.

```json
{ "id": "…", "clienteId": "…", "processoId": null, "objeto": "Prestação de serviços na ação trabalhista",
  "valor": 12000.00, "inicio": "2026-12-01", "fim": "2027-11-30", "status": "VIGENTE", "vencido": false,
  "valorHonorarios": 4500.00, "valorDisponivel": 7500.00, "criadoPor": "…",
  "criadoEm": "2026-12-03T14:02:11.204Z", "atualizadoEm": "…" }
```

`vencido` é calculado na leitura (vigente com o `fim` antes de hoje, fuso `America/Sao_Paulo`); o status não muda sozinho. `valorHonorarios` é a soma dos honorários ligados e `valorDisponivel`, quanto ainda cabe.

| Resposta | Quando |
|---|---|
| `400` – Problem Details | cliente, objeto, valor ou início ausentes; objeto longo; valor zero, negativo ou com mais de duas casas; fim antes do início |
| `422` – `/problemas/cliente-nao-vinculavel`, `/problemas/processo-nao-vinculavel`, `/problemas/cliente-fora-do-processo` | como no honorário (HU22), só para os vínculos novos |
| `422` – `/problemas/contrato-nao-editavel` | editar contrato encerrado ou cancelado (reabra antes) |
| `422` – `/problemas/transicao-de-status-invalida` | encerrar o cancelado ou cancelar o encerrado |
| `422` – `/problemas/contrato-com-honorarios` | excluir, ou trocar o cliente ou o processo, com honorários ligados |
| `422` – `/problemas/contrato-abaixo-dos-honorarios` | valor abaixo da soma dos honorários ligados |

No honorário (`POST`/`PUT /api/financeiro/honorarios`) com `contratoId`:

| Resposta | Quando |
|---|---|
| `422` – `/problemas/contrato-nao-vinculavel` | contrato inexistente, de outro escritório, ou novo no honorário sem estar vigente |
| `422` – `/problemas/honorario-fora-do-contrato` | cliente diferente do contrato, ou processo diferente do processo do contrato |
| `422` – `/problemas/honorarios-excedem-contrato` | a soma dos honorários do contrato passaria do valor dele |

Cliente ou processo com contrato, em qualquer status, não é excluído: `422` `/problemas/cliente-com-contratos` e `/problemas/processo-com-contratos`. Na auditoria (entidade `CONTRATO`): `CONTRATO_REGISTRADO`, `CONTRATO_ALTERADO` (só os campos que mudaram), `CONTRATO_STATUS_ALTERADO` e `CONTRATO_EXCLUIDO`; ligar ou tirar um honorário do contrato aparece como `HONORARIO_ALTERADO` com o `contratoId`.

### Relatórios financeiros (HU32)

Relatórios só de leitura (RF34), com `FINANCEIRO_VISUALIZAR`, sem tabela própria: o realizado são as receitas e despesas (avulsas e geradas por pagamento, RN19); o previsto, o que falta receber e pagar das contas abertas (`valor` menos o pago), pelo vencimento. Contas pagas e canceladas não entram no previsto. Tudo do escritório do token (RN02). Datas no formato `AAAA-MM-DD`; "hoje" no fuso `America/Sao_Paulo`.

**`GET /api/financeiro/relatorios/fluxo-de-caixa`**: `200`. `agrupamento` `MES` (padrão; período padrão: o ano atual; até 60 linhas) ou `DIA` (período padrão: o mês atual; até 366 linhas); todas as linhas do período vêm, inclusive as sem movimento, e no `MES` a primeira e a última podem ser parciais.

```json
{ "dataDe": "2025-02-01", "dataAte": "2025-04-30", "agrupamento": "MES",
  "saldoAnterior": 800.00, "aReceberAnterior": 700.00, "aPagarAnterior": 0.00,
  "linhas": [
    { "inicio": "2025-02-01", "fim": "2025-02-28", "receitas": 500.00, "despesas": 0.00, "saldo": 500.00,
      "saldoAcumulado": 1300.00, "aReceber": 0.00, "aPagar": 0.00, "saldoProjetado": 2000.00 } ],
  "totais": { "receitas": 900.00, "despesas": 380.00, "saldo": 520.00, "saldoFinal": 1320.00,
              "aReceber": 600.00, "aPagar": 250.00, "saldoProjetadoFinal": 2370.00 } }
```

`saldoAnterior` são as receitas menos as despesas de antes de `dataDe`, e `aReceberAnterior`/`aPagarAnterior`, o que ficou em aberto das contas que venceram antes. `saldoAcumulado` = saldo anterior + saldos das linhas até ali; `saldoProjetado` = saldo acumulado + (a receber − a pagar) de antes do período e das linhas até ali: o caixa se tudo o que vence até o fim da linha for recebido e pago.

**`GET /api/financeiro/relatorios/por-categoria`**: `200` com as receitas e as despesas realizadas no período (padrão: o mês atual) por categoria, cada tipo com o total e os itens do maior valor para o menor; `percentual` é a parte do total do tipo, com duas casas; os lançamentos sem categoria vêm por último, com `categoriaId` e `nome` nulos.

```json
{ "dataDe": "2025-05-01", "dataAte": "2025-05-31",
  "receitas": { "total": 1400.00, "itens": [
    { "categoriaId": "…", "nome": "Honorários", "valor": 1000.00, "percentual": 71.43 },
    { "categoriaId": null, "nome": null, "valor": 100.00, "percentual": 7.14 } ] },
  "despesas": { "total": 400.00, "itens": [ … ] } }
```

**`GET /api/financeiro/relatorios/por-centro-custo`**: `200` com as receitas, as despesas e o saldo realizados no período (padrão: o mês atual) por centro de custo, por nome; os sem centro de custo por último. `{ dataDe, dataAte, itens: [{ centroCustoId, nome, receitas, despesas, saldo }], receitas, despesas, saldo }`.

**CSV.** Com `formato=csv` (ou `Accept: text/csv`), os três respondem `text/csv;charset=UTF-8` como anexo (`Content-Disposition: attachment; filename="fluxo-de-caixa_2025-02-01_2025-04-30.csv"`): UTF-8 com BOM, separador `;`, vírgula decimal, datas `dd/MM/aaaa`, linhas com CRLF. O fluxo traz uma linha "Antes do período" e uma "Total"; o por categoria, o total de cada tipo; o por centro de custo, o total. Texto com `;`, aspas ou quebra de linha vai entre aspas, e texto que começa com `=`, `+`, `-` ou `@` ganha um apóstrofo na frente (injeção de fórmula em planilha).

| Resposta | Quando |
|---|---|
| `400` – Problem Details | `dataDe` depois de `dataAte`; data ou `agrupamento` inválidos; fluxo por dia acima de 366 dias ou por mês acima de 60 meses; `formato` diferente de `json` e `csv` |

### Documentos (HU33)

Arquivos anexados a um cliente, processo, atividade ou contrato (RF36), o **dono**, em qualquer status. As rotas ficam debaixo do dono (`/api/clientes/{id}/documentos`, `/api/processos/{id}/documentos`, `/api/atividades/{id}/documentos`, `/api/financeiro/contratos/{id}/documentos`) e exigem a permissão dele: a de ver (`*_VISUALIZAR`; no contrato, `FINANCEIRO_VISUALIZAR`) para listar, consultar e baixar, a de editar (`*_EDITAR`; no contrato, `FINANCEIRO_EDITAR`) para anexar e excluir. Dono inexistente ou de outro escritório responde o `404` dele (`/problemas/cliente-nao-encontrado`, `processo-nao-encontrado`, `atividade-nao-encontrada`, `contrato-nao-encontrado`); documento que não é daquele dono, `404` (`/problemas/documento-nao-encontrado`). O conteúdo fica no armazenamento de arquivos (disco ou S3, [ADR-017](adrs.md)); o documento não é editado: trocar o arquivo é excluir e anexar de novo.

**`POST /api/{dono}/{id}/documentos`** em `multipart/form-data`, com o arquivo na parte `arquivo` e `descricao` opcional (até 500 caracteres): `201`, `Location: /api/{dono}/{id}/documentos/{documentoId}`.

```json
{ "id": "…", "vinculo": "PROCESSO", "vinculoId": "…", "nomeArquivo": "Petição inicial.pdf",
  "tipoConteudo": "application/pdf", "tamanho": 48213,
  "sha256": "9f86d081884c7d659a2feaa0c55ad015a3bf4f1b2b0b822cd15d6c15b0f00a08",
  "descricao": "Protocolada em 02/12", "anexadoPor": "…", "anexadoEm": "2026-12-03T15:20:00Z" }
```

O nome guardado é só a última parte do enviado (sem caminho, sem caracteres de controle, até 255 caracteres). Tipos aceitos, pela extensão e pela assinatura do começo do conteúdo: `pdf`, `png`, `jpg`/`jpeg`, `webp`, `heic`, `doc`, `docx`, `xls`, `xlsx`, `ppt`, `pptx`, `odt`, `ods`, `rtf`, `txt`, `csv`, `zip` e `p7s` (assinatura digital destacada). O `tipoConteudo` vem da extensão, nunca do navegador; `sha256` é o hash do conteúdo, para conferir a integridade do arquivo baixado. Até 25 MB por arquivo; a soma dos documentos do escritório vai até o espaço do plano (Free: 1 GB, RN09).

**`GET /api/{dono}/{id}/documentos?page=0&size=20`**: `200` com a página de documentos do dono, do mais recente para o mais antigo (`sort` é ignorado). **`GET /api/{dono}/{id}/documentos/{documentoId}`**: `200` com os metadados.

**`GET /api/{dono}/{id}/documentos/{documentoId}/conteudo`**: `200` com o arquivo, sempre como anexo: `Content-Type` gravado, `Content-Length`, `Content-Disposition: attachment; filename*=UTF-8''…`, `ETag` com o SHA-256, `Cache-Control: no-store` e `X-Content-Type-Options: nosniff`.

**`DELETE /api/{dono}/{id}/documentos/{documentoId}`**: `204`; o arquivo sai do armazenamento. Excluído o dono, os documentos dele saem junto, logo depois. Na auditoria (entidade `DOCUMENTO`): `DOCUMENTO_ANEXADO` e `DOCUMENTO_EXCLUIDO`, com o vínculo, o nome, o tipo, o tamanho e o hash.

| Resposta | Quando |
|---|---|
| `400` – Problem Details | arquivo vazio, sem nome ou sem a parte `arquivo`; descrição acima de 500 caracteres |
| `413` – `/problemas/arquivo-muito-grande` | arquivo acima de 25 MB |
| `415` – `/problemas/tipo-de-arquivo-nao-aceito` | extensão fora da lista ou conteúdo que não é do formato da extensão |
| `422` – `/problemas/limite-do-plano` | o arquivo passaria do espaço de documentos do plano |

### Notificações (HU34)

Central de notificações do usuário do token (RF37), só no sistema. Todas as rotas exigem só estar autenticado (`isAuthenticated()`, como o perfil): cada um vê e mexe só nas suas; a de outro usuário ou de outro escritório responde `404` (`/problemas/notificacao-nao-encontrada`). Ler, marcar e excluir não entram na auditoria.

As notificações nascem dos eventos dos outros módulos, logo depois do commit de quem fez a ação, e nunca vão para quem a fez:

| Tipo | Quando | Para quem | `entidade` / `itemId` |
|---|---|---|---|
| `ATIVIDADE_DELEGADA` | atividade delegada a um usuário (HU19, RN17) | o novo responsável | `ATIVIDADE` / — |
| `ATIVIDADE_NA_FILA_DA_EQUIPE` | atividade delegada só à equipe (HU28) | os membros ativos | `ATIVIDADE` / — |
| `ATIVIDADE_COMENTADA` | comentário na atividade (HU29) | o responsável | `ATIVIDADE` / o comentário |
| `PRAZO_ATRIBUIDO` | prazo agendado ou com outro responsável (HU27) | o responsável | `PROCESSO` / o prazo |
| `AUDIENCIA_ATRIBUIDA` | audiência agendada ou com outro responsável (HU27) | o responsável | `PROCESSO` / a audiência |
| `AUDIENCIA_REDESIGNADA` | audiência com outra data e hora, mesmo responsável | o responsável | `PROCESSO` / a audiência |

**`GET /api/notificacoes?lida=&page=0&size=20`**: `200` com a página das notificações do usuário, da mais recente para a mais antiga (`sort` é ignorado); `lida=false` só as não lidas, `lida=true` só as lidas.

```json
{ "id": "…", "tipo": "PRAZO_ATRIBUIDO",
  "mensagem": "Prazo atribuído a você no processo 0001234-56.2025.8.05.0001: “Contestação”, até 20/08/2026.",
  "entidade": "PROCESSO", "entidadeId": "…", "itemId": "…", "autorId": "…",
  "ocorridaEm": "2026-12-03T15:20:00Z", "lida": false, "lidaEm": null }
```

A mensagem é montada na hora (renomear a atividade depois não a muda), com até 500 caracteres e datas no fuso `America/Sao_Paulo`. Ela pode conter o que os usuários digitaram (título, comentário): o cliente a exibe como texto, não como HTML. `entidade` e `entidadeId` dizem para onde a notificação leva; `autorId` é quem fez a ação.

**`GET /api/notificacoes/contagem`**: `200` com `{ "naoLidas": 3 }`. **`GET /api/notificacoes/{id}`**: `200` com a notificação.

**`POST /api/notificacoes/{id}/marcar-como-lida`**: `200` com a notificação; já lida mantém a data da primeira leitura. **`POST /api/notificacoes/marcar-todas-como-lidas`**: `200` com `{ "marcadas": 2 }` (quantas estavam não lidas).

**`DELETE /api/notificacoes/{id}`**: `204`. Excluída a atividade ou o processo, ou removido o prazo ou a audiência, as notificações deles saem junto. As lidas há mais de 90 dias (`juridora.notificacoes.retencao-das-lidas`, no mínimo 30) são apagadas por uma rotina agendada.

### Backup e exportação (HU35)

Backup (RF38, RN25) e exportação (RF39, RN26) dos dados do escritório, só para o proprietário (`hasRole('PROPRIETARIO')`, RN04): outro usuário recebe `403`, mesmo com todas as permissões. O pedido responde na hora; o arquivo ZIP é gerado em segundo plano (ADR-006) e guardado no armazenamento de arquivos (disco ou S3, ADR-017) por 7 dias. Um pedido por vez no escritório. Restaurar um backup não faz parte do MVP.

**`POST /api/portabilidade/backups`** (sem corpo): `202` com a solicitação `PENDENTE` e `Location: /api/portabilidade/solicitacoes/{id}`. Leva todos os conjuntos, em JSON, com os arquivos dos documentos. Já há um pedido sendo gerado → `409` (`/problemas/portabilidade-em-andamento`).

**`POST /api/portabilidade/exportacoes`**: `202`, como o backup, com os conjuntos escolhidos.

```json
{ "conjuntos": ["CLIENTES", "PROCESSOS"], "formato": "CSV" }
```

`conjuntos`: um ou mais de `ESCRITORIO`, `USUARIOS` (com grupos e permissões), `CLIENTES`, `PROCESSOS` (com envolvidos, partes, movimentações, prazos e audiências), `ATIVIDADES` (com equipes e comentários), `FINANCEIRO`, `DOCUMENTOS` (com os arquivos), `AUDITORIA`. `formato`: `CSV` ou `JSON`. Lista vazia, conjunto ou formato desconhecido → `400`.

**`GET /api/portabilidade/solicitacoes?page=0&size=20`**: `200` com a página dos pedidos do escritório, do mais recente (`sort` é ignorado). **`GET /api/portabilidade/solicitacoes/{id}`**: `200` com o pedido; de outro escritório ou inexistente → `404` (`/problemas/solicitacao-nao-encontrada`).

```json
{ "id": "…", "tipo": "BACKUP", "formato": "JSON",
  "conjuntos": ["ESCRITORIO", "USUARIOS", "CLIENTES", "PROCESSOS", "ATIVIDADES", "FINANCEIRO", "DOCUMENTOS", "AUDITORIA"],
  "status": "CONCLUIDA", "tamanho": 184320, "sha256": "9f86d0…", "erro": null,
  "solicitadaPor": "…", "solicitadaEm": "2026-12-03T15:20:00Z", "iniciadaEm": "2026-12-03T15:20:01Z",
  "concluidaEm": "2026-12-03T15:20:04Z", "expiraEm": "2026-12-10T15:20:04Z" }
```

`status`: `PENDENTE` → `EM_ANDAMENTO` → `CONCLUIDA` → `EXPIRADA` (depois de 7 dias o arquivo é apagado), ou `FALHOU` (com uma mensagem genérica em `erro`; o detalhe fica só no log). Um pedido parado há mais de 2 horas (a aplicação reiniciou no meio) é dado como falho pela rotina de manutenção.

**`GET /api/portabilidade/solicitacoes/{id}/arquivo`**: `200` com o ZIP (`application/zip`), sempre como anexo (`juridora-backup-2026-12-03.zip` ou `juridora-exportacao-…`), `ETag` com o SHA-256 e `Cache-Control: no-store`. Ainda não pronto ou falhou → `409` (`/problemas/arquivo-indisponivel`); expirado → `410` (`/problemas/arquivo-expirado`). Pedir e baixar ficam na auditoria (`PORTABILIDADE_SOLICITADA`, `PORTABILIDADE_BAIXADA`).

Conteúdo do ZIP:

| Caminho | O que é |
|---|---|
| `manifesto.json` | versão do formato, tipo, escritório, quem pediu, quando foi gerado, conjuntos e, para cada arquivo, caminho, tamanho, SHA-256 e (nas tabelas) linhas |
| `<conjunto>/<tabela>.json` | a tabela em JSON: um array de objetos com os nomes das colunas, datas ISO 8601, momentos em UTC |
| `<conjunto>/<tabela>.csv` | a tabela em CSV para planilha: UTF-8 com BOM, `;`, vírgula decimal, `dd/MM/aaaa`, momentos no fuso `America/Sao_Paulo`, CRLF; texto que começaria fórmula ganha `'` |
| `documentos/arquivos/<id>-<nome>` | o conteúdo de cada documento |

Não saem: o `tenant_id` (o pacote é de um escritório só), o hash da senha, o controle de sessões, a chave interna do armazenamento e as notificações.

### Dashboard (HU26)

**`GET /api/painel`** com `DASHBOARD_VISUALIZAR`: `200` com os indicadores do escritório (RF24), montados pelo módulo `painel` a partir das APIs públicas de `cliente`, `processo`, `atividade` e `financeiro`. "Hoje" é o dia no fuso `America/Sao_Paulo`; prazos e vencimentos "próximos" vão de hoje até daqui a 7 dias. As listas trazem os 5 primeiros itens.

- `atividades`: pendentes (tudo menos concluídas e canceladas) do escritório e minhas; prazos vencidos e próximos das atividades pendentes do escritório; `minhas` na ordem da HU21, com `atrasada` quando o prazo passou.
- `agenda` (HU27): prazos processuais pendentes vencidos e próximos, e audiências agendadas de hoje até o fim de `ate`, com as 5 primeiras (data e hora no fuso do escritório e o número do processo); só de processos ativos.
- `financeiro` (só com `FINANCEIRO_VISUALIZAR`; sem ela vem `null`): `receitas`, `despesas` e `saldo` com data no período (`dataDe` e `dataAte`, inclusive; padrão: o mês atual), incluindo as geradas por pagamento (RN19); `aReceber` e `aPagar` com as contas abertas, sem período: quantas, o saldo (valor menos o já pago) e o atrasado (RN18); `contasPendentes`, as abertas atrasadas ou vencendo, do vencimento mais antigo, com o nome do cliente na conta a receber.
- `dataDe` depois de `dataAte`, ou data inválida → `400`.

```json
{ "hoje": "2026-12-01",
  "clientes": { "ativos": 87 },
  "processos": { "ativos": 142, "suspensos": 3, "desativados": 5 },
  "atividades": { "pendentes": 13, "minhasPendentes": 4,
    "prazos": { "vencidos": 1, "proximos": 8, "ate": "2026-12-08" },
    "minhas": [ { "id": "…", "titulo": "Petição inicial", "status": "A_FAZER", "prioridade": "ALTA",
                  "prazo": "2026-12-03", "atrasada": false } ] },
  "agenda": { "ate": "2026-12-08", "prazos": { "vencidos": 0, "proximos": 3 },
    "audiencias": { "proximas": 1, "lista": [ { "id": "…", "processoId": "…",
      "numeroCnj": "0001234-28.2025.8.05.0001", "tipo": "CONCILIACAO",
      "dataHora": "2026-12-04T14:30:00-03:00", "local": "Sala 3" } ] } },
  "financeiro": { "periodo": { "de": "2026-12-01", "ate": "2026-12-31" },
    "receitas": 12500.00, "despesas": 4300.00, "saldo": 8200.00,
    "aReceber": { "contas": 9, "emAberto": 18000.00, "atrasadas": 2, "atrasado": 2000.00 },
    "aPagar": { "contas": 3, "emAberto": 5200.00, "atrasadas": 0, "atrasado": 0.00 },
    "vencimentoAte": "2026-12-08",
    "contasPendentes": [ { "id": "…", "tipo": "RECEBER", "descricao": "Parcela 2/3", "clienteId": "…",
      "cliente": "João Silva", "fornecedor": null, "saldo": 2000.00, "vencimento": "2026-11-20",
      "atrasada": true } ] } }
```

### Auditoria (HU12)

**`GET /api/auditoria`** com `AUDITORIA_VISUALIZAR`: `200` com a página de registros do escritório (20 por página, até 100), sempre do mais recente para o mais antigo. Filtros opcionais:
- `entidade` (`ESCRITORIO`, `USUARIO`, `GRUPO`, `CLIENTE`, `PROCESSO`, `ATIVIDADE`, `HONORARIO`, `CONTA_RECEBER`, `CONTA_PAGAR`, `RECEITA`, `DESPESA`) e `entidadeId`;
- `usuario` (quem fez) e `acao` (ex.: `GRUPO_RENOMEADO`, `USUARIO_DESATIVADO`);
- `de` e `ate` em ISO-8601 (ex.: `2026-11-28T00:00:00Z`), período fechado nas duas pontas.

```json
{ "content": [ { "id": "…", "usuarioId": "…", "acao": "GRUPO_RENOMEADO", "entidade": "GRUPO",
    "entidadeId": "…", "ocorridoEm": "2026-11-28T14:03:12.481Z",
    "antes": { "nome": "Financeiro" }, "depois": { "nome": "Contas" } } ],
  "page": { "size": 20, "number": 0, "totalElements": 1, "totalPages": 1 } }
```

`usuarioId` é nulo só no `ESCRITORIO_CADASTRADO` (cadastro público, antes de existir usuário). `de` depois de `ate`, valor desconhecido ou data inválida: `400`. Os registros chegam alguns instantes depois da operação, porque são gravados depois do commit. Não há rota para alterar ou excluir registros (RN23).

Toda rota sem regra explícita exige token (`401` sem ele); `403` (`/problemas/sem-permissao`) responde à falta de permissão (HU11).

**Controle de acesso em toda rota (HU11).** Cada endpoint declara a sua regra: uma permissão do catálogo, o papel de proprietário, só autenticação (perfil e logout) ou acesso público (cadastro e login). A permissão é verificada antes da busca: sem ela, a resposta é `403` mesmo para recurso de outro escritório ou inexistente; com ela, recurso de outro escritório responde `404`. A validação do corpo (`400`) vem antes da permissão. Do Actuator, só `/actuator/health` é público; os demais endpoints respondem `401` sem token e `403` com token.
