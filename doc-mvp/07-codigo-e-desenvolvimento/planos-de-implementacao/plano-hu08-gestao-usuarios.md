# Plano de Implementação – HU08 (Gestão de usuários)

> **Escopo:** MVP (TCC) · **Status:** Concluída (PR #19, merge `1ba87fa`) · **Criado em:** 22/11/2026 · **Atualizado em:** 23/11/2026

## 1. A história

> **HU08:** Como proprietário, quero cadastrar, editar e desativar usuários para montar minha equipe. *(EP02, 5 pontos)*

**Critérios de aceitação** (escritos nesta HU, porque o backlog só tinha a história; aprovados pelo autor em 23/11/2026)
1. Dado que tenho `USUARIO_GERENCIAR`, quando cadastro um usuário com nome, e-mail, senha inicial e um grupo do meu escritório, então ele é criado ativo, nunca como proprietário, e já consegue entrar.
2. Dado que o plano está no limite de usuários ativos (Free: 2, RN09), quando tento cadastrar ou reativar um usuário, então recebo erro e nada muda.
3. Dado um usuário, quando edito nome ou e-mail, então os dados mudam e o login passa a ser o e-mail novo; e-mail já usado → `409`.
4. Dado um usuário ativo, quando o desativo, então ele não entra mais, os tokens que ele já tinha deixam de valer na hora, e os registros dele permanecem (RN08). Quando o reativo, ele volta a entrar. O proprietário não pode ser desativado.
5. Sem `USUARIO_GERENCIAR` → `403`; usuário de outro escritório → `404`.

**Requisitos relacionados:** RF04, RN03, RN05, RN08, RN09, Matriz de Permissões (`USUARIO_VISUALIZAR`, `USUARIO_GERENCIAR`).

**Ponto de partida:** HU07 na `main` (PR #15). O `TenantDoTokenFiltro` já consultava a porta de tokens revogados em toda requisição.

---

## 2. Decisões

**D1. Grupo escolhido no cadastro** *(decidido pelo autor em 22/11/2026)*. O `POST /api/usuarios` recebe `grupoId`, que precisa ser de um grupo do escritório (`AutorizacaoApi.grupoExiste`). Assim a equipe é montada em um passo só, e a HU10 fica apenas com a troca de grupo. Para o cliente descobrir os IDs, a HU08 traz `GET /api/grupos` (só leitura, com `USUARIO_GERENCIAR`). Criar e editar grupos continua na HU09.

**D2. Reativar faz parte da HU08** *(decidido pelo autor em 22/11/2026)*. `POST /api/usuarios/{id}/reativar` torna a desativação reversível, como é comum no mercado. Reativar também respeita o limite do plano.

**D3. Desativar derruba as sessões na hora.** A porta do filtro passou de `TokensRevogados` para `SessoesAtivas`, que verifica em uma única consulta, sob RLS:
- o token não foi revogado;
- o usuário existe e está ativo;
- o `iat` não é anterior a `usuario.sessoes_validas_desde`.

A coluna, criada na migração `V7`, é marcada ao desativar e truncada em segundos (a precisão do `iat`). Assim, reativar não devolve a validade dos tokens antigos. O número de consultas por requisição continua o mesmo do logout. Fica registrado no adendo da ADR-016.

**D4. Limite do plano lido do módulo `escritorio`.** O plano pertence ao escritório, então `EscritorioApi.limitesDoPlano()` devolve `LimitesDoPlano`, lido de `juridora.planos.free` (RN09: "os limites vêm de configuração"). A contagem de ativos usa `pg_advisory_xact_lock` com a chave do tenant da transação: duas inclusões simultâneas no mesmo escritório não passam juntas do limite, e escritórios diferentes não esperam um pelo outro.

**D5. Senha inicial definida por quem cadastra.** O MVP não envia e-mail (recuperação de senha está fora do escopo), então o proprietário informa a senha inicial. Trocar a própria senha fica para depois do MVP.

**D6. Regras de proteção:**
- o proprietário não pode ser desativado (`422`, RN03);
- ninguém desativa a si mesmo (`422`);
- o cadastro do proprietário só é alterado por ele mesmo (`403`; vale quando outro usuário receber `USUARIO_GERENCIAR` pela HU09);
- desativar ou reativar duas vezes não é erro.

**D7. Novos códigos HTTP.** Em `compartilhado.excecao`: `AcessoNegadoException` (403, mesmo `type` do `@PreAuthorize`), `RecursoNaoEncontradoException` (404) e `RegraNegocioException` (422), traduzidas pelo `TratadorErros`.

**D8. Listagem paginada.** `GET /api/usuarios` devolve `PagedModel` (`content` + `page`), com no máximo 100 por página. A ordenação só aceita `nome`, `email` e `ativo`; outros campos são ignorados, para não expor ordenação por colunas internas.

**Fora do escopo:** trocar o grupo (HU10), editar grupos (HU09), remover usuário (operação exclusiva do proprietário, sem HU no MVP), trocar ou redefinir senha, e auditoria das operações (HU12, que vai consumir eventos).

---

## 3. Contrato

```
GET  /api/usuarios?page&size&sort   USUARIO_VISUALIZAR   200 página
GET  /api/usuarios/{id}             USUARIO_VISUALIZAR   200 | 404
POST /api/usuarios                  USUARIO_GERENCIAR    201 + Location | 400 | 409 | 422 limite-do-plano
PUT  /api/usuarios/{id}             USUARIO_GERENCIAR    200 | 400 | 403 | 404 | 409
POST /api/usuarios/{id}/desativar   USUARIO_GERENCIAR    204 | 404 | 422 proprietario-nao-desativavel / auto-desativacao
POST /api/usuarios/{id}/reativar    USUARIO_GERENCIAR    204 | 404 | 422 limite-do-plano
GET  /api/grupos                    USUARIO_GERENCIAR    200 [{id, nome, padrao}]
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `compartilhado`
| Item | Papel |
|---|---|
| `AcessoNegadoException`, `RecursoNaoEncontradoException`, `RegraNegocioException` | 403, 404 e 422 no `TratadorErros` |
| `SessoesAtivas` (substitui `TokensRevogados`) | porta do filtro: `ativa(usuarioId, jti, emitidoEm)` |
| `TenantDoTokenFiltro` | lê também o `iat` e recusa a sessão que não vale mais |

### `escritorio` (DDD completo)
| Camada | Itens |
|---|---|
| API pública | `LimitesDoPlano`; `EscritorioApi.limitesDoPlano()` |
| `aplicacao` | `EscritorioFachada` (implementa a API); `ConsultarLimitesDoPlanoCasoDeUso` |
| `dominio.repositorio` | `EscritorioRepositorio.buscar` |
| `configuracao` | `PropriedadesPlanos` (`juridora.planos.free`) |

### `autorizacao` (DDD completo)
| Camada | Itens |
|---|---|
| API pública | `AutorizacaoApi.grupoExiste` |
| `aplicacao.consulta` | `ConsultarGruposCasoDeUso` (`listar`, `existe`) |
| `adaptador.entrada.web` | `GrupoController` (`GET /api/grupos`) |

### `identidade` (simplificado)
| Camada | Itens |
|---|---|
| `dominio` | `Usuario.membro`, `alterar`, `desativar`, `reativar`; `PoliticaSenha` (regras de senha reunidas); `ProprietarioNaoDesativavelException`, `UsuarioNaoEncontradoException`; porta `UsuarioRepositorio` (`atualizar`, `listar`, `contarAtivosComTrava`) |
| `aplicacao` | `GestaoUsuariosServico`; `DadosUsuario`; `LimiteDeUsuariosAtingidoException`, `AutoDesativacaoException` |
| `adaptador.saida.persistencia` | `JpaUsuarioRepositorio` (trava consultiva); `JdbcSessoesAtivas` |
| `adaptador.entrada.web` | `UsuarioController`, `CadastrarUsuarioRequest`, `AlterarUsuarioRequest`, `UsuarioResponse` |

### Banco
- `V7__adicionar_sessoes_validas_desde_usuario.sql`: coluna `usuario.sessoes_validas_desde`.

---

## 5. Testes

| Tipo | Teste | Critério |
|---|---|---|
| Unitário (`UsuarioTest`) | membro nasce ativo e não proprietário; proprietário não desativa; marca de sessões truncada em segundos e mantida ao reativar; edição valida o nome | 1, 3, 4 |
| Unitário (`GestaoUsuariosServicoTest`) | grupo escolhido; limite no cadastro e na reativação; grupo de outro escritório; senha curta antes do hash; só o proprietário altera o próprio cadastro; ninguém desativa a si mesmo; 404 de outro escritório | 1, 2, 4, 5 |
| Integração (`GestaoUsuariosIT`) | cadastro com `Location` e login do novo usuário; listagem paginada; 400 com campos; grupo de outro escritório; 409 de e-mail | 1, 3 |
| Integração | limite do plano no cadastro e na reativação | 2 |
| Integração | edição troca o login; 409 ao editar | 3 |
| Integração | desativar derruba o token na hora, impede login e mantém o registro; reativar devolve o acesso sem ressuscitar o token antigo; proprietário não desativa; desativar duas vezes | 4 |
| Integração | Advogado só consulta (403 nas demais e em `/api/grupos`); sem token 401; outro escritório 404 em todas as operações e não aparece na listagem; grupos listados | 5 |
| Existentes | `LogoutIT`, `LoginIT` e demais continuam passando com a porta `SessoesAtivas` | — |

---

## 6. Documentação atualizada
- `backlog-do-produto.md`: critérios de aceitação da HU08.
- `especificacao-da-api.md`: rotas de usuários e grupos e §3 "Gestão de usuários".
- `modelo-de-dados.md`: `usuario.sessoes_validas_desde` e a `V7`; próximas migrações renumeradas (`V8` em diante).
- `adrs.md`: adendo da ADR-016 (`SessoesAtivas`).
- `politica-de-seguranca.md`: desativação encerra as sessões.
- Backend: `CLAUDE.md` e skill `references/multi-tenancy.md` (exceções, limite do plano, sessões, próxima migração `V8`).

---

## 7. Situação (23/11/2026)
- Implementada na branch `feat/gestao-usuarios` e mergeada na `main` pelo PR #19 (merge `1ba87fa`), com CI verde.
- `./mvnw verify` verde: 68 testes unitários/arquitetura e 99 de integração (`UsuarioTest` com 6, `GestaoUsuariosServicoTest` com 9, `GestaoUsuariosIT` com 15).
- Critérios de aceitação aprovados pelo autor em 23/11/2026.
