# Plano de Implementação – HU06 (Login)

> **Escopo:** MVP (TCC) · **Status:** Concluída: mergeada na `main` (PR #13) em 22/11/2026, com CI verde · **Criado em:** 21/11/2026 · **Atualizado em:** 22/11/2026

## 1. A história

> **HU06:** Como usuário, quero entrar com e-mail e senha para acessar os dados do meu escritório. *(EP02, 5 pontos)*

**Critérios de aceitação**
1. Dadas credenciais válidas, quando faço login, então recebo um token contendo meu `tenant_id`.
2. Dada senha incorreta ou usuário desativado, então o acesso é negado sem indicar qual dado está errado.
3. Dadas várias tentativas falhas seguidas, então novas tentativas são bloqueadas temporariamente.

**Requisitos e regras relacionados:** RF02 (JWT com `tenant_id`), RNF02 (tenant só do JWT), RNF03 (hash forte), RNF04 (proteção contra tentativas repetidas), RN08 (usuário desativado não autentica). **Casos de teste:** CT15 (login válido → 200 + JWT), CT16 (senha incorreta → 401 genérico), CT17 (desativado → 401), CT18 (tentativas repetidas → 429), CT19 (sem token → 401).

**Ponto de partida:** HU05 na `main` (PR #12). Spring Security e OAuth2 Resource Server estão comentados no `pom.xml`. O `TenantContext` está pronto e espera o filtro que lê o tenant do JWT (ADR-012).

---

## 2. Decisões

**D1. Emissor próprio com `JwtEncoder`** *(decidido pelo autor em 21/11/2026; vira a ADR-014 e sai das "Decisões pendentes")*. O módulo `identidade` emite o token no `POST /api/autenticacao/login`, e o OAuth2 Resource Server valida o token na mesma aplicação. O Spring Authorization Server foi descartado porque não oferece login por e-mail e senha via JSON (o grant `password` foi removido no OAuth 2.1), o que mudaria o contrato e o frontend.
- Assinatura **RS256** (`NimbusJwtEncoder`/`NimbusJwtDecoder`). A chave privada só assina; a pública valida. Se um módulo for extraído no futuro, ele valida o token só com a chave pública.
- As chaves vêm de `juridora.seguranca.jwt.chave-privada` e `chave-publica` (PEM, por variável de ambiente). Sem chaves configuradas (perfis `local` e testes), um par temporário é gerado na inicialização, com aviso no log: os tokens deixam de valer quando a aplicação reinicia.
- Validade de **15 minutos** (política de segurança: "expiração curta"). Sem *refresh token* no MVP.
- Claims: `iss` (`juridora`), `sub` (ID do usuário), `tenant_id`, `proprietario` (booleano), `permissoes` (lista `RECURSO_ACAO`), `iat`, `exp` e `jti` (deixa pronta a lista de tokens revogados do logout, HU07).

**D2. Busca de credencial por e-mail sem tenant, por função `SECURITY DEFINER`** (resolve o risco da §8 do plano da HU05). No login ainda não se sabe o tenant, e o RLS de `usuario` não devolve nenhuma linha sem ele. Migração `V5__criar_funcao_credencial_login.sql`:
- função `credencial_por_email(email)`, dona `app_owner`, que devolve só `id`, `tenant_id`, `senha_hash` e `ativo` de um único e-mail;
- política `leitura_credencial_login` em `usuario`, `FOR SELECT TO app_owner USING (true)`. Como a tabela tem `FORCE ROW LEVEL SECURITY`, nem o dono lê sem política. Essa política só vale para o papel `app_owner`, e o `app_user` só chega nesse papel executando a função;
- `search_path` fixo na função, como recomenda o PostgreSQL para `SECURITY DEFINER`.
Depois de achar a credencial, o resto do login roda normalmente dentro de `tenantContext.executarComo(tenantId, ...)`, sob RLS.

**D3. Permissões no token.** O `identidade` pede as permissões do grupo do usuário a uma nova `AutorizacaoApi.permissoesDoGrupo(UUID grupoId)` (direção `identidade → autorizacao`, como manda a regra da HU05). Elas viram a claim `permissoes`, convertida em *authorities* do Spring Security. Uma mudança de grupo ou de permissão só vale no próximo login, no máximo em 15 minutos, o que é aceito no MVP. A verificação nos endpoints (`@PreAuthorize`) é da HU11; nesta HU só fica ligado o `@EnableMethodSecurity`.

**D4. Bloqueio temporário em memória** (critério 3, RNF04). As falhas são contadas por e-mail normalizado, inclusive de e-mails que não existem (para o bloqueio não revelar se o e-mail está cadastrado). Com **5 falhas em 15 minutos**, o e-mail fica bloqueado por **15 minutos**: responde `429` com `Retry-After`, sem conferir a senha. Um login bem-sucedido zera o contador. Os valores vêm de configuração.
- Limitação aceita: o contador some quando a aplicação reinicia e não é compartilhado entre instâncias (o MVP roda em uma só).
- Efeito colateral aceito: quem conhece o e-mail de alguém pode bloqueá-lo por 15 minutos. Por ser temporário, é preferível a permitir força bruta.

**D5. Resposta genérica e tempo constante** (critério 2). Senha errada, e-mail inexistente e usuário desativado respondem o mesmo `401` com "E-mail ou senha inválidos.". Para e-mail inexistente, o BCrypt roda contra um hash fixo, para que o tempo de resposta não revele se o e-mail existe.

**D6. Spring Security ligado, negando por padrão**, em `compartilhado.infraestrutura.seguranca`:
- descomentar `spring-boot-starter-security` e `spring-boot-starter-security-oauth2-resource-server` (e os de teste);
- `SecurityFilterChain` *stateless*, sem CSRF (API com Bearer, sem cookie). Liberadas: `POST /api/autenticacao/cadastro`, `POST /api/autenticacao/login`, `/v3/api-docs/**`, `/swagger-ui/**` e `/actuator/health`. Todo o resto exige token (política de segurança §2.2: "endpoint sem regra explícita é bloqueado");
- filtro `TenantDoTokenFiltro`, depois da validação do Bearer: lê `tenant_id` e `sub` do JWT validado e executa o resto da requisição dentro de `tenantContext.executarComo(...)` (ADR-012);
- `401` e `403` em Problem Details;
- Swagger UI com esquema Bearer (ADR-011).

**D7. `GET /api/perfil` entra nesta HU**, já previsto na Especificação da API ("Dados e permissões efetivas do usuário"). É o primeiro endpoint autenticado e prova, ponta a ponta, que o tenant vem do token. Responde `id`, `nome`, `email`, `escritorioId`, `proprietario` e `permissoes`, lidos do banco sob RLS.

**Fora do escopo:** logout (HU07), verificação de permissão nos endpoints (HU11), auditoria de login (o módulo `auditoria` ainda não consome eventos, HU12), escritório desativado (não há como desativar ainda) e recuperação de senha (pós-MVP).

---

## 3. Contrato

```
POST /api/autenticacao/login        (público)
{ "email": "ana@silva.adv.br", "senha": "senha-forte-123" }

200 OK   { "token": "<JWT>", "tipo": "Bearer", "expiraEm": 900 }
400      Problem Details, dados-invalidos (campos vazios ou e-mail mal formado)
401      Problem Details, credenciais-invalidas: "E-mail ou senha inválidos."
429      Problem Details, muitas-tentativas, cabeçalho Retry-After (segundos)

GET /api/perfil                      (autenticado)
200 OK   { "id", "nome", "email", "escritorioId", "proprietario", "permissoes": [...] }
401      sem token, token inválido, de outra chave ou expirado
```

---

## 4. Código por módulo

### `compartilhado.infraestrutura.seguranca`
| Item | Papel |
|---|---|
| `SegurancaConfiguracao` | `SecurityFilterChain`, `@EnableMethodSecurity`, conversor `permissoes` → *authorities* |
| `ChavesJwtConfiguracao` + `PropriedadesJwt` | par RSA (configurado ou temporário), beans `JwtEncoder` e `JwtDecoder` |
| `TenantDoTokenFiltro` | define tenant e usuário a partir do JWT validado |
| `RespostaErroSeguranca` | `AuthenticationEntryPoint` e `AccessDeniedHandler` em Problem Details |

### `autorizacao`
- `AutorizacaoApi.permissoesDoGrupo(UUID grupoId)` → `Set<String>`, no tenant da execução.

### `identidade` (simplificado)
| Camada | Itens |
|---|---|
| `dominio` | `CredencialLogin` (record: `usuarioId`, `tenantId`, `senhaHash`, `ativo`); `UsuarioRepositorio.credencialPorEmail(Email)` e `buscar(UUID)`; porta `EmissorToken` |
| `aplicacao` | `LoginServico` (não transacional: bloqueio → credencial → senha → tenant → permissões → token); `ControleTentativasLogin` (D4, com `Clock`); `CredenciaisInvalidasException`, `MuitasTentativasException`; `PerfilServico` |
| `adaptador.saida.persistencia` | `JpaUsuarioRepositorio` chama a função `credencial_por_email` |
| `adaptador.saida.seguranca` | `JwtEmissorToken` (implementa `EmissorToken` com o `JwtEncoder`) |
| `adaptador.entrada.web` | `LoginController` (`LoginRequest`, `LoginResponse`), `PerfilController` (`PerfilResponse`) |

### `TratadorErros`
- `CredenciaisInvalidasException` → `401`; `MuitasTentativasException` → `429` com `Retry-After`. Para isso, as exceções de `compartilhado.excecao` ganham uma categoria de status em vez do `instanceof` atual.

---

## 5. Testes

| Tipo | Teste | Critério |
|---|---|---|
| Unitário | `ControleTentativasLogin`: bloqueia na 5ª falha, libera após 15 min (`Clock` fixo), sucesso zera, e-mails diferentes não interferem | 3 |
| Integração (`LoginIT`) | Login válido → 200; token com `tenant_id`, `sub`, `permissoes` do grupo Proprietário e validade de 15 min; e-mail com maiúsculas também entra | 1 |
| Integração | Senha errada, e-mail inexistente e usuário desativado → mesmo `401`, mesmo corpo | 2 |
| Integração | 5 falhas → a 6ª tentativa, mesmo com a senha certa, responde `429` com `Retry-After` | 3 |
| Integração | Corpo inválido → 400 | — |
| Integração (`SegurancaIT`) | `GET /api/perfil` sem token, com token de outra chave, expirado ou adulterado → 401; rota não mapeada sem token → 401 (nega por padrão); cadastro e login continuam públicos | CT19 |
| Isolamento | Dois escritórios: o `GET /api/perfil` de cada token devolve só os dados do próprio escritório | RNF01, RNF02 |
| Banco | `credencial_por_email` acha o usuário sem tenant; o `app_user` continua sem ler `usuario` de outro tenant direto; a política nova não vale para o `app_user` | RNF01 |
| Existentes | `CadastroEscritorioIT`, `IsolamentoMultiTenantIT`, `ModularidadeTest`, `CamadasTest` continuam passando | — |

---

## 6. Documentação a atualizar
- `adrs.md`: ADR-014 (emissor próprio, D1) e ADR-015 (função de credencial, D2); tirar o emissor das "Decisões pendentes".
- `documento-de-arquitetura.md` §pendências: marcar o emissor como decidido.
- `especificacao-da-api.md`: §3 com `/api/autenticacao/login` e `/api/perfil`.
- `modelo-de-dados.md`: `V5` (função e política).
- `politica-de-seguranca.md`: valores do bloqueio, resposta genérica, validade do token.
- `CLAUDE.md` e skill `references/multi-tenancy.md` (backend): segurança ligada, próxima migração `V6`.

---

## 7. Ordem de execução (branch `feat/login`)
1. `V5` + teste de banco da função.
2. Segurança: dependências, chaves, `SecurityFilterChain`, filtro de tenant, Problem Details de 401/403.
3. `AutorizacaoApi.permissoesDoGrupo`.
4. `identidade`: credencial, controle de tentativas, emissor do token, `LoginServico`, `LoginController`.
5. `GET /api/perfil`.
6. `LoginIT`, `SegurancaIT` e ajustes nos testes existentes.
7. Documentação e PR com CI verde.

---

## 8. Situação (21/11/2026)
- Etapas 1 a 6 implementadas na branch local `feat/login`, criada a partir da `main` depois do merge da HU05. **Ainda sem commit.**
- `./mvnw verify` local verde: 54 testes unitários/arquitetura (`ControleTentativasLoginTest` com 8) e 73 de integração (`LoginIT` com 15, `SegurancaIT` com 9, `CredencialLoginIT` com 5).
- Ajustes além do previsto:
  - `AutorizacaoApi` passou a ser implementada por `AutorizacaoFachada`, que delega a um caso de uso por operação (`CriarGruposPadraoCasoDeUso`, `ConsultarPermissoesDoGrupoCasoDeUso`).
  - `compartilhado.excecao` ganhou `AutenticacaoException` (401) e `LimiteExcedidoException` (429); o `TratadorErros` escolhe o status pelo tipo da exceção.
  - `spring-security-crypto` saiu do `pom.xml`: já vem com o `spring-boot-starter-security`.
  - `Clock` compartilhado (`RelogioConfiguracao`) para validade do token e bloqueio.
- Documentação atualizada: ADR-014 e ADR-015, Especificação da API (§3), Modelo de Dados (`V5` e renumeração das próximas), Documento de Arquitetura (§8), Política de Segurança (§2.1), `CLAUDE.md`, `README.md` e skill `arquitetura-gestao-juridica` do backend.
- Etapa 7 concluída em 22/11/2026: commit `4a0f31d`, PR #13 com CI verde e merge na `main` (`30f42cc`).
