# Plano de Implementação – HU12 (Registro de auditoria)

> **Escopo:** MVP (TCC) · **Status:** Concluída (PR #25, `ef2778a`) · **Criado em:** 28/11/2026 · **Atualizado em:** 28/11/2026

## 1. A história

> **HU12:** Como proprietário, quero consultar o registro de auditoria (quem, quando, o quê, valores antes/depois) para acompanhar as alterações. *(EP04, 5 pontos)*

**Critérios de aceitação** (escritos nesta HU, porque o backlog só tinha a história; decisões do autor em 28/11/2026, ver D1 e D2)
1. Dado que altero dados do escritório (usuários, grupos e permissões, troca de grupo, cadastro do escritório), então a operação fica registrada com quem fez, quando, o quê (ação, entidade e identificador) e os valores antes e depois. Operação sem mudança ou recusada não gera registro.
2. Dado que tenho `AUDITORIA_VISUALIZAR`, quando consulto a auditoria, então vejo os registros do meu escritório, do mais recente para o mais antigo, paginados, com filtros por entidade, identificador, usuário, ação e período. Sem a permissão → `403`.
3. Registros de outro escritório nunca aparecem (RN02).
4. Registros não podem ser alterados nem excluídos, nem pela API nem no banco (RN23).

**Requisitos relacionados:** RF10, RNF05, RN23, RN24, ADR-007, Matriz de Permissões.

**Ponto de partida:** HU11 na `main` (PR #24). As HU09 e HU10 já publicavam eventos de grupos e de troca de grupo, ainda sem consumidor.

---

## 2. Decisões

**D1. A consulta exige `AUDITORIA_VISUALIZAR`** *(decidido pelo autor em 28/11/2026)*. É a permissão do catálogo prevista na Especificação da API e na Matriz: por padrão só o grupo Proprietário a tem, e o dono pode dá-la a outro grupo (ex.: compliance). Não é operação exclusiva do proprietário.

**D2. São auditadas as alterações de dados** *(decidido pelo autor em 28/11/2026)*: cadastro do escritório; cadastro, edição, troca de grupo, desativação e reativação de usuário; criação, renomeação, alteração de permissões e exclusão de grupo. Login e logout ficam fora: a história fala em "acompanhar as alterações", e o login que falha nem tem escritório confiável. As próximas HUs (clientes, processos, financeiro) acrescentam os seus eventos.

**D3. Listener assíncrono depois do commit, com o Event Publication Registry** (ADR-007, skill de eventos). `AuditoriaListener` (`@Async` + `@TransactionalEventListener`, sem `@Transactional`) define o tenant do evento e chama `RegistrarAuditoriaServico`. A operação não espera nem falha por causa da auditoria. A publicação fica em `event_publication` até a gravação terminar; se falhar, continua pendente e é reentregue ao reiniciar (`republish-outstanding-events-on-restart`). O `@EnableAsync` fica no `compartilhado` (`AssincronoConfiguracao`), e o desligamento espera as tarefas em andamento (`spring.task.execution.shutdown`).

**D4. Gravação idempotente.** Como o mesmo evento pode ser entregue de novo, a tabela tem a chave única `(tenant_id, acao, entidade_id, ocorrido_em)` e a gravação usa `ON CONFLICT DO NOTHING`.

**D5. Uma ação por fato de negócio.** `acao` diz o fato (`GRUPO_RENOMEADO`, `USUARIO_DESATIVADO`...) em vez de só "alteração", e `entidade` diz o tipo (`ESCRITORIO`, `USUARIO`, `GRUPO`). `dados_alterados` guarda `{"antes": {...}, "depois": {...}}` só com os campos que o fato muda; `antes` é vazio na criação e `depois` é vazio na exclusão. Senha nunca entra no evento nem no registro.

**D6. Eventos novos na `identidade`.** `UsuarioCadastradoEvent`, `UsuarioAlteradoEvent`, `UsuarioDesativadoEvent` e `UsuarioReativadoEvent` (pacote raiz). Só são publicados quando algo muda: salvar os mesmos dados, desativar quem já está desativado ou reativar quem está ativo não gera evento. O cadastro do escritório publica `UsuarioCadastradoEvent` do proprietário com ele mesmo como autor.

**D7. Cadastro do escritório sem usuário.** `ESCRITORIO_CADASTRADO` vem do `EscritorioCadastradoEvent`, publicado antes de o proprietário existir, então `usuario_id` é nulo só nesse registro. O `USUARIO_CADASTRADO` do proprietário, na mesma transação, identifica quem fez.

**D8. Somente inserção em duas camadas (RN23).** O `app_user` perde `UPDATE`, `DELETE` e `TRUNCATE` na tabela (`REVOKE`), e gatilhos recusam essas operações de qualquer papel, inclusive do `app_owner`. A API não tem rota de alteração nem exclusão.

**D9. JDBC em vez de JPA**, como o `token_revogado`: só há inserção e leitura, e os dados ficam em JSONB. A leitura filtra pelo tenant da execução, além do RLS (consultas JDBC não recebem o filtro do Hibernate). `id` é `uuidv7()` (PostgreSQL 18), ordenado no tempo.

**D10. Consulta.** `GET /api/auditoria` paginado (20 por página, até 100), sempre do mais recente para o mais antigo (ordenação pedida é ignorada). Filtros opcionais `entidade`, `entidadeId`, `usuario`, `acao`, `de` e `ate` (ISO-8601, período fechado nas duas pontas); `de` depois de `ate`, entidade ou ação desconhecida e data inválida → `400`. A resposta traz `usuarioId`; o nome sai da gestão de usuários (`GET /api/usuarios/{id}`), para a auditoria não depender da identidade.

**Fora do escopo:** retenção de 90 dias (proposta do modelo de negócio), auditoria de login/logout e de acessos negados, nome do usuário na resposta e exportação da auditoria (portabilidade, desejável).

---

## 3. Contrato

```
GET /api/auditoria?entidade=&entidadeId=&usuario=&acao=&de=&ate=&page=&size=
    AUDITORIA_VISUALIZAR   200 { content: [registro], page } | 400 | 401 | 403

registro: { id, usuarioId, acao, entidade, entidadeId, ocorridoEm, antes: {...}, depois: {...} }
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `auditoria` (simplificado)
| Pacote | Classes |
|---|---|
| `dominio` | `AcaoAuditoria`, `EntidadeAuditada`, `NovoRegistroAuditoria`, `RegistroAuditoria`, `FiltroAuditoria`, `RegistroAuditoriaRepositorio` (porta) |
| `aplicacao` | `RegistrarAuditoriaServico`, `ConsultarAuditoriaServico` |
| `adaptador.entrada.evento` | `AuditoriaListener` |
| `adaptador.entrada.web` | `AuditoriaController`, `RegistroAuditoriaResponse` |
| `adaptador.saida.persistencia` | `JdbcRegistroAuditoriaRepositorio` |

### `identidade`
- Eventos novos no pacote raiz (D6), publicados pelo `GestaoUsuariosServico` e pelo `CadastroEscritorioTransacional`.

### `compartilhado`
- `AssincronoConfiguracao` (`@EnableAsync`).

### Banco
- `V9__criar_registro_auditoria.sql`: tabela com `tenant_id` (DEFAULT do tenant da transação), índices por tenant, RLS, chave única do fato, `REVOKE` e gatilhos de somente inserção. A próxima migração passa a ser a `V10`.

---

## 5. Testes

- `GestaoUsuariosServicoTest`: eventos de cadastro, edição, desativação e reativação, e nenhum evento quando nada muda.
- `AuditoriaIT` (PostgreSQL real, RLS): registros do cadastro do escritório, da gestão de usuários e dos grupos, com antes/depois e autor; operação sem mudança ou recusada sem registro; entrega concluída no Event Publication Registry; filtros, paginação e ordem; `400`; isolamento entre escritórios; `403` sem a permissão e `200` com ela sem ser proprietário; sem rota de alteração.
- `RegistroAuditoriaIT`: `UPDATE`, `DELETE` e `TRUNCATE` recusados para o `app_user` e para o `app_owner`; mesmo fato gravado duas vezes vira um registro; sem tenant não grava nem lê.
- `ControleDeAcessoIT`: a rota entra na tabela de rotas protegidas; `RlsTodaTabelaNegocioIT`: a tabela entra na lista conhecida.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU12.
- `casos-de-teste.md`: §7 com os CT44 a CT46 ajustados e CT78 a CT82.
- `especificacao-da-api.md`: `GET /api/auditoria`.
- `modelo-de-dados.md`: `registro_auditoria` e a ordem das migrações (`V9`).
- `regras-de-negocio.md`: RN23 e RN24 confirmadas.
- `adrs.md`: ADR-007 com a implementação.
- `matriz-de-permissoes.md`: `AUDITORIA_VISUALIZAR` atribuível.
- Backend: `CLAUDE.md` e a skill de arquitetura (eventos).

---

## 7. Situação (28/11/2026)
- Implementada na branch `feat/auditoria`, a partir da `main` (`dd9d60b`).
- `./mvnw verify` verde: 102 testes unitários/arquitetura e 153 de integração (`AuditoriaIT` com 12, `RegistroAuditoriaIT` com 8).
- Decisões D3 a D10 revisadas e aprovadas pelo autor em 28/11/2026.
- Mergeada na `main` pelo PR #25 (`ef2778a`) em 28/11/2026, com CI verde.
