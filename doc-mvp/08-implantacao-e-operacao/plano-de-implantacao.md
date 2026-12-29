# Plano de Implantação

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 17/12/2026

## 1. Ambientes

| Ambiente | Finalidade | Infraestrutura |
|---|---|---|
| Local | Desenvolvimento | Docker Compose (PostgreSQL) + aplicação na IDE, ou banco e API em contêineres (`--profile api`); frontend com `ng serve` e proxy para a API |
| CI | Testes automatizados | GitHub Actions + Testcontainers |
| Demonstração | Apresentação à banca e validação com usuários | *Provedor a definir*; plano B: Docker Compose local |

Um ambiente de produção fica fora do escopo do MVP.

## 2. Topologia da demonstração

```
Navegador ──HTTPS──► [Proxy reverso / TLS] ──► [Backend Spring Boot (contêiner)] ──► [PostgreSQL]
                              │
                              └──► [Frontend estático]
```

## 3. Artefatos

| Artefato | Como é gerado |
|---|---|
| Imagem Docker do backend | `Dockerfile` multi-stage (build com `eclipse-temurin:25-jdk`, execução com `eclipse-temurin:25-jre`, usuário sem privilégios, porta 8080) — **pronto** |
| Frontend | Build estático do Angular (`ng build`), no repositório `tcc-frontend-ads-ifba` |
| `docker/docker-compose.yml` | Hoje sobe o banco e, com `--profile api`, a API (`juridora-api`); o frontend ainda não entra no Compose |
| Migrações | Executadas pelo Flyway na inicialização (ou etapa separada com usuário `app_owner`) |

## 4. Configuração

- Configuração por **variáveis de ambiente** (12-factor); nada sensível no repositório.
- Perfis Spring: existe só o `local` (os testes configuram o banco pelo `TestcontainersConfiguration`). Sem perfil (produção), o Swagger UI e o `/v3/api-docs` ficam desligados; o perfil `local` os liga. Um perfil `demo` próprio não existe.
- Chaves do JWT fixas (`JWT_CHAVE_PRIVADA`/`JWT_CHAVE_PUBLICA`): sem elas, cada reinício gera um par novo e derruba as sessões.
- Armazenamento dos documentos e pacotes: disco com volume persistente ou S3 (`JURIDORA_ARMAZENAMENTO`).
- HTTPS obrigatório fora do ambiente local.
- Aplicação conecta ao banco com usuário **sem `BYPASSRLS`**.

## 5. Procedimento de implantação

1. Garantir CI verde em `main` e criar a *tag* da versão.
2. Gerar imagem Docker com a *tag*.
3. **Backup do banco** do ambiente (ver [Runbook](runbook-de-operacao.md)).
4. Publicar a nova imagem; o Flyway aplica as migrações pendentes.
5. Verificar *health check* (`/actuator/health`).
6. Executar teste de fumaça: login, listar clientes, teste de isolamento CT01.
7. Registrar a versão implantada.

## 6. Rollback

- Voltar para a imagem da versão anterior.
- Migrações Flyway não são desfeitas automaticamente: preferir migrações **compatíveis com a versão anterior** (adicionar antes de remover). Em último caso, restaurar o backup do passo 3.

## 7. Checklist antes da defesa

- [ ] Ambiente de demonstração no ar e testado no dia anterior.
- [ ] Dados fictícios carregados (Escritórios A e B).
- [ ] Docker Compose local funcionando como plano B.
- [ ] Vídeo da demonstração gravado como plano C.
