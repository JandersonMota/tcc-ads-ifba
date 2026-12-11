# Plano de Implementação – HU05 (Cadastro de escritório)

> **Escopo:** MVP (TCC) · **Status:** Implementada no PR #12 (`feat/cadastro-escritorio`, CI verde), aguardando merge · **Criado em:** 17/11/2026 · **Atualizado em:** 21/11/2026

## 0. Onde paramos (sessão de 17/11/2026)

### Pendências antes de começar a HU05
- [x] **Merge da HU03:** `feat/infraestrutura-tenant` foi para a `main` pelos PRs #8 e #9.
- [ ] **Proteger a `main` no GitHub:** criar o ruleset `protecao-main` nos dois repositórios, conforme [Fluxo de Trabalho Git §2.1](../fluxo-de-trabalho-git.md#21-proteção-da-branch-main). Feito no `tcc-backend-ads-ifba` (21/11/2026); **falta no `tcc-ads-ifba`**.
- [ ] **Commit da documentação:** o `fluxo-de-trabalho-git.md` (§2.1 nova e §5 atualizada), este arquivo e os demais documentos da §6 ainda não foram commitados no repositório `tcc-ads-ifba`.

### Lacunas da EP01 (HU01–HU04), para chegar a 100%
- [x] **HU02:** `PermissoesAppUserIT` (16 casos, 20/11/2026): a aplicação conecta como `app_user`; `app_owner` e `app_user` sem `SUPERUSER`/`BYPASSRLS`; migrações e tabelas são do `app_owner`; `CREATE`, `ALTER`, `DROP`, `TRUNCATE` e desligar o RLS falham com SQLSTATE `42501`.
- [x] **HU01:** `ModularidadeTest.deveDetectarOsDozeModulosPrevistos` confere os 12 módulos pelo nome, nem mais nem menos (20/11/2026).
- [x] **Confirmação:** `./mvnw verify` completo verde localmente em 20/11/2026 (46 testes unitários/arquitetura e 44 de integração). Falta o CI verde no GitHub.

Já verificado: `ModularidadeTest` (2), `CamadasTest` (9) e `TenantContextTest` (6) passando localmente.

---

## 1. A história

> **HU05:** Como advogado, quero cadastrar meu escritório para começar a usar o sistema como proprietário. *(EP02, 5 pontos)*

**Critérios de aceitação**
1. Dado um e-mail não cadastrado, quando informo nome do escritório, meu nome, e-mail e senha válidos, então o escritório é criado no plano Free e eu sou seu Proprietário.
2. Dado um e-mail já cadastrado, quando tento cadastrar, então recebo erro de validação.
3. Os grupos padrão são criados automaticamente para o novo escritório.

**Requisitos e regras relacionados**
- **RF01:** cadastrar escritório, criando o tenant e o usuário Proprietário.
- **RF05:** grupos padrão Proprietário, Gerente, Advogado, Estagiário e Usuário.
- **RN03:** um único Proprietário por escritório, criado no cadastro.
- **RN09:** plano Free (2 usuários ativos, 50 clientes, 50 processos).
- **Restrição:** o e-mail de login é único na **plataforma**.
- **RNF03:** senha com hash forte (BCrypt/Argon2).
- **Casos de teste:** CT13 (cadastro válido) e CT14 (e-mail existente → 400/409).

**Situação no backend:** a HU05 não foi implementada. Existe só a tabela `escritorio` (`V2`); os módulos `escritorio`, `identidade` e `autorizacao` têm apenas `package-info.java`.

---

## 2. Decisões de arquitetura (aplicadas)

**D1. O caso de uso fica no módulo `identidade`**, já que o endpoint especificado é `POST /api/autenticacao/cadastro`. O módulo coordena o cadastro pelas APIs públicas dos outros dois:

```
identidade ──(EscritorioApi.cadastrar)──────────► escritorio    cria o tenant
identidade ──(AutorizacaoApi.criarGruposPadrao)─► autorizacao   devolve o grupo Proprietário
identidade                                                      cria o usuário Proprietário
```

As dependências vão sempre de `identidade` para os outros. **Regra a seguir daqui em diante:** `autorizacao` nunca depende de `identidade`. O login (HU06) vai fazer `identidade` ler permissões de `autorizacao`, e a dependência inversa criaria um ciclo.

**D2. Grupos padrão criados de forma síncrona, na mesma transação** (e não por evento). O Proprietário precisa do `grupo_id` na criação, e um escritório sem grupos fica num estado inválido. Uma transação só garante que tudo é gravado junto ou nada é: com e-mail duplicado não sobra escritório nem grupo. A regra da arquitetura prevê isso: chamada síncrona quando a resposta é necessária na hora.

**D3. O tenant é gerado pelo sistema antes da transação** (exceção prevista de operação sem JWT). O serviço de aplicação **não transacional** gera o `escritorioId` e chama `tenantContext.executarComo(escritorioId, null, ...)`; só dentro dele é chamado o bean `@Transactional` que grava tudo. Assim o `set_config('app.tenant_id')` e o `@TenantId` já valem para o escritório novo e o RLS aceita as inserções. O tenant continua sem vir da requisição (RNF02). → registrada como **ADR-013**.

**D4. Senha com BCrypt**, usando só a dependência `spring-security-crypto`. Ela não liga a autoconfiguração do Spring Security nem escolhe o emissor do JWT (que continua pendente). Usar o `DelegatingPasswordEncoder` (`{bcrypt}` como padrão, permite trocar de algoritmo depois). Senha de **8 a 72 caracteres**, porque o BCrypt rejeita mais de 72 bytes.

---

## 3. Banco de dados (Flyway)

O `modelo-de-dados.md` prevê uma `V3` com usuário e grupos juntos. Como cada módulo é dono das suas tabelas, a proposta é **separar em duas migrações**.

### `V3__criar_usuario.sql` (módulo `identidade`)
- Colunas: `id`, `tenant_id` (FK `escritorio`), `grupo_id` (**sem FK**, `grupo` é de outro módulo), `nome`, `email`, `senha_hash`, `proprietario`, `ativo`, `created_at`, `updated_at`, `created_by`.
- `email`: `UNIQUE (email)` + `CHECK (email = lower(email))`. A restrição única vale para a tabela inteira mesmo com RLS, então detecta duplicidade entre escritórios sem consulta prévia (e sem condição de corrida).
- `CREATE UNIQUE INDEX ux_usuario_proprietario ON usuario (tenant_id) WHERE proprietario;` garante um único Proprietário por escritório no banco (RN03).
- Índice por `tenant_id`; RLS `ENABLE` + `FORCE`; política `isolamento_tenant` (modelo: `V9999__criar_registro_isolamento.sql`).

### `V4__criar_grupo.sql` (módulo `autorizacao`)
- `grupo`: `id`, `tenant_id`, `nome`, `padrao`, colunas de controle; `UNIQUE (tenant_id, nome)`; RLS.
- `grupo_permissao`: `tenant_id`, `grupo_id` (FK `grupo`), `permissao`; PK `(grupo_id, permissao)`; RLS.
- **Detalhe técnico:** `@ElementCollection` não preenche `@TenantId` na tabela da coleção. Solução: `tenant_id UUID NOT NULL DEFAULT NULLIF(current_setting('app.tenant_id', true), '')::uuid`. O RLS (`WITH CHECK`) continua validando o valor.
- `permissao_individual` fica para depois (RF07, desejável).

As migrações previstas de `cliente` em diante sobem uma versão (V5, V6...). Nenhuma foi aplicada, então não há problema.

---

## 4. Código por módulo

### `escritorio` (DDD completo)
| Camada | Itens |
|---|---|
| raiz (API pública) | `EscritorioApi` – `cadastrar(UUID id, String nome)`; `EscritorioCadastradoEvent` (implementa `EventoDominio`) |
| `dominio.modelo` | `Escritorio` (agregado; `cadastrar(...)` nasce `FREE` e ativo), `Plano` (enum), `NomeEscritorio` (record com validação) |
| `dominio.repositorio` | `EscritorioRepositorio` (porta) |
| `aplicacao.casodeuso` | `CadastrarEscritorioCasoDeUso` – implementa `EscritorioApi`, `@Transactional` (propagação `REQUIRED`), publica o evento |
| `adaptador.saida.persistencia` | `JpaEscritorioRepositorio` (`persist`; sem `@TenantId`, o escritório é o próprio tenant) |

### `autorizacao` (DDD completo)
| Camada | Itens |
|---|---|
| raiz | `AutorizacaoApi` – `criarGruposPadrao()` devolve o ID do grupo Proprietário (tenant vem do contexto, não de parâmetro) |
| `dominio.modelo` | `Permissao` (enum com o catálogo da matriz de permissões), `Grupo` (agregado, estende `EntidadeTenant`), `GrupoPadrao` (enum com os 5 grupos e as permissões da §4 da matriz) |
| `dominio.repositorio` | `GrupoRepositorio` |
| `aplicacao.casodeuso` | `CriarGruposPadraoCasoDeUso` |
| `adaptador.saida.persistencia` | `SpringGrupoRepositorio` (Spring Data) + `JpaGrupoRepositorio` (implementa a porta) |

### `identidade` (simplificado)
| Camada | Itens |
|---|---|
| `dominio` | `Usuario` (estende `EntidadeTenant`; fábrica `Usuario.proprietario(...)`), `Email` (record: `trim` + minúsculas + formato), `CodificadorSenha` e `UsuarioRepositorio` (portas), `EmailJaCadastradoException` |
| `aplicacao` | `CadastroEscritorioServico` (**não** transacional: gera o ID e chama `executarComo`) → `CadastroEscritorioTransacional` (`@Transactional`: escritório → grupos → usuário); `CadastrarEscritorioComando`, `ResultadoCadastro` |
| `adaptador.saida.persistencia` | `JpaUsuarioRepositorio` (`saveAndFlush`; traduz a violação de `uk_usuario_email` em `EmailJaCadastradoException`) |
| `adaptador.entrada.web` | `CadastroController` – `POST /api/autenticacao/cadastro`; `CadastrarEscritorioRequest` (**sem `tenantId`**: `nomeEscritorio`, `nome`, `email`, `senha` com Bean Validation); `CadastroResponse` |
| `adaptador.saida.seguranca` | `BCryptCodificadorSenha` (implementa a porta) |

### `compartilhado.infraestrutura.web`
- `TratadorErros` (`@RestControllerAdvice`) com Problem Details (RFC 9457):
  - erro de validação → **400** com os campos inválidos;
  - `EmailJaCadastradoException` → **409** (conforme a especificação da API);
  - sem dados sensíveis nas mensagens.
- Ativar `spring.mvc.problemdetails.enabled: true`.

### Contrato do endpoint
```
POST /api/autenticacao/cadastro        (público)
{ "nomeEscritorio": "...", "nome": "...", "email": "...", "senha": "..." }

201 Created   Location: /api/escritorio
{ "escritorioId": "...", "usuarioId": "..." }      (o token só vem no login, HU06)
```

---

## 5. Testes

| Tipo | Teste | Critério |
|---|---|---|
| Unitário | `Email` (normalização e formato), `NomeEscritorio`, `Escritorio.cadastrar` (`FREE`, ativo) | 1 |
| Unitário | `GruposPadrao`: 5 grupos, permissões iguais às da matriz, Proprietário com o catálogo completo | 3 |
| Integração (`CadastroEscritorioIT`, Testcontainers) | Cadastro válido → 201; escritório `FREE`; usuário `proprietario = true` e ativo; senha gravada como hash BCrypt; usuário no grupo Proprietário; 5 grupos com as permissões certas | 1, 3 |
| Integração | E-mail duplicado → 409 em Problem Details e **nada gravado** (total de escritórios e grupos não muda) | 2 |
| Integração | Mesmo e-mail com maiúsculas/minúsculas diferentes (`Joao@x.com` × `joao@x.com`) → 409 | 2 |
| Integração | Dados inválidos (e-mail mal formado, senha curta ou > 72, campos vazios) → 400 | — |
| Integração | Campo `tenantId` no corpo é ignorado | RNF02 |
| Isolamento | Dois cadastros: cada tenant só enxerga o próprio usuário e os próprios grupos | RNF01 |
| Arquitetura (novo) | `RlsTodaTabelaNegocioIT`: consulta `pg_class`/`pg_attribute` e falha se alguma tabela com `tenant_id` não tiver RLS `ENABLE` + `FORCE` | RNF01 |
| Existentes | `ModularidadeTest` e `CamadasTest` continuam passando | — |

Observação: nos testes, consultas de conferência via `JdbcTemplate` rodam como `app_user`, sob RLS. Elas precisam de `tenantContext.executarComo(...)` + transação, como no `IsolamentoMultiTenantIT`.

---

## 6. Documentação atualizada (19/11/2026)
- [x] **`04-arquitetura-e-design-tecnico/adrs.md`:** ADR-013.
- [x] **`04-arquitetura-e-design-tecnico/modelo-de-dados.md`:** `V3` (usuario) e `V4` (grupo) separadas, §4 renumerada, `DEFAULT` de `tenant_id` em `grupo_permissao`.
- [x] **`04-arquitetura-e-design-tecnico/especificacao-da-api.md`:** endpoints em português e §3 com o contrato de `/api/autenticacao/cadastro`.
- [x] **`07-codigo-e-desenvolvimento/padroes-de-codigo.md`:** endpoints, campos JSON e sufixos de camada em português (`CasoDeUso`, `Repositorio`, `Comando`, `Consulta`).
- [x] Endpoints também traduzidos em `diagramas-uml.md`, `casos-de-teste.md`, `diagramas-uml-gestao-juridica.html` e `Arquitetura do Juridora.html`.
- [x] **Skill `references/multi-tenancy.md` (backend):** próxima migração é a `V5`; padrão das tabelas de coleção.
- [x] **`CLAUDE.md` (Estado atual):** HU05 registrada.

### Nomes em português (ajuste de 19/11/2026)
| Antes (plano original) | Agora |
|---|---|
| `POST /api/auth/signup` | `POST /api/autenticacao/cadastro` |
| `Location: /api/tenant` | `Location: /api/escritorio` |
| pacote `aplicacao.casouso`, sufixo `CasoUso` | pacote existente `aplicacao.casodeuso`, sufixo `CasoDeUso` |
| `GruposPadrao` | `GrupoPadrao` (enum) |
| `RegistroEscritorio` | `CadastroEscritorioTransacional` |
| erros `type` em inglês | `/problemas/email-ja-cadastrado`, `/problemas/dados-invalidos` |

Mantidos em inglês só os sufixos que são convenção do Java/Spring e que o `CamadasTest` verifica: `Controller`, `Request`, `Response`, `Event`, `Exception`, `Api`.

---

## 7. Ordem de execução (branch `feat/cadastro-escritorio`)
1. Migrações `V3` e `V4` + `RlsTodaTabelaNegocioIT`.
2. Módulo `escritorio`: agregado, porta, adaptador e `EscritorioApi`, com testes unitários.
3. Módulo `autorizacao`: `Permissao`, `GrupoPadrao`, `Grupo`, `AutorizacaoApi`, com testes unitários.
4. Módulo `identidade`: `Usuario`, `Email`, codificador de senha e serviços de aplicação.
5. Controller, DTOs e `TratadorErros`.
6. `CadastroEscritorioIT` (ponta a ponta, e-mail duplicado, isolamento).
7. Documentação e PR com CI verde.

---

## 8. Riscos e pendências
- **Login (HU06):** com RLS em `usuario`, buscar pelo e-mail sem tenant não retorna nada. Vai ser preciso uma exceção controlada no módulo `identidade` (ex.: função `SECURITY DEFINER` que devolve só `id`, `tenant_id` e `senha_hash`). Não muda a `V3`, mas é decisão da HU06.
- **Descoberta de e-mails:** o 409 revela que um e-mail existe. O critério 2 exige o erro, então o risco é aceito; registrado na [Política de Segurança](../../10-seguranca-e-conformidade/politica-de-seguranca.md#21-autenticação) (§2.1 e §3) e mitigado depois com limite de requisições.
- **Segurança desligada:** quando o Spring Security entrar (HU06), liberar `/api/autenticacao/cadastro` com `permitAll`.
- **`created_by`:** no cadastro não há usuário no contexto, então `created_by` fica nulo nos registros criados (escritório, grupos, usuário). Aceitável para o autocadastro.

---

## 9. Situação (21/11/2026)
- Etapas 1 a 7 concluídas no **PR #12** (`feat/cadastro-escritorio`, criada a partir da `main` após o merge da HU03), com **CI verde**. Commits:
  - `ef5e3e3` – implementação da HU05;
  - `8f77b9c` – exemplos realistas no OpenAPI (`@Schema(example)`, senha com `format = password`);
  - `cddae01` – limites do `@Size` no `CadastrarEscritorioRequest` vindos das constantes do domínio, mensagens com `{min}`/`{max}`.
- `./mvnw verify` local verde: 46 testes unitários/arquitetura e 44 de integração (`CadastroEscritorioIT` com 13, `RlsTodaTabelaNegocioIT` com 3, `IsolamentoMultiTenantIT` com 12 e `PermissoesAppUserIT` com 16).
- Critérios de aceitação 1, 2 e 3 verificados pelos testes (CT13 e CT14).
- Próximos passos:
  1. Merge do PR #12 na `main`.
  2. Commit da documentação no `tcc-ads-ifba` e ruleset `protecao-main` nesse repositório (§0).
- Fica para outras histórias (não bloqueia a HU05): consumidor de auditoria do `EscritorioCadastradoEvent` (HU12), `permitAll` da rota (HU06), tela de cadastro (frontend a definir) e `GET /api/escritorio`, para onde aponta o `Location`.
