# Plano de Implementação – HU30 (Permissões individuais)

> **Escopo:** MVP (TCC), desejável · **Status:** Concluída (PR #43, `3e04d91`) · **Criado em:** 02/12/2026 · **Atualizado em:** 02/12/2026

## 1. A história

> **HU30:** Conceder/revogar permissões individuais. *(EP03, RF07, desejável)*

O backlog só tinha o título. Os critérios de aceitação foram escritos na implementação e estão no [Backlog do Produto §3](../../02-requisitos-e-backlog/backlog-do-produto.md).

**Requisitos relacionados:** RF07, RN04, RN06, RN02, RF10 (auditoria), CT24, Matriz de Permissões §1 e §3.

**Ponto de partida:** HU29 na `main` (PR #42, `b6d911a`).

---

## 2. Decisões

**D1. Só o proprietário.** Gerenciar permissões, inclusive as individuais, é operação exclusiva do proprietário (Matriz §3, RN04): as duas rotas exigem `hasRole('PROPRIETARIO')`. Quem tem o catálogo inteiro sem ser dono recebe `403`.

**D2. Vale no próximo login** *(decidido pelo autor em 02/12/2026)*. Como a troca de grupo (HU10) e as permissões do grupo (HU09): as permissões ficam no token, que continua valendo até expirar (até 15 minutos). As sessões não são encerradas.

**D3. Exceção redundante aceita e guardada** *(decidido pelo autor em 02/12/2026)*. Concedida que o grupo já dá ou revogada que ele não dá fica gravada e continua valendo se o grupo do usuário mudar. A mesma permissão nas duas listas é contraditória: `400`.

**D4. Dono dos dados e direção das dependências.** As exceções são da `autorizacao` (`permissao_individual`, `PermissaoIndividual`, serviço de domínio `PermissoesEfetivas`, como no diagrama de classes), que nunca depende da `identidade`. As rotas ficam na `identidade` (`/api/usuarios/{id}/permissoes`), que confere o usuário (existe no escritório, `404`; não é o proprietário, `422` `permissoes-do-proprietario`), trava-o `FOR UPDATE` (duas substituições não se cruzam) e chama a `AutorizacaoApi.definirPermissoesIndividuais`, informando o grupo.

**D5. Efetivas no login e no perfil.** `AutorizacaoApi.permissoesEfetivas(grupoId, usuarioId)` substitui `permissoesDoGrupo` no `LoginServico` (claim `permissoes`) e no `PerfilServico`. O grupo Proprietário continua com o catálogo inteiro, sem exceções (RN04).

**D6. Contrato.** `PUT` com as duas listas inteiras (`[]` limpa), como `PUT /api/grupos/{id}/permissoes`. `GET` mostra as do grupo, as concedidas, as revogadas e as efetivas, na ordem do catálogo.

**D7. Auditoria.** `PermissoesIndividuaisAlteradasEvent` (só quando algo muda) → `USUARIO_PERMISSOES_ALTERADAS` na entidade `USUARIO`, com `concedidas` e `revogadas` antes e depois.

**Fora do escopo:** encerrar as sessões na mudança (D2), exceções com prazo de validade, permissões individuais em massa.

---

## 3. Contrato

```
GET /api/usuarios/{id}/permissoes                               200 | 403 | 404               Proprietário
PUT /api/usuarios/{id}/permissoes  { concedidas, revogadas }    200 | 400 | 403 | 404 | 422   Proprietário
```

Detalhes em [Especificação da API](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md), seção "Permissões individuais (HU30)".

---

## 4. Código por módulo

### `autorizacao`
| Pacote | Classes |
|---|---|
| raiz (API) | `PermissoesDoUsuario`, `PermissoesIndividuaisAlteradasEvent`; `AutorizacaoApi.permissoesEfetivas`, `permissoesDoUsuario`, `definirPermissoesIndividuais` |
| `dominio.modelo` | `PermissaoIndividual`, `TipoPermissaoIndividual` |
| `dominio.servico` | `PermissoesEfetivas` |
| `dominio.repositorio` | `PermissaoIndividualRepositorio` |
| `aplicacao.casodeuso` | `DefinirPermissoesIndividuaisCasoDeUso` |
| `aplicacao.consulta` | `ConsultarPermissoesDoUsuarioCasoDeUso` |
| `adaptador.saida.persistencia` | `JpaPermissaoIndividualRepositorio`, `SpringPermissaoIndividualRepositorio` |

### `identidade`
- `PermissoesIndividuaisController` (com o request e o response), `PermissoesIndividuaisServico`, `PermissoesDoProprietarioException`; `UsuarioRepositorio.buscarParaAlterar`; `LoginServico` e `PerfilServico` com as efetivas.

### `auditoria`
- `USUARIO_PERMISSOES_ALTERADAS` em `AcaoAuditoria` e o método no `AuditoriaListener`.

### Banco
- `V22__criar_permissao_individual.sql`. Próxima migração: `V23`.

---

## 5. Testes

- `PermissoesEfetivasTest`: grupo + concedidas − revogadas; redundantes; grupo Proprietário com o catálogo inteiro; sem grupo.
- `PermissoesIndividuaisIT` (PostgreSQL real, 7 cenários, CT24 e CT163 a CT166).
- `ControleDeAcessoIT`: as duas rotas na tabela (proprietário) e no teste de `404` entre escritórios.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU30.
- `regras-de-negocio.md`: RN06 implementada.
- `especificacao-da-api.md`: rotas e seção "Permissões individuais (HU30)".
- `modelo-de-dados.md`: `permissao_individual`.
- `matriz-de-permissoes.md`: modelo com as exceções.
- `casos-de-teste.md`: CT163 a CT166.
- `manual-do-usuario.md`: seção "Permissões individuais".
- Backend: `CLAUDE.md`.

---

## 7. Situação (02/12/2026)
- Implementada na branch `feat/permissoes-individuais`, a partir da `main` (`b6d911a`): commit `90e0d08`, [PR #43](https://github.com/JandersonMota/tcc-backend-ads-ifba/pull/43) mergeado na `main` (`3e04d91`) em 02/12/2026.
- `./mvnw verify` verde: 347 testes unitários/arquitetura e 311 de integração (`PermissoesIndividuaisIT` com 7).
