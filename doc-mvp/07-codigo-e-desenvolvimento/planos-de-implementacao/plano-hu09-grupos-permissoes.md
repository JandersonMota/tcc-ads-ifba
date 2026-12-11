# Plano de Implementação – HU09 (Grupos e permissões)

> **Escopo:** MVP (TCC) · **Status:** Concluída – mergeada na `main` (PR #20, `444b0ec`) · **Criado em:** 24/11/2026 · **Atualizado em:** 26/11/2026

## 1. A história

> **HU09:** Como proprietário, quero criar grupos personalizados e editar as permissões dos grupos para controlar o que cada perfil pode fazer. *(EP03, 5 pontos)*

**Critérios de aceitação** (escritos nesta HU, porque o backlog só tinha a história; aprovados pelo autor em 24/11/2026 com um ajuste: grupos padrão podem ser renomeados e excluídos, ver D3)
1. Dado que sou o proprietário, quando crio um grupo com nome e permissões do catálogo, então ele passa a existir no meu escritório e quem for colocado nele recebe essas permissões ao entrar. Nome repetido no escritório (sem diferenciar maiúsculas) → `409`; permissão fora do catálogo → `400`.
2. Dado um grupo padrão ou personalizado, quando substituo as suas permissões, então os usuários do grupo recebem as novas no próximo login. O grupo Proprietário mantém todas as permissões (`422`). Grupos padrão e personalizados podem ser renomeados, menos o Proprietário (`422`).
3. Dado um grupo padrão ou personalizado sem usuários, quando o excluo, então ele deixa de existir. Grupo com usuários, inclusive desativados, não é excluído (`422`, RN07), e o Proprietário nunca é excluído (`422`).
4. Usuário que não é o proprietário, mesmo com todas as permissões, recebe `403` ao gerenciar grupos (RN04, RN05); grupo de outro escritório → `404`.

**Requisitos relacionados:** RF05, RF06, RN04, RN05, RN07, Matriz de Permissões.

**Ponto de partida:** HU08 na `main` (PR #19). O `GET /api/grupos` (só leitura) e a `AutorizacaoApi.grupoExiste` já existiam.

---

## 2. Decisões

**D1. Exclusão de grupo entra na HU09** *(decidido pelo autor em 24/11/2026)*. Fecha o CRUD de grupos previsto na Especificação da API. A RN07 deixa de ser proposta: um grupo só sai sem usuários, e o Proprietário nunca sai (D3).

**D2. Operações exclusivas do proprietário viram um papel.** O conversor do JWT acrescenta `ROLE_PROPRIETARIO` quando a claim `proprietario` é `true` (`Autoridades.PAPEL_PROPRIETARIO`, em `compartilhado.infraestrutura.seguranca`). As rotas de grupos usam `@PreAuthorize("hasRole('PROPRIETARIO')")`. Com o prefixo `ROLE_`, nenhuma permissão do catálogo se confunde com o papel, e dar todas as permissões a alguém não o torna proprietário (RN05). O mesmo papel vai proteger as outras operações exclusivas (backup, exportação, remoção de usuário).

**D3. Só o grupo Proprietário é intocável** *(ajustado pelo autor em 24/11/2026)*. Na primeira versão os grupos padrão não podiam ser renomeados nem excluídos; o autor decidiu que podem, como os personalizados, e a exclusão continua exigindo grupo sem usuários (RN07). Eles seguem com `padrao = true`, que só registra a origem (criados no cadastro). A Matriz diz que a distribuição padrão "pode ser alterada pelo proprietário", então as permissões de Gerente, Advogado, Estagiário e Usuário também mudam. O Proprietário é a exceção: não é renomeado, não é excluído e mantém todas as permissões, porque a RN04 garante ao dono todas as permissões (mexer nelas poderia tirar dele o acesso à gestão de usuários). Ele é reconhecido por `padrao = true` e pelo nome; como não muda de nome nem sai e o nome é único sem diferenciar maiúsculas, nenhum outro grupo padrão renomeado assume o nome "Proprietário" (`409`). A exceção passou a se chamar `GrupoProprietarioProtegidoException` (`/problemas/grupo-proprietario-protegido`).

**D4. `PUT /api/grupos/{id}/permissoes` substitui o conjunto inteiro.** É idempotente e simples para a tela de checkboxes. Lista vazia é válida (grupo sem permissões); campo ausente é `400`. Os códigos são validados contra o enum `Permissao`; desconhecido é `400` com o código no `detail`.

**D5. Nome único sem diferenciar maiúsculas.** "Financeiro" e "financeiro" seriam indistinguíveis na tela. A migração `V8` troca o `UNIQUE (tenant_id, nome)` da V4 pelo índice único `ux_grupo_tenant_nome` em `(tenant_id, lower(nome))`. A violação vira `409` (`/problemas/grupo-ja-existe`), como o e-mail na HU05. O nome é aparado (`strip`) antes de gravar.

**D6. "Tem usuários?" é perguntado à identidade por uma porta.** A `autorizacao` não pode depender da `identidade` (HU05). Ela declara a interface `MembrosDoGrupo` na sua API pública, e a `identidade` a implementa (`JpaMembrosDoGrupo`), mantendo a dependência `identidade → autorizacao`. Desativados contam: eles mantêm o grupo e podem ser reativados (RN08).

**D7. Exclusão e cadastro de usuário não se cruzam.** A exclusão trava o grupo com `FOR UPDATE` antes de contar os usuários. `AutorizacaoApi.grupoExiste`, chamada pela identidade dentro da transação que grava o usuário, passou a travar o grupo com `FOR SHARE`. Ou o usuário entra primeiro e a exclusão é recusada (`422`), ou o grupo some primeiro e o cadastro é recusado (`400`). A HU10 (troca de grupo) reaproveita a mesma garantia. Renomear e editar permissões também travam o grupo, para o evento ter o "antes" correto.

**D8. Mudança de permissão vale no próximo login.** As permissões ficam no token (ADR-014), então a mudança chega aos usuários em até 15 minutos. Já era a decisão da HU06 (D3). Derrubar as sessões a cada edição tiraria todos do grupo do sistema, o que é desproporcional para o MVP.

**D9. Eventos para a auditoria.** Cada alteração publica um evento no pacote raiz da `autorizacao`: `GrupoCriadoEvent`, `GrupoRenomeadoEvent`, `PermissoesDoGrupoAlteradasEvent` (permissões antes e depois) e `GrupoExcluidoEvent`. Todos levam `tenantId` e `executadoPor`. Ainda não há consumidor; a HU12 vai gravá-los em `registro_auditoria`. Gravar o mesmo nome ou o mesmo conjunto não gera evento.

**Fora do escopo:** trocar o grupo de um usuário (HU10), permissões individuais (RF07, desejável), auditoria dos eventos (HU12) e derrubar sessões quando as permissões mudam (D8).

---

## 3. Contrato

```
GET    /api/permissoes              Proprietário        200 [códigos]
GET    /api/grupos                  USUARIO_GERENCIAR   200 [{id, nome, padrao}]          (HU08)
GET    /api/grupos/{id}             Proprietário        200 {id, nome, padrao, permissoes} | 404
POST   /api/grupos                  Proprietário        201 + Location | 400 | 409 grupo-ja-existe
PUT    /api/grupos/{id}             Proprietário        200 | 400 | 404 | 409 | 422 grupo-proprietario-protegido
PUT    /api/grupos/{id}/permissoes  Proprietário        200 | 400 | 404 | 422 grupo-proprietario-protegido
DELETE /api/grupos/{id}             Proprietário        204 | 404 | 422 grupo-proprietario-protegido / grupo-com-usuarios
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `compartilhado`
| Item | Papel |
|---|---|
| `Autoridades` | constante `PAPEL_PROPRIETARIO` (`ROLE_PROPRIETARIO`) |
| `SegurancaConfiguracao` | o conversor acrescenta o papel quando a claim `proprietario` é `true` |

### `autorizacao` (DDD completo)
| Camada | Itens |
|---|---|
| API pública | `MembrosDoGrupo` (porta implementada pela identidade); eventos `GrupoCriadoEvent`, `GrupoRenomeadoEvent`, `PermissoesDoGrupoAlteradasEvent`, `GrupoExcluidoEvent`; `grupoExiste` passa a travar o grupo |
| `dominio.modelo` | `Grupo.personalizado`, `renomear`, `definirPermissoes`, `garantirExcluivel`, `ehProprietario`; `Permissao.doCodigo`, `dosCodigos`, `codigos`; `GrupoProprietarioProtegidoException`, `GrupoComUsuariosException`, `GrupoNaoEncontradoException`, `NomeDeGrupoJaUsadoException` |
| `dominio.repositorio` | `GrupoRepositorio.atualizar`, `remover`, `buscarParaAlterar` (`FOR UPDATE`); `existe` com `FOR SHARE` |
| `aplicacao` | `CriarGrupoCasoDeUso`, `RenomearGrupoCasoDeUso`, `DefinirPermissoesDoGrupoCasoDeUso`, `ExcluirGrupoCasoDeUso`; `CriarGrupoComando`; `ConsultarGruposCasoDeUso.detalhar` e `catalogo`; `DetalheGrupo` |
| `adaptador.saida.persistencia` | `JpaGrupoRepositorio` (traduz `ux_grupo_tenant_nome` em `409`, travas) |
| `adaptador.entrada.web` | `GrupoController` (novas rotas), `PermissaoController`, `CriarGrupoRequest`, `RenomearGrupoRequest`, `DefinirPermissoesRequest`, `DetalheGrupoResponse` |

### `identidade` (simplificado)
| Camada | Itens |
|---|---|
| `adaptador.saida.persistencia` | `JpaMembrosDoGrupo` (implementa `MembrosDoGrupo`); `SpringUsuarioRepositorio.existsByGrupoId` |

### Banco
- `V8__nome_grupo_unico_sem_caixa.sql`: índice único `ux_grupo_tenant_nome` em `(tenant_id, lower(nome))` no lugar de `uk_grupo_tenant_nome`.

---

## 5. Testes

| Tipo | Teste | Critério |
|---|---|---|
| Unitário (`GrupoTest`, 14) | personalizado com nome aparado; nome vazio ou longo; renomear, trocar permissões e excluir personalizado; padrão (menos o Proprietário) renomeia e exclui; Proprietário não renomeia nem exclui; Gerente aceita o catálogo completo; Proprietário não muda; personalizado chamado "Proprietário" não ganha a proteção; conversão de códigos | 1, 2, 3 |
| Integração (`GruposIT`, 17) | criar com `Location` e permissões no login do membro; grupo vazio; `409` sem diferenciar maiúsculas (inclusive com nome de padrão); mesmo nome em outro escritório; `400` de nome e de permissão; catálogo | 1 |
| Integração | editar padrão vale no próximo login; `[]` retira tudo e campo ausente é `400`; Proprietário intocável; renomear personalizado e padrão; `409` de nome repetido, inclusive ao dar a outro padrão o nome "Proprietário"; Proprietário `422` | 2 |
| Integração | excluir sem usuários (e o grupo excluído não recebe usuário); com usuário desativado `422`; padrão sem usuários excluído e com usuários `422`; Proprietário `422` | 3 |
| Integração | não proprietário com todas as permissões: lista grupos, mas recebe `403` nas seis operações exclusivas; sem token `401`; outro escritório `404` em todas e fora da listagem | 4 |
| Existentes | `GestaoUsuariosIT`, `LoginIT`, `ModularidadeTest`, `CamadasTest` e demais continuam passando | — |

---

## 6. Documentação atualizada
- `backlog-do-produto.md`: critérios de aceitação da HU09.
- `regras-de-negocio.md`: RN07 confirmada (sem "proposta"): grupos padrão e personalizados renomeiam e saem sem usuários (desativados contam); o Proprietário não.
- `especificacao-da-api.md`: rota `GET/PUT/DELETE /api/grupos/{id}` e §3 "Grupos e permissões (HU09)".
- `modelo-de-dados.md`: índice `ux_grupo_tenant_nome` e a `V8`; próximas migrações renumeradas (`V9` em diante).
- `matriz-de-permissoes.md`: papel `ROLE_PROPRIETARIO` e Proprietário com permissões fixas.
- Backend: `CLAUDE.md` e skill `references/multi-tenancy.md` (papel do proprietário, próxima migração `V9`).

---

## 7. Situação (26/11/2026)
- Commit `137e452` na branch `feat/grupos-permissoes`; PR #20 mergeado na `main` em 26/11/2026 (`444b0ec`).
- `./mvnw verify` verde: 83 testes unitários/arquitetura e 116 de integração (`GrupoTest` com 14, `GruposIT` com 17).
- Critérios aprovados pelo autor com o ajuste da D3 (grupos padrão renomeáveis e excluíveis).
