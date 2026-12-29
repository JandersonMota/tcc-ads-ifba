# Registros de Decisão de Arquitetura (ADRs)

> **Escopo:** MVP (TCC) · **Atualizado em:** 28/12/2026

Formato: contexto, decisão, consequências. Status: `Aceita`, `Proposta`, `Substituída`.

---

<a id="adr-001"></a>

## ADR-001 – Monólito modular com DDD e Hexagonal
**Status:** Aceita

**Contexto:** MVP de TCC desenvolvido por uma pessoa, com prazo acadêmico, mas com intenção de evoluir para produto comercial.

**Decisão:** monólito modular (um deploy), DDD e arquitetura hexagonal por módulo. Microsserviços somente quando houver justificativa real.

**Consequências:** (+) simples de desenvolver, testar e implantar; (+) fronteiras permitem extração futura. (−) exige disciplina e verificação automática das fronteiras (ADR-008).

---

<a id="adr-002"></a>

## ADR-002 – Multi-tenancy com schema compartilhado e `tenant_id`
**Status:** Aceita

**Contexto:** isolamento entre escritórios é o principal diferencial do MVP.

| Alternativa | Avaliação |
|---|---|
| Schema compartilhado + `tenant_id` | ✅ Escolhida |
| Schema por tenant | Complica Flyway, testes e operação |
| Banco por tenant | Excessivo para o MVP |

**Decisão:** toda tabela de negócio tem `tenant_id`; Hibernate `@TenantId` filtra as consultas; o tenant vem **sempre do JWT**.

**Consequências:** (+) uma única migração para todos; (+) operação simples. (−) um erro de filtro poderia vazar dados → mitigado pelo ADR-003.

---

<a id="adr-003"></a>

## ADR-003 – Row-Level Security como segunda camada
**Status:** Aceita

**Contexto:** o filtro da aplicação não cobre consultas nativas nem erros de desenvolvimento.

**Decisão:** políticas de RLS (`ENABLE` + `FORCE`) em toda tabela de negócio, usando `current_setting('app.tenant_id')`, definido por transação com `set_config(..., true)`. A aplicação conecta com usuário sem `BYPASSRLS`.

**Consequências:** (+) o banco impede acesso cruzado mesmo sem `WHERE tenant_id`. (−) toda transação precisa definir o tenant; consumidores de eventos também; testes precisam de PostgreSQL real.

**Complemento (V31, 17/12/2026):** a verificação de chave estrangeira do PostgreSQL ignora o RLS, então uma chave só por `(id)` aceitava que a linha de um escritório apontasse para a de outro, se a aplicação deixasse passar o UUID. As chaves estrangeiras internas dos módulos passaram a `(tenant_id, x_id) REFERENCES pai (tenant_id, id)`, com `UNIQUE (tenant_id, id)` no pai. A tabela `escritorio`, que é o próprio tenant, ganhou RLS por `id = app.tenant_id`, e a aplicação não a exclui. Testado em `IntegridadePorTenantIT`.

---

<a id="adr-004"></a>

## ADR-004 – Flyway para versionamento do schema
**Status:** Aceita

**Decisão:** o schema é criado somente por migrações Flyway (`V{n}__descricao.sql`), incluindo as políticas de RLS. `spring.jpa.hibernate.ddl-auto=validate`.

**Consequências:** (+) schema reprodutível e versionado. (−) toda mudança exige migração; migrações aplicadas não podem ser editadas.

---

<a id="adr-005"></a>

## ADR-005 – Comunicação entre módulos: API pública + eventos
**Status:** Aceita

**Decisão:** chamada síncrona pela API pública (interface no pacote raiz do módulo) quando a resposta é necessária; eventos de domínio para efeitos colaterais, com listeners `@Async` + `@TransactionalEventListener` (depois do commit) e **Event Publication Registry** do Spring Modulith. Módulos não acessam tabelas uns dos outros.

**Consequências:** (+) baixo acoplamento; eventos não se perdem. (−) consistência eventual nos efeitos colaterais; eventos precisam carregar `tenantId`.

