# Configuração do Ambiente de Desenvolvimento

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.3 (alinhado ao código implementado) · **Atualizado em:** 17/12/2026

## 1. Pré-requisitos

| Ferramenta | Versão | Observação |
|---|---|---|
| JDK | 25 (LTS) | Ex.: Eclipse Temurin 25 |
| Maven | 3.10.3 | Opcional: o Maven Wrapper (`mvnw` / `mvnw.cmd`) incluído no repositório baixa o Maven 3.10.3 automaticamente |
| IntelliJ IDEA | Atual | Plugins: Spring (Ultimate) ou equivalente; Docker |
| Docker | Docker Desktop (Windows) | Necessário para o PostgreSQL local e para o Testcontainers |
| PostgreSQL | 18 | Executado em contêiner; não precisa ser instalado na máquina. Docker Compose: `postgres:18.7`; testes (Testcontainers): `postgres:18` |
| Git | Atual | |
| Node.js | 24 LTS (`.nvmrc` do frontend; no Windows, pelo nvm-windows) | |

Verificar:
```bash
java -version     # deve mostrar 25
mvn -version      # deve mostrar 3.10.3 e Java 25 (ou ./mvnw -version)
docker version
```

## 2. Obter o código

```bash
# Código do backend
git clone https://github.com/JandersonMota/tcc-backend-ads-ifba.git
cd tcc-backend-ads-ifba

# Documentação (opcional)
git clone https://github.com/JandersonMota/tcc-ads-ifba.git
```

Identificação do projeto (conforme o `pom.xml`):

| Campo | Valor |
|---|---|
| Project / Language | Maven / Java 25 |
| Spring Boot | 4.2.0 (parent `spring-boot-starter-parent`) |
| Group / Artifact | `br.com.juridora` / `juridora-api` |
| Versão | `0.0.1-SNAPSHOT` |
| Package name | `br.com.juridora` |
| Classe principal | `br.com.juridora.JuridoraApiApplication` |
| Packaging | Jar |
| Configuration | YAML (`application.yaml`) |

Dependências declaradas no `pom.xml`:

| Grupo | Dependências |
|---|---|
| Web / API | Spring Web MVC (`spring-boot-starter-webmvc`), SpringDoc OpenAPI 3.2.1 (`springdoc-openapi-starter-webmvc-ui`), Validation |
| Persistência | Spring Data JPA, PostgreSQL Driver, Flyway (`spring-boot-starter-flyway` + `flyway-database-postgresql`) |
| Modularidade | Spring Modulith 2.2.0 (core, JPA, actuator, observability, runtime) |
| Observabilidade | Spring Boot Actuator |
| Segurança | Spring Security e OAuth2 Resource Server (JWT RS256 emitido pela própria aplicação, ADR-014) |
| Armazenamento | AWS SDK v2 (`s3`, `netty-nio-client`, versão pelo `bom`): S3, MinIO ou R2 para os documentos e os pacotes de portabilidade (ADR-017) |
| Testes | Testes dos starters (actuator, data-jpa, flyway, security, oauth2-resource-server, validation, webmvc), Spring Boot Testcontainers, Testcontainers 2 (JUnit Jupiter e PostgreSQL), Spring Modulith Test, ArchUnit 1.5.1 (via Spring Modulith; regras de camadas em `CamadasTest`); o S3 é testado com o Adobe S3Mock em contêiner (`ArmazenamentoS3IT`) |
| Build | `spring-boot-maven-plugin`, Failsafe (testes de integração `*IT` no `verify`), JaCoCo 0.8.16 (relatório em `target/site/jacoco` no `verify`) |

H2 não foi incluído de propósito (ver [Plano de Testes](../06-qualidade-e-testes/plano-de-testes.md)). O ArchUnit **não** é declarado no `pom.xml`: vem pelo Spring Modulith, que o usa também em tempo de execução. Declará-lo com `<scope>test</scope>` tira a biblioteca do classpath de execução, e a aplicação falha ao subir com `NoClassDefFoundError: com/tngtech/archunit/core/importer/ImportOption`.

## 3. Banco de dados local

O `docker-compose.yml` fica em `docker/` e sobe o contêiner **`juridora-postgres`** (imagem `postgres:18.7`):

```bash
docker compose -f docker/docker-compose.yml up -d       # sobe o banco
docker compose -f docker/docker-compose.yml down        # para (mantém os dados)
docker compose -f docker/docker-compose.yml down -v     # para e apaga os dados

# banco + API em contêiner (imagem do Dockerfile multi-stage, Temurin 25 JRE), API em localhost:8080
docker compose -f docker/docker-compose.yml --profile api up -d --build
```

