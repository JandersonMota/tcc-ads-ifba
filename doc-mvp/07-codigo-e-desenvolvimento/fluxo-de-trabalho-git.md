# Fluxo de Trabalho com Git e GitHub

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 28/12/2026

## 1. Repositório

- Repositórios (GitHub):
  - [`tcc-ads-ifba`](https://github.com/JandersonMota/tcc-ads-ifba): documentação; a documentação do MVP fica em `doc-mvp/`.
  - [`tcc-backend-ads-ifba`](https://github.com/JandersonMota/tcc-backend-ads-ifba): código do backend.
  - [`tcc-frontend-ads-ifba`](https://github.com/JandersonMota/tcc-frontend-ads-ifba): código do frontend (Angular, decisão do autor em 04/12/2026), em repositório próprio: CI, ruleset e implantação independentes do backend; o contrato com a API vem do OpenAPI do backend.
- Arquivos que **não** são versionados: `.env`, segredos, `target/`, `node_modules/`, configurações pessoais da IDE (`.idea/workspace.xml`).

## 2. Branches *(GitHub Flow simplificado)*

```
main ───●─────────●─────────●──────►   sempre estável e com CI verde
         \       /  \       /
          feat/...   fix/...
```

| Prefixo | Uso | Exemplo |
|---|---|---|
| `feat/` | Nova funcionalidade | `feat/delegar-atividade` |
| `fix/` | Correção | `fix/rls-consulta-nativa` |
| `docs/` | Documentação | `docs/manual-financeiro` |
| `test/` | Somente testes | `test/isolamento-financeiro` |
| `refactor/` | Refatoração | `refactor/cliente-api` |
| `chore/` | Build, CI, dependências | `chore/ci-maven` |

- `main` protegida: merge apenas por *pull request* com CI passando (ver §2.1).
- Branches curtas (idealmente até uma história).

### 2.1 Proteção da branch `main`

A regra "merge apenas por PR com CI verde" é garantida pelo próprio GitHub, e não apenas por convenção, por meio de um *ruleset* aplicado à branch padrão em cada repositório (**Settings → Rules → Rulesets**).

| Regra | Configuração | Motivo |
|---|---|---|
| Nome / alvo | `protecao-main`, aplicado à *default branch* (`main`), status `Active` | Uma única regra para a branch estável |
| *Restrict deletions* | Ativada | Impede apagar a `main` |
| *Block force pushes* | Ativada | Impede reescrever o histórico publicado |
| *Require a pull request before merging* | Ativada, com **0 aprovações** obrigatórias | Todo código entra por PR; com um único desenvolvedor, o GitHub não permite aprovar o próprio PR |
| *Require status checks to pass* | Check `Build e testes (mvn verify)` (job do `.github/workflows/ci.yml`) + *Require branches to be up to date before merging* | O merge só acontece com compilação, testes de integração (Testcontainers), isolamento multi-tenant e `ApplicationModules.verify()` passando |
| *Require linear history* | Opcional (merge por *squash*) | Um commit por história na `main`, no padrão Conventional Commits |
| *Bypass list* | Vazia | Nem o administrador ignora a regra |

Consequências:
- `git push` direto na `main` é rejeitado; todo trabalho segue o ciclo branch → PR → CI → merge.
- PRs do Dependabot também só recebem merge com o CI verde.
- Rulesets só são aplicados em repositórios **públicos** ou em contas com plano pago (GitHub Pro/Team). Se o repositório for privado em conta gratuita, a regra fica apenas registrada e a proteção volta a depender de disciplina.

No repositório de documentação (`tcc-ads-ifba`), o `protecao-main` é mais leve (decisão do autor em 03/12/2026, aplicado no GitHub no mesmo dia): só *Restrict deletions* e *Block force pushes*, sem *bypass*. Não há CI nem PR obrigatório: os commits de documentação continuam indo direto para a `main`.

## 3. Commits *(Conventional Commits)*

```
<tipo>(<módulo>): <descrição no imperativo>

feat(atividade): permite delegar atividade a usuário
fix(escritorio): define app.tenant_id em listeners de eventos
test(cliente): adiciona testes de isolamento multi-tenant
docs(api): documenta endpoints do financeiro
```

Tipos: `feat`, `fix`, `docs`, `test`, `refactor`, `chore`, `build`, `ci`.

## 4. Pull requests

Mesmo desenvolvendo sozinho, usar PR para registrar o histórico e acionar o CI.

Modelo de descrição:
```
## O que foi feito
## História / issue relacionada
## Checklist
- [ ] Testes de isolamento e autorização
- [ ] Migração com tenant_id + RLS (se houver tabela)
- [ ] Documentação em `doc-mvp/` atualizada
```

## 5. Integração contínua

Implementada na HU04 com GitHub Actions (`.github/workflows/ci.yml`, no repositório do backend).

**Quando executa**
- *Push* em qualquer branch, *pull request* para a `main` e execução manual (`workflow_dispatch`).
- Uma nova execução na mesma branch cancela a anterior, que ainda estava em andamento (`concurrency`).
- O token do workflow tem permissão somente de leitura (`contents: read`).

**Etapas** (job `Build e testes (mvn verify)`, `ubuntu-latest`, limite de 30 min)
1. *Checkout* do código.
2. Configuração do JDK 25 (Temurin), com cache das dependências Maven.
3. `./mvnw -B -ntp verify`, que executa:
   - testes unitários e de arquitetura (Surefire): `ModularidadeTest` (`ApplicationModules.verify()`) e `CamadasTest` (regras ArchUnit, ADR-008);
   - testes de integração `*IT` (Failsafe) com PostgreSQL 18 real via Testcontainers, incluindo o isolamento multi-tenant (`IsolamentoMultiTenantIT`);
   - relatório de cobertura do JaCoCo em `target/site/jacoco`.
4. Publicação dos artefatos (retenção de 14 dias):

| Artefato | Conteúdo | Quando |
|---|---|---|
| `relatorios-de-testes` | `target/surefire-reports/` e `target/failsafe-reports/` | Sempre, inclusive com falha |
| `cobertura-jacoco` | `target/site/jacoco/` | Sempre, inclusive com falha |
| `documentacao-modulos` | `target/spring-modulith-docs/` (diagramas PlantUML e *canvases* dos módulos) | Somente com sucesso |

Se algum teste falhar, o workflow falha e o PR fica bloqueado pelo *status check* obrigatório (§2.1).

**Dependabot** (`.github/dependabot.yml`): verificação semanal, às segundas-feiras.

| Ecossistema | Diretório | Prefixo do commit | Observação |
|---|---|---|---|
| Maven | `/` | `chore(deps)` | No máximo 5 PRs abertos; dependências `org.springframework*` e `org.springdoc*` agrupadas em um único PR |
| GitHub Actions | `/` | `chore(ci)` | Atualiza as versões das *actions* do workflow |
| Docker | `/` | — | Imagens base do `Dockerfile` da API |
| Docker Compose | `/docker` | `chore(docker)` | Mantém o PostgreSQL na série 18 (ignora atualizações de versão maior) |

**Frontend** (`.github/workflows/ci.yml` do `tcc-frontend-ads-ifba`, job `Build e testes (ng build + ng test)`, limite de 15 min), nos mesmos gatilhos:
1. Node da versão do `.nvmrc` (24 LTS) e `npm ci`.
2. Formatação conferida com o Prettier.
3. Cliente da API gerado de novo (`npm run api:gerar`): falha se `src/app/api` não bater com `openapi/juridora-api.json`.
4. `ng build` e `ng test --watch=false` (Vitest).

## 6. Versionamento e releases

- Versões no formato **SemVer** (`0.1.0`, `0.2.0`…); `1.0.0` = MVP entregue à banca.
- Tag e *release* no GitHub ao fim de cada fase do [Plano do Projeto](../05-planejamento-e-gestao/plano-do-projeto.md).
- `CHANGELOG.md` no repositório *(proposta)*.