**Implementação:** o `@ApplicationModuleListener` não é usado em listeners que acessam dados, porque abre a transação antes do método, quando o tenant ainda não foi definido (ADR-012). O listener define o tenant a partir do evento (`TenantContext.executarComo`) e chama um caso de uso `@Transactional`. A publicação entregue é apagada (`completion-mode: delete`); as pendentes são reentregues ao reiniciar.

---

<a id="adr-006"></a>

## ADR-006 – Backup e exportação unificados em `portabilidade`
**Status:** Aceita

**Contexto:** "backup completo" no sistema refere-se aos dados do escritório (tenant). Em schema compartilhado, isso é uma exportação.

**Decisão:** um módulo `portabilidade` para backup e exportação do escritório, obtendo dados pela API pública dos módulos. Backup do banco inteiro é responsabilidade de infraestrutura (`pg_dump`/snapshot).

**Consequências:** (+) sem duplicação; respeita as fronteiras. (−) cada módulo precisa expor uma operação de exportação por tenant.

**Implementação (HU35, 03/12/2026):** em vez de a `portabilidade` chamar a API pública de cada módulo (o que a faria depender de todos e trafegar objetos de domínio), o contrato fica no `compartilhado` (`FonteDeExportacao`, `SaidaDaExportacao`, `ConjuntoDeDados`) e cada módulo o implementa no seu `adaptador.saida.persistencia`, dizendo quais das suas tabelas e colunas saem (sem `tenant_id`, hash de senha, controle de sessão e chave interna do armazenamento). A `portabilidade` recebe todas as fontes por injeção e não depende de nenhum módulo; o dono das tabelas continua sendo o único que as lê. Todas as fontes são lidas numa transação só leitura `REPEATABLE READ`, o mesmo retrato do banco para o pacote inteiro, linha a linha (cursor). O pacote é um ZIP com uma tabela por arquivo (JSON no backup; CSV ou JSON na exportação), os arquivos dos documentos e um `manifesto.json` com o SHA-256 de cada arquivo, gerado em segundo plano depois do commit do pedido e guardado no armazenamento de arquivos (ADR-017) por 7 dias. Restaurar fica fora do MVP; o manifesto versionado deixa a porta aberta.

---

<a id="adr-007"></a>

## ADR-007 – Auditoria por listener de eventos
**Status:** Aceita

**Alternativas:** listener de eventos de domínio **(escolhida)** ou Hibernate Envers.

**Decisão:** o módulo `auditoria` consome eventos e grava em `registro_auditoria` (`tenant_id`, usuário, ação, entidade, data/hora, dados alterados em JSONB), somente inserção.

**Consequências:** (+) mesmo mecanismo da comunicação entre módulos; auditoria de negócio, não só de tabela. (−) cada operação relevante precisa publicar evento com dados antes/depois.

**Implementação (HU12, 28/11/2026):** o `AuditoriaListener` roda depois do commit e em outra thread (`@Async` + `@TransactionalEventListener`), com a entrega guardada no Event Publication Registry do Spring Modulith: se a gravação falhar, a publicação fica pendente e é reentregue ao reiniciar. A gravação é idempotente (chave única do fato), e a tabela é somente inserção por `REVOKE` e por gatilhos (`V9`). (−) o registro aparece alguns instantes depois da operação.

---

<a id="adr-008"></a>

## ADR-008 – Verificação de fronteiras com Spring Modulith
**Status:** Aceita

**Decisão:** teste `ApplicationModules.of(JuridoraApiApplication.class).verify()` no build; ArchUnit para regras adicionais (domínio sem dependência de adaptadores; controllers apenas em `adaptador.entrada.web`).

**Consequências:** (+) violações quebram o build. (−) exige expor APIs públicas explicitamente.

---

<a id="adr-009"></a>

## ADR-009 – DDD pragmático
**Status:** Aceita

**Decisão:** DDD tático completo em `autorizacao`, `escritorio`, `atividade`, `processo`, `financeiro`; estrutura simplificada em `cliente`, `identidade`, `documento`, `notificacao`, `auditoria`, `portabilidade` e `painel` (dashboard, só leitura, sem domínio nem tabelas). As categorias e os centros de custo (HU31) ficaram como agregados do `financeiro`.

