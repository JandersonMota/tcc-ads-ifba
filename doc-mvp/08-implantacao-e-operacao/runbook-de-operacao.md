# Runbook de Operação

> **Escopo:** MVP (TCC) – ambiente de demonstração · **Status:** Rascunho v0.1 · **Atualizado em:** 17/12/2026

## 1. Operações básicas

| Operação | Comando (Docker Compose) |
|---|---|
| Subir tudo | `docker compose -f docker/docker-compose.yml --profile api up -d --build` |
| Parar | `docker compose -f docker/docker-compose.yml --profile api down` |
| Ver logs do backend | `docker compose -f docker/docker-compose.yml logs -f juridora-api` |
| Estado da aplicação | `GET /actuator/health` |
| Acessar o banco | `docker compose -f docker/docker-compose.yml exec juridora-postgres psql -U app_owner -d juridora` |

> O `docker-compose.yml` fica em `docker/`: sem perfil, sobe só o banco (`juridora-postgres`, PostgreSQL 18.7); com `--profile api`, também a API (`juridora-api`, imagem do `Dockerfile`). Os comandos de backup abaixo usam o mesmo `-f docker/docker-compose.yml`.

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

- Logs estruturados com `tenant_id`, `user_id` e identificador da requisição *(pendente; hoje são os logs padrão do Spring Boot)*; **sem** senhas, tokens ou documentos pessoais.
- Spring Boot Actuator: `health` e métricas básicas (exposição restrita). Só `/actuator/health` é público; `/actuator/info` e `/actuator/modulith` estão expostos, mas negados a todos pela segurança (HU11).
- Verificar periodicamente a `event_publication`: com `completion-mode: delete` (V31), a publicação entregue é apagada, então toda linha que fica é um evento pendente e indica falha em listener (auditoria, notificação, portabilidade). As pendentes são reentregues ao reiniciar.
- Tarefas agendadas: limpeza dos tokens revogados vencidos (1 h), das notificações lidas há mais de 90 dias (6 h) e manutenção da portabilidade (1 h).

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
