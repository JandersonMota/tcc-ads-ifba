# Plano de Implantação

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 10/10/2026

## 1. Ambientes

| Ambiente | Finalidade | Infraestrutura |
|---|---|---|
| Local | Desenvolvimento | Docker Compose (PostgreSQL) + aplicação na IDE |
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
| Imagem Docker do backend | `Dockerfile` multi-stage (build Maven + JRE 25) |
| Frontend | Build estático do framework escolhido |
| `docker-compose.yml` | Sobe banco, backend e frontend juntos (demonstração local) |
| Migrações | Executadas pelo Flyway na inicialização (ou etapa separada com usuário `app_owner`) |

## 4. Configuração

- Configuração por **variáveis de ambiente** (12-factor); nada sensível no repositório.
- Perfis Spring: `local`, `test`, `demo`.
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