**Consequências:** (+) esforço concentrado onde há regras ricas. (−) dois padrões de estrutura no projeto.

---

<a id="adr-010"></a>

## ADR-010 – Stack Java 25 + Maven + Spring Boot + PostgreSQL
**Status:** Aceita

**Decisão:** Java 25 (LTS), Maven 3.10.3 (com Maven Wrapper), IntelliJ IDEA, Spring Boot 4.2.0, Spring Data JPA, Spring Modulith 2.2.0, Spring Security (OAuth2 Resource Server para validar o JWT), Spring Boot Actuator, PostgreSQL 18, Flyway, Docker, JUnit, Testcontainers. O projeto foi gerado pelo Spring Initializr com o Spring Boot 4.1.2 e atualizado em 27/11/2026 pelos PRs do Dependabot (Spring Boot 4.2.0, Spring Modulith 2.2.0, SpringDoc 3.2.1, Maven 3.10.2; Maven 3.10.3 em 17/12/2026); as versões de Hibernate (7.4), Spring Security (7.2), Flyway (12.11), JUnit (6.1) e Testcontainers (2.0) são as gerenciadas pelo Spring Boot 4.2.0. Depois, também pelo Dependabot: Maven 3.10.3 e AWS SDK 2.60.4 (17/12/2026). Banco em memória (H2) não é usado: o RLS (ADR-003) só é testado de verdade no PostgreSQL, via Testcontainers.

**Consequências:** (+) ecossistema maduro e alinhado ao curso; (+) versões compatíveis entre si garantidas pelo Spring Boot. (−) bibliotecas fora do Spring Boot (SpringDoc, AWS SDK) têm versão declarada no `pom.xml` e precisam ser atualizadas manualmente. O ArchUnit não é declarado: vem pelo Spring Modulith, que o usa também em tempo de execução. Declará-lo com escopo `test` impediria a aplicação de subir.

---

<a id="adr-011"></a>

## ADR-011 – Documentação da API com SpringDoc OpenAPI
**Status:** Aceita

**Contexto:** a [Especificação da API](especificacao-da-api.md) define convenções e o mapa de endpoints, mas a especificação definitiva precisa acompanhar o código, servir ao frontend e permitir testar a API na demonstração.

**Decisão:** gerar a especificação OpenAPI 3 a partir dos controllers com **SpringDoc OpenAPI 3.2.1** (`springdoc-openapi-starter-webmvc-ui`), com Swagger UI configurado para autenticação Bearer (JWT). As rotas `/v3/api-docs/**` e `/swagger-ui/**` ficam liberadas nos perfis `local` e `demo` e desativadas em produção (`springdoc.api-docs.enabled=false`).

**Situação (17/12/2026):** a documentação vem desligada por padrão (`springdoc.api-docs.enabled` e `springdoc.swagger-ui.enabled` como `false` no `application.yaml`): sem perfil, como em produção, as rotas respondem 404. O perfil `local` e os testes (`src/test/resources/config/application.yaml`, que vale também no `./mvnw spring-boot:test-run`) a ligam; o `DocumentacaoApiForaDeProducaoTest` confere. O perfil `demo` não existe: a demonstração usa o `local`. A especificação também gera o cliente TypeScript do frontend (ng-openapi-gen): `operationId` legível, todo campo de resposta obrigatório e os anuláveis com `@Nullable`, `201`/`202` nas criações (`DocumentacaoApiIT`).

**Consequências:** (+) documentação sempre igual ao código; (+) facilita a integração com o frontend e a apresentação à banca. (−) exposição indevida da API se a configuração de produção não for aplicada.

---

<a id="adr-012"></a>

## ADR-012 – Contexto de tenant com `ScopedValue` e RLS definido no início da transação
**Status:** Aceita

**Contexto:** a HU03 exige a infraestrutura de tenant antes do login (EP02), e o emissor do JWT ainda não foi definido. Além das requisições HTTP, os consumidores de eventos também precisam de tenant (ADR-003, ADR-005), e eles rodam fora da requisição, sem JWT.

