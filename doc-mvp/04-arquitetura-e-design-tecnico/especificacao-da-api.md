# Especificação da API REST

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 28/11/2026

A especificação definitiva é gerada a partir do código em **OpenAPI 3** com **SpringDoc OpenAPI 3.2.1** ([ADR-011](adrs.md#adr-011)): JSON em `/v3/api-docs` e interface **Swagger UI** em `/swagger-ui.html`, com autenticação Bearer (JWT). Essas rotas ficam disponíveis nos perfis `local` e `demo` e desativadas em produção. Este documento define convenções e o mapa de endpoints.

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
| GET | `/api/perfil` | Dados e permissões efetivas do usuário | Autenticado |
| GET/PUT | `/api/escritorio` | Dados do escritório | Proprietário |

### Usuários, grupos e permissões
| Método | Caminho | Permissão |
|---|---|---|
| GET/POST | `/api/usuarios` | `USUARIO_VISUALIZAR` / `USUARIO_GERENCIAR` |
| GET/PUT | `/api/usuarios/{id}` | `USUARIO_VISUALIZAR` / `USUARIO_GERENCIAR` |
| PUT | `/api/usuarios/{id}/grupo` | `USUARIO_GERENCIAR` (HU10: trocar o grupo) |
| POST | `/api/usuarios/{id}/desativar` | `USUARIO_GERENCIAR` |
| POST | `/api/usuarios/{id}/reativar` | `USUARIO_GERENCIAR` |
| GET | `/api/grupos` | `USUARIO_GERENCIAR` (HU08: escolher o grupo do usuário novo) |
| POST | `/api/grupos` | Proprietário |
| GET/PUT/DELETE | `/api/grupos/{id}` | Proprietário |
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
| GET/POST | `/api/processos/{id}/prazos` | *a classificar* |
| GET/POST | `/api/processos/{id}/audiencias` | *a classificar* |

### Atividades
| Método | Caminho | Permissão |
|---|---|---|
| GET | `/api/atividades?responsavel=eu&status=&prioridade=&clienteId=&processoId=` | `ATIVIDADE_VISUALIZAR` (HU18, HU21) |
| POST | `/api/atividades` | `ATIVIDADE_CRIAR` (HU18) |
| GET/PUT/DELETE | `/api/atividades/{id}` | `ATIVIDADE_VISUALIZAR` / `ATIVIDADE_EDITAR` / `ATIVIDADE_EXCLUIR` (HU18) |
| POST | `/api/atividades/{id}/delegar` | `ATIVIDADE_DELEGAR` (HU19) |
| POST | `/api/atividades/{id}/iniciar`, `/concluir`, `/reabrir`, `/retomar`, `/bloquear`, `/desbloquear`, `/cancelar` | `ATIVIDADE_EDITAR` ou responsável (HU20) |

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
| `401` – Problem Details, `type` `/problemas/nao-autenticado` | sem token; token expirado, adulterado, de outra chave, de outro emissor ou encerrado no logout; usuário desativado depois do login (vale para qualquer rota, HU08) |

### `POST /api/autenticacao/sair` (HU07)

Autenticado, sem corpo. Encerra o token enviado no cabeçalho `Authorization` até ele expirar ([ADR-016](adrs.md#adr-016)). Outros logins do mesmo usuário continuam valendo.

| Resposta | Quando |
|---|---|
| `204 No Content` | token válido: a partir daqui ele responde `401` em qualquer rota |
| `401` – Problem Details, `type` `/problemas/nao-autenticado` | sem token, token inválido ou já encerrado |

### Gestão de usuários (HU08)

Usuário de outro escritório responde `404` (`/problemas/usuario-nao-encontrado`) em todas as operações. Ler exige `USUARIO_VISUALIZAR`; as demais operações exigem `USUARIO_GERENCIAR` (sem a permissão: `403`).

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

**`PUT /api/usuarios/{id}/grupo`** com `{ "grupoId" }` (HU10): `200` com o usuário. As permissões do grupo novo valem a partir do próximo login, porque ficam no token (até 15 minutos). Escolher o grupo atual responde `200` sem mudar nada. Respostas de erro: `400` (grupo ausente ou que não é do escritório), `404` (usuário de outro escritório) e `422`:
- `/problemas/grupo-reservado-ao-proprietario`: o usuário é o proprietário, que não sai do grupo Proprietário, ou o grupo escolhido é o Proprietário;
- `/problemas/auto-troca-de-grupo`: ninguém troca o próprio grupo.

**`POST /api/usuarios/{id}/desativar`**: `204`, mesmo se o usuário já estava desativado. O usuário não entra mais, e os tokens que já tinha passam a receber `401` na próxima requisição; os registros dele permanecem (RN08). Erros `422`:
- `/problemas/proprietario-nao-desativavel`: o proprietário não pode ser desativado;
- `/problemas/auto-desativacao`: ninguém desativa a si mesmo.

**`POST /api/usuarios/{id}/reativar`**: `204`, mesmo se o usuário já estava ativo. Erro `422` (`/problemas/limite-do-plano`) quando o plano já está no limite. Os tokens emitidos antes da desativação continuam inválidos.

**`GET /api/grupos`**: `200` com `[{ "id", "nome", "padrao" }]`, em ordem de nome.

### Grupos e permissões (HU09)

Criar, consultar, renomear, editar permissões e excluir grupos são operações exclusivas do proprietário (RN04): o token dele carrega o papel `ROLE_PROPRIETARIO`, derivado da claim `proprietario`. Nenhuma permissão atribuível dá esse acesso, nem todas juntas (RN05): os demais recebem `403` (`/problemas/sem-permissao`). Grupo de outro escritório responde `404` (`/problemas/grupo-nao-encontrado`) em todas as operações.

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

Só `numeroCnj` é obrigatório; o resto pode ser completado depois. O número precisa ter o dígito verificador certo e um segmento e tribunal que existam (RN11). O tribunal não é enviado: sai do `J.TR` do número (`8.05` → `TJBA`, `5.05` → `TRT5`, `4.01` → `TRF1`). `valorCausa` não é negativo e tem até 2 casas; `dataDistribuicao` não fica no futuro nem antes do ano do número. A resposta traz `{ "id", "numeroCnj", "tribunal", "comarca", "vara", "classe", "assunto", "valorCausa", "dataDistribuicao", "status", "cadastradoEm" }`, com `status` `ATIVO`, `SUSPENSO` ou `DESATIVADO`.

**`GET /api/processos?busca=&status=&page=0&size=20&sort=cadastradoEm,desc`**: página de processos, de todos os status por padrão, do cadastrado mais recente ao mais antigo. `status` filtra um status; `busca` procura o trecho no número (com ou sem pontuação), na classe ou no assunto (sem diferenciar maiúsculas). A ordenação aceita `numeroCnj`, `tribunal`, `status`, `dataDistribuicao` e `cadastradoEm`.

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

Publica `AtividadeDelegadaEvent` (para a notificação do RN17, quando existir) e registra `ATIVIDADE_DELEGADA` na auditoria, com o `responsavelId` antes e depois.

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

### Auditoria (HU12)

**`GET /api/auditoria`** com `AUDITORIA_VISUALIZAR`: `200` com a página de registros do escritório (20 por página, até 100), sempre do mais recente para o mais antigo. Filtros opcionais:
- `entidade` (`ESCRITORIO`, `USUARIO`, `GRUPO`, `CLIENTE`, `PROCESSO`, `ATIVIDADE`) e `entidadeId`;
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
