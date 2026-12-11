# Plano de Implementação – HU07 (Logout)

> **Escopo:** MVP (TCC) · **Status:** Concluída (PR #15, merge `afc6e55`) · **Criado em:** 22/11/2026 · **Atualizado em:** 22/11/2026

## 1. A história

> **HU07:** Como usuário, quero sair do sistema para encerrar minha sessão. *(EP02, 1 ponto)*

**Critérios de aceitação** (escritos nesta HU; o backlog só tinha a história)
1. Dado um token válido, quando saio do sistema, então o token deixa de ser aceito em qualquer rota, mesmo antes de expirar.
2. Dado que saí em um dispositivo, então meus outros logins continuam valendo.
3. Dado um token já encerrado ou ausente, quando tento sair, então recebo `401`.

**Requisitos relacionados:** RF03 (encerrar sessão), Política de Segurança §2.1 ("logout / invalidação de sessão").

**Ponto de partida:** HU06 na `main` (PR #13). O token já traz `jti` (ADR-014), e o `TenantDoTokenFiltro` define o tenant a partir do JWT validado.

---

## 2. Decisões

**D1. Lista de `jti` revogados no banco** *(decidido pelo autor em 22/11/2026; vira a ADR-016)*. O token é *stateless* e vale 15 minutos. Para o logout invalidá-lo de verdade, o `jti` fica na tabela `token_revogado` até o token expirar. Foram descartadas a lista em memória (um reinício faria tokens revogados voltarem a valer) e o logout só no cliente (o servidor não invalidaria nada).

**D2. Tabela com `tenant_id` e RLS.** `token_revogado` segue o modelo das tabelas de negócio: `tenant_id` com `DEFAULT` do tenant da transação (como `grupo_permissao`), índice e RLS com `FORCE`. A gravação e a consulta rodam sob RLS.

**D3. Verificação no `TenantDoTokenFiltro`, por uma porta.** A consulta precisa do tenant para passar pelo RLS, então não pode ficar no validador do JWT (que roda antes de o tenant ser conhecido). O filtro, já dentro de `executarComo`, chama a porta `TokensRevogados` (em `compartilhado.infraestrutura.seguranca`), implementada pela `identidade`. Assim o `compartilhado` não depende de módulo de negócio. Token sem `jti` válido também é recusado.

**D4. Só o token da chamada é encerrado** (critério 2). "Sair de todos os dispositivos" fica fora do MVP.

**D5. Limpeza agendada, por função `SECURITY DEFINER`.** A cada hora, a função `remover_tokens_revogados_vencidos()` apaga, de todos os escritórios, os registros com `expira_em` mais de 5 minutos no passado (margem para a tolerância de 60 s do validador). Mesmo padrão da ADR-015: políticas `leitura_tokens_vencidos` e `limpeza_tokens_vencidos` só para o `app_owner`, e o `app_user` só chega nesse papel executando a função.

**D6. `204 No Content`**, sem corpo. Um segundo logout com o mesmo token responde `401`, porque o token já foi recusado pelo filtro.

**Fora do escopo:** sair de todos os dispositivos, revogar tokens ao desativar usuário (o `GET /api/perfil` já recusa usuário desativado; a verificação geral fica para a HU08/HU11) e auditoria do logout (HU12).

---

## 3. Contrato

```
POST /api/autenticacao/sair          (autenticado, sem corpo)

204 No Content   token encerrado: a partir daqui responde 401 em qualquer rota
401              Problem Details, nao-autenticado (sem token, token inválido ou já encerrado)
```

---

## 4. Código por módulo

### `compartilhado.infraestrutura.seguranca`
| Item | Papel |
|---|---|
| `TokensRevogados` | porta: `contem(UUID jti)`, chamada já no tenant do token |
| `TenantDoTokenFiltro` | lê também o `jti`; recusa com `401` o token revogado |
| `SegurancaConfiguracao` | passa a porta para o filtro |

### `identidade` (simplificado)
| Camada | Itens |
|---|---|
| `dominio` | porta `TokenRevogadoRepositorio` (`revogar`, `contem`, `removerVencidos`) |
| `aplicacao` | `EncerrarSessaoServico` (`encerrar(jti, expiraEm)`, `removerRevogacoesVencidas()`) |
| `adaptador.saida.persistencia` | `JdbcTokenRevogadoRepositorio` (JDBC; implementa também `TokensRevogados`) |
| `adaptador.entrada.web` | `SairController` (`POST /api/autenticacao/sair`, `204`) |
| `adaptador.entrada.agendamento` | `LimpezaTokensRevogadosAgendamento` (`@Scheduled`, intervalo em `juridora.seguranca.logout.intervalo-limpeza`, 1 h) |
| `configuracao` | `@EnableScheduling` |

### Banco
- `V6__criar_token_revogado.sql`: tabela, índices, RLS, políticas de limpeza e função.

---

## 5. Testes

| Tipo | Teste | Critério |
|---|---|---|
| Integração (`LogoutIT`) | Sair → `204`; o mesmo token no `GET /api/perfil` → `401` | 1 |
| Integração | Dois logins do mesmo usuário: sair com um não afeta o outro | 2 |
| Integração | Sair de novo com o token encerrado → `401`; sair sem token → `401` | 3 |
| Integração | Novo login depois de sair funciona; logout de um escritório não afeta outro | — |
| Banco (`TokenRevogadoIT`) | Registro gravado com o tenant e o usuário do token; só o próprio escritório enxerga; sem tenant, nada | RNF01 |
| Banco | A função remove só registros vencidos; o `app_user` não apaga sem tenant; função `SECURITY DEFINER` com `search_path` fixo | RNF01 |
| Banco (`RlsTodaTabelaNegocioIT`) | `token_revogado` entra na lista de tabelas com RLS | RNF01 |
| Existentes | Todos continuam passando | — |

---

## 6. Documentação atualizada
- `adrs.md`: ADR-016; link na ADR-014.
- `especificacao-da-api.md`: §3 com `POST /api/autenticacao/sair`; token encerrado no `401` do perfil.
- `modelo-de-dados.md`: `token_revogado` e `V6`; próximas migrações renumeradas (`V7` em diante).
- `backlog-do-produto.md`: critérios de aceitação da HU07.
- `politica-de-seguranca.md`: como o logout invalida a sessão.
- Backend: `CLAUDE.md` e skill `references/multi-tenancy.md` (próxima migração `V7`).

---

## 7. Situação (22/11/2026)
- Implementada na branch `feat/logout` e mergeada na `main` pelo PR #15 (merge `afc6e55`), com CI verde.
- `./mvnw verify` verde: 53 testes unitários/arquitetura e 84 de integração (`LogoutIT` com 6, `TokenRevogadoIT` com 5). O `JuridoraApiApplicationTests` foi removido por ser redundante.