**Decisão:**
- **`TenantContext`** (`compartilhado.infraestrutura.tenant`) guarda o tenant e o usuário da execução em um `ScopedValue` (Java 25). Os valores valem só dentro de `executarComo(tenant, usuario, ação)`, não vazam entre requisições nem entre threads e não podem ser trocados no meio da execução.
- **Quem define o tenant é sempre um adaptador de entrada:** o filtro do Spring Security a partir da claim `tenant_id` do JWT validado (HU06), o listener de evento a partir de `EventoDominio#tenantId()`, ou o teste. Casos de uso e domínio só leem o tenant. O `TenantContext` não depende do emissor do JWT.
- **Camada 1:** `TenantIdentifierResolver` informa o tenant ao Hibernate. As entidades estendem `EntidadeTenant` (`@TenantId`).
- **Camada 2:** `TenantJpaTransactionManager` executa `set_config('app.tenant_id', …, true)` no início de **cada** transação.
- **Falha segura:** sem tenant, o resolver usa um UUID inexistente e o `app.tenant_id` fica vazio. Consultas voltam vazias e inserções são rejeitadas.
- **O tenant é definido antes da transação.** `executarComo` com transação já ativa lança exceção. Por isso controllers e listeners não são `@Transactional`, e os listeners que acessam dados usam `@Async @TransactionalEventListener` em vez de `@ApplicationModuleListener`.

**Consequências:**
- (+) Isolamento testável sem o emissor do JWT; a HU06 só acrescenta o filtro.
- (+) A mesma infraestrutura serve HTTP, eventos e testes.
- (+) O tenant não vaza entre conexões do pool, porque o `set_config` local termina com a transação.
- (−) O acesso a dados precisa acontecer dentro de transação: métodos de consulta do Spring Data declarados na interface não são transacionais por padrão.
- (−) Listeners não podem usar `@ApplicationModuleListener` quando acessam dados.

---

<a id="adr-013"></a>

## ADR-013 – Cadastro de escritório sem JWT: tenant gerado pelo sistema antes da transação
**Status:** Aceita

**Contexto:** o cadastro (HU05, `POST /api/autenticacao/cadastro`) é público e cria o próprio tenant. Ainda não existe JWT, mas `usuario` e `grupo` têm `@TenantId` e RLS, e pela ADR-012 o tenant precisa estar definido antes de a transação começar.

**Decisão:**
- O serviço de aplicação `CadastroEscritorioServico` (módulo `identidade`) **não é transacional**. Ele valida os dados, calcula o hash da senha, gera o `escritorioId` (`UUID.randomUUID()`) e chama `TenantContext.executarComo(escritorioId, null, …)`.
- Só dentro desse escopo é chamado o bean `@Transactional` `CadastroEscritorioTransacional`, que grava escritório (`EscritorioApi`), grupos padrão (`AutorizacaoApi`) e Proprietário na mesma transação. Assim `@TenantId` e `set_config('app.tenant_id')` já valem para o escritório novo, e o RLS aceita as inserções.
- O tenant continua sem vir da requisição (RNF02): um `tenantId` enviado no corpo é ignorado.
- A unicidade do e-mail é garantida pela restrição `uk_usuario_email`, que vale para a tabela inteira mesmo com RLS. A violação desfaz a transação e vira `409`.

**Consequências:**
- (+) Nenhuma exceção ao RLS: o cadastro grava como qualquer caso de uso, só que com o tenant gerado pelo sistema.
- (+) Tudo ou nada: com e-mail repetido não sobra escritório nem grupo.
- (−) `created_by` fica nulo nos registros do cadastro, porque ainda não há usuário no contexto.
- (−) O `409` revela que um e-mail existe (exigido pelo critério 2 da HU05); mitigar com limite de requisições.

---

<a id="adr-014"></a>

## ADR-014 – Emissor do JWT: a própria aplicação, com `JwtEncoder`
**Status:** Aceita (decisão do autor, 21/11/2026)

**Contexto:** o login (HU06, RF02) precisa emitir um token com o `tenant_id` (RNF02). As opções registradas eram um emissor próprio (Spring Security + `JwtEncoder`) ou o Spring Authorization Server. A Especificação da API já previa `POST /api/autenticacao/login` com e-mail e senha em JSON.