| Item | Valor padrão |
|---|---|
| Contêiner / serviço | `juridora-postgres` |
| Imagem | `postgres:18.7` |
| Host / porta | `localhost` / `5432` |
| Banco | `juridora` |
| Volume de dados | `juridora-postgres-dados` (montado em `/var/lib/postgresql`) |
| Script de inicialização | `docker/postgres/01-criar-usuarios.sh` |

> A partir da imagem `postgres:18`, os dados ficam em `/var/lib/postgresql/18/docker`. Por isso o volume é montado em `/var/lib/postgresql`, e não em `/var/lib/postgresql/data` como nas versões anteriores.

Usuários do banco, criados pelo script de inicialização (executado **somente na primeira criação do volume**; depois de mudar o script ou as senhas, rodar `down -v`):

| Usuário | Uso | Privilégios |
|---|---|---|
| `postgres` | Administração | Superusuário; não é usado pela aplicação |
| `app_owner` | Migrações Flyway | Dono do schema `public` e das tabelas; sem `SUPERUSER` e sem `BYPASSRLS` |
| `app_user` | Aplicação | Apenas DML (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) via privilégios padrão; **sem** `SUPERUSER`, **sem** `BYPASSRLS` e sem permissão para criar tabelas. As migrações tiram dele o que a aplicação não faz: `UPDATE`/`DELETE` em `registro_auditoria` (V9) e `DELETE`/`TRUNCATE` em `escritorio` (V31) |

Conexão pelo IntelliJ (Database) ou pgAdmin: `localhost:5432`, banco `juridora`, usuário `app_user` (para ver o que a aplicação enxerga) ou `postgres` (administração).

## 4. Configuração

Arquivos de configuração do backend:

| Arquivo | Conteúdo |
|---|---|
| `src/main/resources/application.yaml` | Configuração comum: `spring.jpa.hibernate.ddl-auto: validate`, `open-in-view: false`, tempos limite da conexão (`statement_timeout=60s`, `idle_in_transaction_session_timeout=2min`) e do Flyway (`lock_timeout=5s`), eventos do Spring Modulith (`completion-mode: delete`), upload até 25 MB, paginação até 100, caminhos do SpringDoc, endpoints do Actuator e as propriedades `juridora.*` (JWT, bloqueio do login, limites do plano Free, armazenamento, notificações e portabilidade) |
| `src/main/resources/application-local.yaml` | Perfil `local`: conecta no `juridora-postgres`; aplicação como `app_user` e Flyway como `app_owner` |
| `src/main/resources/db/migration` | Migrações Flyway (`V{n}__descricao.sql`). `V1__criar_event_publication.sql` cria as tabelas do registro de eventos do Spring Modulith; `V2__criar_escritorio.sql`, a tabela `escritorio` (o tenant); até a `V31` (lista no [Modelo de Dados](../04-arquitetura-e-design-tecnico/modelo-de-dados.md#4-ordem-prevista-das-migrações)) |
| `src/test/resources/db/migration-teste` | Migrações aplicadas só nos testes (`V9999__criar_registro_isolamento.sql`, tabela dos testes de isolamento) |
| `docker/.env` | Variáveis do ambiente local (**não versionado**, listado no `.gitignore`) |
| `docker/.env.example` | Modelo do `docker/.env`, versionado e sem segredos: `cp docker/.env.example docker/.env` e trocar as senhas |

Variáveis de ambiente, lidas pelo Docker Compose e pelo perfil `local`. As três senhas são **obrigatórias no Docker Compose** (`${VAR:?}`): sem o `docker/.env`, o `docker compose` para com a mensagem da variável que falta. Fora do Docker, o perfil `local` ainda usa `app_owner`/`app_user` como padrão, só para desenvolvimento.

| Variável | Padrão | Descrição |
|---|---|---|
| `POSTGRES_PORTA` | `5432` | Porta do PostgreSQL no host |
| `POSTGRES_DB` | `juridora` | Nome do banco |
| `POSTGRES_USER` / `POSTGRES_PASSWORD` | `postgres` / **obrigatória** | Superusuário (administração) |
| `APP_OWNER_SENHA` | **obrigatória** | Senha do `app_owner` (Flyway) |
| `APP_USER_SENHA` | **obrigatória** | Senha do `app_user` (aplicação) |
| `API_PORTA` | `8080` | Porta da API no host (`--profile api`) |
| `SPRING_PROFILES_ACTIVE` | — | Usar `local` para conectar no banco do Docker Compose |
| `JWT_CHAVE_PRIVADA` / `JWT_CHAVE_PUBLICA` | vazias | Chaves RSA em PEM (a privada em PKCS#8) que assinam e validam o token (ADR-014); vazias, um par temporário a cada inicialização |
| `JURIDORA_ARMAZENAMENTO` | `DISCO` | `DISCO` ou `S3` (documentos e pacotes de portabilidade, ADR-017) |
| `JURIDORA_ARMAZENAMENTO_DIRETORIO` | `./dados/documentos` | Pasta do armazenamento em disco |
| `JURIDORA_S3_BUCKET`, `JURIDORA_S3_REGIAO` (`sa-east-1`), `JURIDORA_S3_ENDPOINT`, `JURIDORA_S3_ACESSO_POR_CAMINHO` (`false`), `JURIDORA_S3_CHAVE_ACESSO`, `JURIDORA_S3_CHAVE_SECRETA` | vazias | Só com `S3`; endpoint e acesso por caminho para MinIO ou R2; sem chaves, as credenciais do ambiente |

O `docker/.env.example` traz as variáveis acima com senhas de exemplo para trocar e os comandos `openssl` que geram as chaves do JWT.

Os valores acima são apenas de desenvolvimento. Segredos reais **nunca** são versionados.

## 5. Executar

```bash
./mvnw spring-boot:run -Dspring-boot.run.profiles=local  # aplicação com o banco do Docker Compose
./mvnw spring-boot:test-run                              # aplicação com PostgreSQL do Testcontainers (sem docker compose)
./mvnw test                                              # testes
./mvnw test -Dtest="ModularidadeTest,CamadasTest"        # só os testes de arquitetura (não precisa de Docker)
./mvnw verify                                            # todos os testes + relatório JaCoCo
```

No Windows (PowerShell/CMD), usar `mvnw.cmd` no lugar de `./mvnw`.

No IntelliJ: abrir a pasta como projeto Maven e definir o SDK 25. Para executar:
- **Com o banco do Docker Compose:** classe `br.com.juridora.JuridoraApiApplication` com o perfil `local` (campo *Active profiles*, ou carregando `docker/.env` em *Environment variables / EnvFile*).
- **Com o banco do Testcontainers:** classe `TestJuridoraApiApplication` (em `src/test/java`).

Com a aplicação no ar (a documentação da API só no perfil `local` ou no `spring-boot:test-run`):

| Endereço | Conteúdo |
|---|---|
| `http://localhost:8080/swagger-ui.html` | Swagger UI (SpringDoc) |
| `http://localhost:8080/v3/api-docs` | Especificação OpenAPI em JSON |
| `http://localhost:8080/actuator/health` | Estado da aplicação |

## 6. Problemas comuns

| Sintoma | Causa provável | Solução |
|---|---|---|
| `Failed to configure a DataSource: 'url' attribute is not specified` | Aplicação executada sem o perfil `local` | Ativar o perfil `local` (ou usar `TestJuridoraApiApplication`) |
| `password authentication failed` para `app_user`/`app_owner` | Senhas do `.env` alteradas depois da criação do volume | `docker compose -f docker/docker-compose.yml down -v` e subir novamente |
| Usuários `app_owner`/`app_user` não existem | Script de inicialização com fim de linha CRLF | O `.gitattributes` força LF em `*.sh`; reverter o arquivo com `git checkout` e recriar o volume |
| Testes de integração falham ao iniciar | Docker não está em execução | Iniciar o Docker Desktop |
| `Schema-validation: missing table` | Tabela mapeada sem migração Flyway | Criar a migração; o Hibernate só valida (`ddl-auto: validate`) |
| Consultas retornam vazio | `app.tenant_id` não definido na transação | Verificar se o caso de uso é `@Transactional` e passa pela definição do tenant |
| RLS não bloqueia nada | Conexão com usuário dono/superusuário | Usar `app_user` e `FORCE ROW LEVEL SECURITY` |
| Outras rotas do Actuator (`/actuator/modulith`, `/actuator/info`) respondem 401/403 | Só `/actuator/health` é público; o resto é `denyAll` (HU11) | A estrutura dos módulos fica em `target/spring-modulith-docs/`, gerada pelo `ModularidadeTest` |
| Rota nova responde 401 sem token ou 403 com token | Segurança nega por padrão | Declarar `@PreAuthorize` no endpoint; rota pública também precisa estar na lista da `SegurancaConfiguracao` |
