# Runbook de Operação

> **Escopo:** MVP (TCC) – ambiente de demonstração · **Status:** Rascunho v0.1 · **Atualizado em:** 10/10/2026

## 1. Operações básicas

| Operação | Comando (Docker Compose) |
|---|---|
| Subir tudo | `docker compose up -d` |
| Parar | `docker compose down` |
| Ver logs do backend | `docker compose logs -f backend` |
| Estado da aplicação | `GET /actuator/health` |
| Acessar o banco | `docker compose exec juridora-postgres psql -U app_owner -d juridora` |

> Ambiente de desenvolvimento: o `docker-compose.yml` atual fica em `docker/` e sobe apenas o banco (`juridora-postgres`, PostgreSQL 18); use `docker compose -f docker/docker-compose.yml ...`. O serviço `backend` entra quando o `Dockerfile` for criado.

## 2. Backup e restauração da infraestrutura

> Este é o backup do **banco inteiro** (todos os escritórios), responsabilidade de operação. O backup **de um escritório**, solicitado pelo proprietário, é funcionalidade do sistema (módulo `portabilidade`).

| Item | Definição *(proposta)* |
|---|---|
| Ferramenta | `pg_dump` (formato custom) ou snapshot do provedor |
| Frequência | Diária e antes de cada implantação |
| Retenção | 7 cópias diárias |
| Local | Fora do servidor da aplicação, com acesso restrito |
| Teste de restauração | Mensal, em banco separado |

```bash
# Backup
docker compose exec -T juridora-postgres pg_dump -U app_owner -Fc juridora > backup_$(date +%F).dump

# Restauração (em banco vazio)
docker compose exec -T juridora-postgres pg_restore -U app_owner -d juridora --clean < backup_AAAA-MM-DD.dump
```

## 3. Monitoramento e logs

- Logs estruturados com `tenant_id`, `user_id` e identificador da requisição; **sem** senhas, tokens ou documentos pessoais.
- Spring Boot Actuator: `health` e métricas básicas (exposição restrita). O Spring Modulith Actuator expõe também `/actuator/modulith` (estrutura dos módulos), igualmente restrito.
- Verificar periodicamente a tabela de publicação de eventos do Spring Modulith: eventos não concluídos indicam falha em listeners (auditoria/notificação).

## 4. Procedimentos de incidente

| Situação | Ação |
|---|---|
| Aplicação fora do ar | Ver logs → reiniciar contêiner → se persistir, voltar à versão anterior |
| Banco indisponível | Verificar contêiner/volume → restaurar último backup se houver corrupção |
| Eventos de auditoria pendentes | Ver erro no log do listener → corrigir → reprocessar publicações incompletas |
| **Suspeita de acesso entre escritórios** | Tratar como incidente de segurança crítico: preservar logs, identificar escopo via `registro_auditoria`, corrigir, executar testes de isolamento; avaliar comunicação conforme LGPD (ver [Conformidade LGPD](../10-seguranca-e-conformidade/conformidade-lgpd.md)) |
| Credenciais vazadas | Trocar segredos (banco, chave do JWT), invalidar tokens, reimplantar |

## 5. Atendimento de solicitações de dados

| Solicitação | Como atender |
|---|---|
| Proprietário quer backup/exportação | Pelo próprio sistema (`portabilidade`, HU35). O ZIP fica no armazenamento de arquivos (disco ou S3) por 7 dias e é apagado pela manutenção a cada hora; pedido parado há mais de 2 horas vira `FALHOU` e pode ser pedido de novo |
| Exclusão de escritório | Somente a pedido do proprietário; remover dados do tenant e registrar a operação |
| Titular de dados (cliente do escritório) pede informações | Encaminhar ao escritório (controlador dos dados) |