**Decisão:**
- O módulo `identidade` emite o token no login, por uma porta (`EmissorToken`) implementada com o `JwtEncoder` do Spring Security. A mesma aplicação valida o token com o OAuth2 Resource Server.
- Assinatura **RS256**: a chave privada só assina e a pública só valida. As duas vêm de variável de ambiente (`JWT_CHAVE_PRIVADA`, `JWT_CHAVE_PUBLICA`, em PEM). Sem elas (perfil `local` e testes), um par temporário é gerado na inicialização.
- Validade de **15 minutos**, sem *refresh token* no MVP (a sessão passou a ser renovada pela [ADR-018](#adr-018)).
- Claims: `iss`, `sub` (usuário), `tenant_id`, `proprietario`, `permissoes`, `iat`, `exp` e `jti`.
- Nas requisições, o `TenantDoTokenFiltro` lê `tenant_id` e `sub` do token **já validado** e define o tenant (ADR-012). O Spring Security nega por padrão: só cadastro, login, documentação da API e `/actuator/health` são públicos.

**Alternativa descartada:** Spring Authorization Server. Ele não oferece login por e-mail e senha via JSON (o grant `password` foi removido no OAuth 2.1). Exigiria o fluxo *Authorization Code* com tela de login no servidor, mudando o contrato da API e o frontend, além de mais configuração para um único cliente.

**Consequências:**
- (+) Contrato simples (`POST` com JSON) e testável de ponta a ponta com Testcontainers.
- (+) Com RS256, um módulo extraído no futuro valida o token só com a chave pública.
- (−) Permissões no token só mudam no próximo login (até 15 minutos de atraso). *Desde a [ADR-018](#adr-018), mudam também na renovação da sessão, sem novo login.*
- (−) Token *stateless*: o logout (HU07) precisa de uma lista de `jti` revogados ([ADR-016](#adr-016)).
- (−) Sem as variáveis de ambiente, os tokens deixam de valer a cada reinício (aceitável fora de produção).

---

<a id="adr-015"></a>

## ADR-015 – Login sem tenant: função `SECURITY DEFINER` para a credencial
**Status:** Aceita

**Contexto:** no login ainda não se sabe o escritório do usuário. A tabela `usuario` tem RLS com `FORCE`, então nenhuma consulta sem tenant devolve linhas, nem para o dono da tabela. A aplicação conecta como `app_user`, sem `BYPASSRLS` (ADR-003).

**Decisão:**
- Migração `V5__criar_funcao_credencial_login.sql`: função `credencial_por_email(email)`, `SECURITY DEFINER`, dona `app_owner`, com `search_path` fixo. Ela devolve **só** `id`, `tenant_id`, `senha_hash` e `ativo` de um único e-mail.
- Política `leitura_credencial_login` em `usuario`, `FOR SELECT TO app_owner USING (true)`. Ela vale só para o papel `app_owner`, e o `app_user` (que não é membro dele) só chega nesse papel executando a função.
- Encontrada a credencial e conferida a senha, o resto do login roda normalmente dentro de `TenantContext.executarComo(tenant_id, …)`, sob RLS.

**Consequências:**
- (+) É a única exceção ao RLS, pequena, testada (`CredencialLoginIT`) e restrita ao módulo `identidade`.
- (+) O `app_user` continua sem ler `usuario` sem tenant ou de outro escritório.
- (−) Quem executar SQL como `app_user` consegue saber, e-mail por e-mail, se um usuário existe e o hash da senha dele. Mesmo nível de exposição do próprio login, que é protegido pelo bloqueio de tentativas.

---

<a id="adr-016"></a>

## ADR-016 – Logout: lista de `jti` revogados no banco
**Status:** Aceita (decisão do autor, 22/11/2026)

**Contexto:** o JWT é *stateless* e vale até o `exp`, 15 minutos (ADR-014). Só descartar o token no cliente não atende a Política de Segurança ("logout / invalidação de sessão"): quem copiou o token continuaria usando até ele expirar. O servidor precisa lembrar dos tokens encerrados até que expirem.

**Decisão:**
- `POST /api/autenticacao/sair` (autenticado) grava o `jti` do token da requisição na tabela `token_revogado` (`V6`), do módulo `identidade`, com `usuario_id` e `expira_em` (o `exp` do token). Só o token da chamada é encerrado; outros logins do mesmo usuário continuam valendo.
- A tabela segue o modelo das tabelas de negócio: `tenant_id` (preenchido pelo tenant da transação, `DEFAULT`), índice e RLS com `FORCE`.
- O `TenantDoTokenFiltro`, já dentro do tenant do token, consulta a porta `TokensRevogados` (renomeada para `SessoesAtivas` na HU08; ver adendo) (em `compartilhado.infraestrutura.seguranca`, implementada pela `identidade`) e responde `401` se o `jti` estiver revogado. A consulta fica no filtro, e não no validador do JWT, porque precisa do tenant para passar pelo RLS. Token sem `jti` válido também é recusado.
- Uma tarefa agendada (a cada hora) remove os registros vencidos pela função `remover_tokens_revogados_vencidos()` (`SECURITY DEFINER`, dona `app_owner`, `search_path` fixo), com as políticas `leitura_tokens_vencidos` e `limpeza_tokens_vencidos` só para o `app_owner`. Ela apaga apenas registros com `expira_em` mais de 5 minutos no passado (margem para a tolerância de relógio do validador, 60 s).

**Alternativas descartadas:**
- *Lista em memória:* mais simples, mas um reinício da aplicação faria tokens revogados voltarem a valer até expirar, e a lista não seria compartilhada entre instâncias.
- *Só no cliente:* o servidor não invalida nada.
- *Redis:* padrão comum para listas de revogação, mas acrescentaria um serviço de infraestrutura ao MVP só para esta função.

**Consequências:**
- (+) O token encerrado deixa de valer na hora, em qualquer rota, mesmo depois de reinício e com várias instâncias.
- (+) A tabela fica pequena: cada registro dura no máximo 15 minutos além da margem.
- (−) Uma consulta por chave primária a mais em cada requisição autenticada.
- (−) Segunda exceção ao RLS (depois da ADR-015), restrita a apagar registros vencidos e testada em `TokenRevogadoIT`.

**Adendo (HU08, 22/11/2026):** a porta passou a se chamar `SessoesAtivas` e responde se a sessão do token ainda vale. Em uma única consulta, sob RLS, ela verifica:
- se o `jti` não está revogado;
- se o usuário existe e está ativo;
- se o `iat` não é anterior a `usuario.sessoes_validas_desde` (`V7`).

Assim, desativar um usuário derruba na hora os tokens que ele já tinha, e reativá-lo não devolve a validade a eles. O número de consultas por requisição não muda, e o filtro passa a exigir também a claim `iat`.

---

<a id="adr-017"></a>

## ADR-017 – Armazenamento dos documentos: porta com adaptadores de disco e S3
**Status:** Aceita (decisão do autor, 03/12/2026)

**Contexto:** a HU33 (RF36) anexa arquivos de até 25 MB a clientes, processos, atividades e contratos. O conteúdo precisa ficar isolado por escritório, sobreviver a reinícios e não pesar no banco. O README prevê o "Storage" como adaptador de saída, mas não escolhia o produto.

**Decisão:**
- Os metadados ficam na tabela `documento` (`V26`, com `tenant_id` e RLS); o conteúdo, atrás da porta `ArmazenamentoDeArquivos` (gravar, abrir, remover), na chave `<tenant>/<uuid>` gerada pela aplicação: o nome enviado nunca vira caminho.
- Dois adaptadores, escolhidos por `juridora.armazenamento.tipo`: `DISCO` (padrão: uma pasta local, para desenvolvimento, testes e instalação com uma instância só) e `S3` (AWS SDK v2, para AWS S3 ou serviços compatíveis como MinIO e Cloudflare R2, com endpoint e acesso por caminho configuráveis; credenciais do ambiente quando não informadas). O bucket é criado e protegido fora da aplicação (privado, versionado, com criptografia do lado do servidor).
- O upload segue o OWASP File Upload Cheat Sheet: lista de extensões aceitas, assinatura do conteúdo conferida, tamanho máximo, tipo de conteúdo definido pelo servidor, download sempre como anexo com `nosniff`.
- O conteúdo é gravado fora da transação; os metadados, numa transação curta que trava o dono (`FOR SHARE`) e a cota do plano (trava consultiva). Se ela falhar, o conteúdo é apagado; na exclusão, o conteúdo sai depois do commit.

**Alternativas descartadas:**
- *Conteúdo no PostgreSQL (`bytea`):* backup e RLS de graça, mas aumenta o banco, os backups e a memória das consultas; desaconselhado acima de poucos MB por arquivo.
- *Só disco local:* não atende várias instâncias da aplicação nem armazenamento gerenciado.
- *Só S3:* exigiria um serviço S3 em todo ambiente de desenvolvimento e teste.

**Consequências:**
- (+) Trocar de armazenamento é configuração; o domínio e os casos de uso não mudam.
- (+) Arquivos fora do banco: o PostgreSQL fica pequeno, e o S3 oferece durabilidade, versionamento e ciclo de vida.
- (−) Banco e armazenamento não têm transação comum: uma falha entre os dois pode deixar um arquivo órfão (sem metadados, invisível), registrado em log. Nunca fica metadado sem arquivo, salvo exclusão manual no armazenamento.
- (−) O backup do escritório (HU35) precisa levar também o conteúdo do armazenamento. Na HU35, a porta e os adaptadores passaram para o `compartilhado` (`compartilhado.armazenamento`, `compartilhado.infraestrutura.armazenamento`), usados também pela `portabilidade` para guardar os pacotes de backup e exportação.
- (−) A imagem oficial do MinIO deixou de ser publicada no Docker Hub; o adaptador S3 é testado com o Adobe S3Mock (`ArmazenamentoS3IT`).

---

<a id="adr-018"></a>

## ADR-018 – Renovação deslizante da sessão
**Status:** Aceita (07/12/2026)

**Contexto:** o token vale 15 minutos e não havia renovação (ADR-014): a sessão caía no meio do trabalho, e o frontend precisava de rascunho local e de um diálogo de novo login. A documentação de UX registrou essa lacuna como a de maior retorno para a experiência.

**Decisão:**
- `POST /api/autenticacao/renovar` (autenticado, sem corpo) troca o token ainda válido da requisição por um novo, sem senha. O token usado é revogado na `token_revogado` (ADR-016): a renovação é de uso único, e duas renovações simultâneas do mesmo token dão só um token novo (a segunda recebe `401`).
- As permissões são lidas de novo na renovação (como no login), e o usuário precisa estar ativo.
- Limite absoluto: a claim `auth_time` (início da sessão, como no OpenID Connect) passa de um token para o seguinte; a sessão dura no máximo `juridora.seguranca.jwt.duracao-maxima-sessao` (12 h) desde o login. O último token expira nesse limite, e depois dele a renovação responde `401` `/problemas/sessao-expirada`.
- Ficam valendo a validade curta (15 min), a revogação no logout e a recusa de tokens anteriores a `sessoes_validas_desde`.

**Alternativa descartada:** *refresh token* separado (opaco, guardado no banco e rotacionado a cada uso). É o padrão do OAuth, mas exige tabela, rotação com detecção de reuso e, para valer a pena, cookie `HttpOnly` (o frontend guarda o token no `sessionStorage`). Num cliente só, de primeira parte, a renovação do próprio token de acesso dá o mesmo resultado com menos peças.

**Consequências:**
- (+) Sem migração: reaproveita a revogação da ADR-016.
- (+) Sessão parada por mais de 15 minutos termina (nada para renovar), o que protege máquinas compartilhadas do escritório.
- (+) Permissões alteradas entram na próxima renovação, não só no próximo login.
- (−) Quem obtiver um token válido pode mantê-lo vivo até o limite da sessão (no máximo 12 h), como num *refresh token* roubado; o logout e a desativação do usuário continuam encerrando na hora.

---

## Decisões pendentes

| Tema | Opções | Responsável |
|---|---|---|
| Hospedagem da demonstração | *a levantar* (a imagem Docker da API já existe) | Autor |

Decididas depois: frontend em **Angular 22** em repositório próprio (04/12/2026) e backup/exportação em **ZIP** com JSON ou CSV (HU35, ADR-006).
