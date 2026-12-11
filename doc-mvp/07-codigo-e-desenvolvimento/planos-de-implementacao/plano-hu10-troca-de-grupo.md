# Plano de Implementação – HU10 (Atribuir grupo ao usuário)

> **Escopo:** MVP (TCC) · **Status:** Concluída – mergeada na `main` (PR #21, `08c4bb6`) · **Criado em:** 26/11/2026 · **Atualizado em:** 26/11/2026

## 1. A história

> **HU10:** Como proprietário, quero atribuir um grupo a cada usuário para definir suas permissões. *(EP03, 2 pontos)*

**Critérios de aceitação** (escritos nesta HU, porque o backlog só tinha a história; decisões do autor em 26/11/2026, ver D2, D3 e D4)
1. Dado um usuário do meu escritório, quando o coloco em outro grupo, então ele recebe as permissões desse grupo a partir do próximo login. Escolher o grupo atual não é erro.
2. Grupo que não é do escritório, ou ausente → `400`; usuário de outro escritório → `404`.
3. O grupo Proprietário é reservado ao dono: o proprietário não sai dele, e nenhum outro usuário entra nele, nem na troca nem no cadastro (`422`).
4. Quem tem `USUARIO_GERENCIAR` troca o grupo dos outros, mas não o próprio (`422`); sem a permissão → `403`.

**Requisitos relacionados:** RF04, RF05, RN03, RN04, RN05, RN07, Matriz de Permissões.

**Ponto de partida:** HU09 no PR #20 (`feat/grupos-permissoes`); a branch da HU10 saiu dela. A atribuição inicial do grupo já existia no cadastro (HU08, D1), então a HU10 cuida da **troca**.

---

## 2. Decisões

**D1. Rota própria para a troca.** `PUT /api/usuarios/{id}/grupo` com `{ "grupoId" }`. O `PUT /api/usuarios/{id}` continua só com nome e e-mail (HU08). Assim a troca de grupo, que muda permissões, fica separada da edição do cadastro e tem regras e evento próprios.

**D2. A troca exige `USUARIO_GERENCIAR`** *(decidido pelo autor em 26/11/2026)*. É a mesma permissão que escolhe o grupo no cadastro (HU08), então quem monta a equipe também a reorganiza. Por padrão só o grupo Proprietário tem essa permissão (Matriz §4); se o proprietário a der a outro grupo, os membros desse grupo também trocam grupos. O risco de alguém se promover fica limitado pela D3 (ninguém entra no grupo Proprietário) e pela D5 (ninguém troca o próprio grupo).

**D3. O grupo Proprietário é reservado ao dono** *(decidido pelo autor em 26/11/2026)*. O proprietário não sai dele, porque a RN04 garante ao dono todas as permissões. Nenhum outro usuário entra nele: ter todas as permissões não torna ninguém proprietário (RN05), e o grupo representa o dono. A regra vale para a troca e também para o cadastro da HU08, que até então permitia colocar um membro nesse grupo. A identidade pergunta à autorizacao por `AutorizacaoApi.ehGrupoProprietario`. Erro `422` `/problemas/grupo-reservado-ao-proprietario` (`GrupoReservadoAoProprietarioException`).

**D4. A troca vale no próximo login** *(decidido pelo autor em 26/11/2026)*. É a mesma regra da HU09 (D8): as permissões ficam no token (ADR-014), então o usuário recebe as do grupo novo em até 15 minutos. Não derrubamos as sessões dele.

**D5. Ninguém troca o próprio grupo.** É a mesma lógica do "ninguém desativa a si mesmo" da HU08: quem gerencia usuários não muda as próprias permissões. Erro `422` `/problemas/auto-troca-de-grupo` (`AutoTrocaDeGrupoException`). O proprietário já está coberto pela D3.

**D6. A troca e a exclusão do grupo não se cruzam.** A troca chama `AutorizacaoApi.grupoExiste` dentro da transação que grava o usuário, e essa chamada trava o grupo novo com `FOR SHARE` (HU09, D7). Ou o usuário entra primeiro e a exclusão é recusada (`422`), ou o grupo some primeiro e a troca é recusada (`400`). O grupo antigo não precisa de trava: sair dele nunca impede a exclusão.

**D7. Evento para a auditoria.** `UsuarioGrupoAlteradoEvent` (pacote raiz da `identidade`) leva `tenantId`, `usuarioId`, grupo anterior, grupo novo, `executadoPor` e `ocorridoEm`. Ainda não há consumidor; a HU12 vai gravá-lo em `registro_auditoria`. Escolher o grupo atual não gera evento.

**Fora do escopo:** permissões individuais por usuário (RF07, desejável), auditoria do evento (HU12) e derrubar sessões na troca (D4).

---

## 3. Contrato

```
PUT /api/usuarios/{id}/grupo   USUARIO_GERENCIAR   200 {usuário} | 400 | 403 | 404
                                                    422 grupo-reservado-ao-proprietario / auto-troca-de-grupo
POST /api/usuarios             (HU08)              + 422 grupo-reservado-ao-proprietario
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `autorizacao` (DDD completo)
- `AutorizacaoApi.ehGrupoProprietario(UUID)`, implementado pela `AutorizacaoFachada` com `ConsultarGruposCasoDeUso.ehProprietario` (usa `Grupo.ehProprietario`).

### `identidade` (simplificado)
| Pacote | Classes |
|---|---|
| raiz (API pública) | `UsuarioGrupoAlteradoEvent` |
| `dominio` | `Usuario.trocarGrupo` (recusa o proprietário), `GrupoReservadoAoProprietarioException` |
| `aplicacao` | `GestaoUsuariosServico.trocarGrupo` e a verificação de grupo compartilhada com o `cadastrar`; `AutoTrocaDeGrupoException` |
| `adaptador.entrada.web` | `UsuarioController` (`PUT /{id}/grupo`), `TrocarGrupoRequest` |

### Banco
- Sem migração: `usuario.grupo_id` já existe (`V3`). A próxima migração continua sendo a `V9`.

---

## 5. Testes

- `UsuarioTest`: troca, mesmo grupo e proprietário recusado.
- `GestaoUsuariosServicoTest`: evento publicado, mesmo grupo sem gravação, grupo de outro escritório, grupo Proprietário na troca e no cadastro, proprietário e troca do próprio grupo.
- `TrocaDeGrupoIT` (PostgreSQL real, RLS): permissões do grupo novo no próximo login, mesmo grupo, grupo que fica vazio pode ser excluído, `400`, `404`, `422` (reservado e troca do próprio grupo), `403` e `401`.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU10.
- `regras-de-negocio.md`: RN07 com a reserva do grupo Proprietário.
- `especificacao-da-api.md`: `PUT /api/usuarios/{id}/grupo` e o novo `422` no `POST /api/usuarios`.
- `matriz-de-permissoes.md`: `USUARIO_GERENCIAR` inclui trocar o grupo; o grupo Proprietário não é atribuível.
- Backend: `CLAUDE.md`.

---

## 7. Situação (26/11/2026)
- Implementada na branch `feat/troca-grupo-usuario`, criada a partir da `feat/grupos-permissoes` (PR #20); commit `e0f5669`, PR #21 mergeado na `main` em 26/11/2026 (`08c4bb6`), logo depois do #20.
- `./mvnw verify` verde: 93 testes unitários/arquitetura e 125 de integração (`TrocaDeGrupoIT` com 9).
