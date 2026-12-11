# Plano de Implementação – HU11 (Verificação de permissões em toda ação)

> **Escopo:** MVP (TCC) · **Status:** Concluída – mergeada na `main` (PR #24, `dd9d60b`) · **Criado em:** 28/11/2026 · **Atualizado em:** 28/11/2026

## 1. A história

> **HU11:** Como proprietário, quero que toda ação verifique as permissões do usuário para proteger os dados do escritório. *(EP03, 5 pontos)*

**Critérios de aceitação** (backlog)
1. Usuário com a permissão → ação permitida.
2. Usuário sem a permissão → HTTP 403.
3. Recurso de outro escritório → HTTP 404.
4. Usuário com todas as permissões funcionais, mas que não é proprietário → não acessa operações exclusivas do proprietário.

**Requisitos relacionados:** RF08, RN04, RN05, RNF02, Política de Segurança §2.2, Matriz de Permissões.

**Ponto de partida:** a HU06 ligou o `@EnableMethodSecurity` e pôs as permissões do grupo no token (claim `permissoes`); as HU08 a HU10 já protegeram as suas rotas com `@PreAuthorize`. Faltava a garantia transversal: que **toda** rota, inclusive as próximas (clientes, processos, financeiro), declare uma regra, e que a regra seja aplicada.

---

## 2. Decisões

**D1. Toda rota declara a sua regra no controller.** Cada método de controller tem `@PreAuthorize`, mesmo os que não exigem permissão: `hasAuthority('RECURSO_ACAO')` (ou `hasAnyAuthority`) para permissões do catálogo, `hasRole('PROPRIETARIO')` para as operações exclusivas do dono, `isAuthenticated()` para o que é do próprio usuário (`GET /api/perfil`, `POST /api/autenticacao/sair`) e `permitAll()` para cadastro e login. A regra fica junto do endpoint, que é o padrão do Spring Security para APIs com permissões finas.

**D2. Teste de arquitetura impede rota sem regra.** O `ControleDeAcessoTest` (ArchUnit, sem Docker) reprova o build quando:
- um endpoint não tem `@PreAuthorize` (no método ou na classe): sem ele, a rota ficaria aberta a qualquer usuário autenticado de qualquer grupo;
- a expressão cita permissão fora do enum `Permissao` (um erro de digitação negaria a rota a todos, sem aviso), papel diferente de `PROPRIETARIO` ou função não prevista (ex.: `@bean.metodo()`).

**D3. Duas camadas, cada uma com o seu papel.** A `SegurancaConfiguracao` decide por rota só o que é público, o que é operacional (negado) e que o resto exige token (nega por padrão, §2.2 da Política). O `@PreAuthorize` decide a permissão. Assim o `permitAll()` de um método não abre a rota sozinho: ela também precisa estar na lista pública.

**D4. Actuator restrito.** Só `/actuator/health` é público (healthcheck do Docker). `info` e `modulith` mostram dados da operação, não do escritório, e nenhum usuário da API os acessa: `403` com token, `401` sem (Política de Segurança, A05 "Actuator restrito").

**D5. O Proprietário tem sempre o catálogo inteiro (RN04).** `Grupo.getPermissoes()` devolve todas as permissões do enum quando o grupo é o Proprietário, sem depender do que está gravado em `grupo_permissao`. Uma permissão nova no catálogo (ex.: das próximas HUs) chega ao dono sem migração de dados.

**D6. Ordem das verificações.** Primeiro a permissão, depois a busca: quem não tem a permissão recebe `403` tanto para recurso do próprio escritório quanto de outro ou inexistente, então o `403` não revela a existência de nada. Quem tem a permissão e pede recurso de outro escritório recebe `404` (RLS + `@TenantId`). A validação do corpo (`400`) roda antes do `@PreAuthorize` do controller, como é padrão no Spring MVC; ela não consulta dados, então não revela nada do escritório.

**D7. Permissões lidas do token.** Mantida a decisão das HU09 (D8) e HU10 (D4): a mudança de grupo ou de permissão vale no próximo login, em até 15 minutos (ADR-014). Desativação e logout já derrubam a sessão na hora (`SessoesAtivas`, HU07/HU08).

**Fora do escopo:** permissões individuais por usuário (RF07, RN06, desejável), auditoria de acessos negados (HU12) e as permissões dos módulos ainda não implementados, que cada HU vai declarar com a mesma regra (D1), já cobrada pelo teste (D2).

---

## 3. Contrato

Sem rota nova. Comportamento transversal:

```
qualquer rota protegida   sem token                         401 /problemas/nao-autenticado
                          com token, sem a permissão        403 /problemas/sem-permissao
                          com a permissão, outro escritório 404 /problemas/<recurso>-nao-encontrado
/actuator/info, /actuator/modulith   sem token 401 | com token 403
```

---

## 4. Código por módulo

### `compartilhado` (shared kernel)
- `SegurancaConfiguracao`: `/actuator/**` (fora o `health`) com `denyAll()`; javadoc com as duas camadas (D3).

### `identidade`
- `CadastroController`, `LoginController`: `@PreAuthorize("permitAll()")`.
- `PerfilController`, `SairController`: `@PreAuthorize("isAuthenticated()")`.

### `autorizacao` (DDD completo)
- `Grupo.getPermissoes()` e `Grupo.possui()`: catálogo inteiro para o Proprietário (D5).

### Banco
- Sem migração. A próxima continua sendo a `V9`.

---

## 5. Testes

- `ControleDeAcessoTest` (ArchUnit): todo endpoint com `@PreAuthorize`; só permissões do catálogo, o papel `PROPRIETARIO`, `isAuthenticated()` e `permitAll()`; e o próprio validador de expressões.
- `GrupoTest`: Proprietário com conjunto gravado antigo tem o catálogo inteiro; grupo comum só o gravado.
- `ControleDeAcessoIT` (PostgreSQL real, RLS), sobre uma tabela com **todas** as rotas protegidas:
  - critério 1: membro com só a permissão exigida (ou o proprietário) executa cada rota;
  - critério 2: membro sem permissões recebe `403` em todas, mas consulta o perfil e sai; membro só com `USUARIO_VISUALIZAR` recebe `403` nas demais; sem permissão, recurso de outro escritório e inexistente dão o mesmo `403`;
  - critério 3: com a permissão, usuário e grupo de outro escritório dão `404` em todas as operações;
  - critério 4: membro com o catálogo inteiro, sem ser proprietário, recebe `403` em todas as operações do dono;
  - Actuator: `403` com token, `401` sem; `health` público.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: nota nos critérios da HU11.
- `casos-de-teste.md`: §3.4 (CT73 a CT77).
- `especificacao-da-api.md`: regras de acesso transversais e Actuator.
- `matriz-de-permissoes.md`: Proprietário com o catálogo inteiro; toda rota declara a regra.
- `politica-de-seguranca.md`: §2.2 com o teste de arquitetura e o Actuator.
- Backend: `CLAUDE.md`.

---

## 7. Situação (28/11/2026)
- Implementada na branch `feat/controle-de-acesso`, a partir da `main` (`993959a`); commit `5cbae63`, PR #24 mergeado na `main` em 28/11/2026 (`dd9d60b`), com CI verde.
- `./mvnw verify` verde: 97 testes unitários/arquitetura e 133 de integração (`ControleDeAcessoIT` com 8).
