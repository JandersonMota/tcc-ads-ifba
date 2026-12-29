# Política de Segurança e Modelo de Ameaças

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 28/12/2026

## 1. Princípio

> Todo dado operacional pertence a um Escritório (Tenant), e toda operação sobre esse dado precisa passar simultaneamente por autorização e isolamento de tenant.

## 2. Controles

### 2.1 Autenticação
| Controle | MVP | Após o MVP |
|---|---|---|
| Login com e-mail e senha | ✓ | ✓ |
| Hash de senha forte (BCrypt; o prefixo do algoritmo no hash permite trocá-lo depois) | ✓ | ✓ |
| JWT assinado (RS256), com expiração de 15 minutos, contendo `tenant_id` ([ADR-014](../04-arquitetura-e-design-tecnico/adrs.md#adr-014)) | ✓ | ✓ |
| Bloqueio temporário após tentativas falhas: 5 falhas do mesmo e-mail em 15 minutos bloqueiam por 15 minutos (`429`), contando também e-mails inexistentes | ✓ | ✓ |
| Política de senha: de 8 caracteres a 72 bytes (limite do BCrypt), em `PoliticaSenha` | ✓ | ✓ |
| Recusar senhas comuns | — | ✓ |
| Renovação deslizante do token (`POST /api/autenticacao/renovar`), uso único, sessão de até 12 horas desde o login ([ADR-018](../04-arquitetura-e-design-tecnico/adrs.md#adr-018)) | ✓ | ✓ |
| Logout / invalidação de sessão: o `jti` do token encerrado fica em `token_revogado` até expirar, e o token é recusado em qualquer rota ([ADR-016](../04-arquitetura-e-design-tecnico/adrs.md#adr-016)) | ✓ | ✓ |
| Usuário desativado perde o acesso na hora: login negado e tokens já emitidos recusados na próxima requisição, inclusive se ele for reativado antes de os tokens expirarem (HU08) | ✓ | ✓ |
| Limite de requisições no cadastro (contra descoberta de e-mails) | — | ✓ |
| Resposta genérica no login: senha errada, e-mail inexistente e usuário desativado recebem o mesmo `401`, no mesmo tempo (BCrypt contra um hash fixo quando o e-mail não existe) | ✓ | ✓ |
| Troca de senha pelo usuário e recuperação por e-mail | — | ✓ |
| MFA/2FA | — | ✓ |
| SSO | — | ✓ |

**Risco aceito – descoberta de e-mails no cadastro (HU05).** O `POST /api/autenticacao/cadastro` responde `409` quando o e-mail já existe na plataforma, o que permite descobrir se um e-mail está cadastrado. O critério de aceitação 2 da HU05 exige esse erro, então o risco é aceito no MVP. O login (HU06) não tem o mesmo problema, porque nega o acesso sem dizer qual dado está errado. Mitigação após o MVP: limite de requisições por IP no cadastro.

### 2.2 Autorização
- Permissões no formato `RECURSO_ACAO`, agregadas por grupo, com exceções individuais (ver [Matriz de Permissões](matriz-de-permissoes.md)).
- Verificação **no backend** em toda operação (`@PreAuthorize`); a interface apenas esconde o que não é permitido.
- Operações exclusivas do proprietário (backup, exportação, nome do escritório) verificadas pelo atributo de proprietário, não por permissões funcionais.
- Quem configura grupos e permissões (`USUARIO_PERMISSOES_CONFIGURAR`) só dá ou tira o que tem e não altera as próprias permissões; o grupo Proprietário não é alterado por ninguém.
- Negar por padrão: endpoint sem regra explícita é bloqueado.
- Todo endpoint declara a sua regra com `@PreAuthorize`, inclusive os públicos e os do próprio usuário; um teste de arquitetura reprova o build quando falta a regra ou ela cita permissão fora do catálogo (HU11).
- Actuator restrito: só `/actuator/health` é público; os demais são negados a todos os usuários da API (HU11).

### 2.3 Isolamento entre escritórios
- `tenant_id` sempre do JWT; nunca de parâmetro, header ou corpo.
- Camada 1: Hibernate `@TenantId`. Camada 2: RLS (`ENABLE` + `FORCE`) no PostgreSQL.
- Aplicação conecta com usuário sem `SUPERUSER`/`BYPASSRLS`.
- Chaves estrangeiras com o `tenant_id` (V31): a verificação de chave estrangeira ignora o RLS, e só a chave composta impede ligar a linha de um escritório à de outro. O próprio `escritorio` tem RLS pela linha do tenant.
- Funções `SECURITY DEFINER` só onde não há tenant e com escopo mínimo: login (`credencial_por_email`) e limpezas agendadas.
- Recurso de outro escritório responde 404.
- Consumidores de eventos definem o tenant a partir do evento.

### 2.4 Proteção de dados
- HTTPS (TLS) em todos os ambientes fora do local.
- Segredos (banco, chave JWT) em variáveis de ambiente; nunca no repositório.
- Logs sem senhas, tokens ou documentos pessoais. A aplicação só registra IDs técnicos (solicitação, chave de armazenamento) e contagens, nunca dados de requisição; o mascaramento de CPF/CNPJ em logs fica para quando houver logs estruturados.
- Backup do banco com acesso restrito.
- Documentos enviados (HU33): extensão permitida e assinatura do conteúdo conferidas, até 25 MB, nome do arquivo nunca usado como caminho (chave `<tenant>/<uuid>`), download sempre como anexo, SHA-256 guardado.
- Exportações em CSV protegidas contra injeção de fórmula (apóstrofo antes de `=`, `+`, `-`, `@`, tabulação e retorno de carro; números, inclusive negativos, ficam como estão).
- Somente dados fictícios em desenvolvimento, testes e demonstração.

### 2.5 Desenvolvimento seguro
- Validação de entrada com Bean Validation; consultas parametrizadas (JPA).
- Cabeçalhos padrão do Spring Security (`X-Content-Type-Options`, `X-Frame-Options`, `Cache-Control`; HSTS só sob HTTPS). CSP e CORS explícitos ainda não estão configurados: localmente o frontend usa proxy, então o navegador não faz requisição de outra origem. Definir antes da implantação.
- Dependências monitoradas pelo Dependabot.
- Testes de isolamento e autorização obrigatórios (ver [Plano de Testes](../06-qualidade-e-testes/plano-de-testes.md)).

## 3. Modelo de ameaças (STRIDE)

| Ameaça | Exemplo no sistema | Mitigação |
|---|---|---|
| **S**poofing (falsificação de identidade) | Roubo de senha; token forjado | Hash forte; bloqueio por tentativas; JWT assinado com expiração; MFA (futuro) |
| **T**ampering (adulteração) | Alterar `tenant_id` no corpo/header/token | Tenant só do JWT validado; RLS `WITH CHECK` |
| **R**epudiation (repúdio) | Usuário nega ter alterado um processo | `registro_auditoria` imutável com usuário, data/hora e antes/depois |
| **I**nformation disclosure (vazamento) | Acesso a processo de outro escritório; consulta nativa sem filtro; descobrir pelo `409` do cadastro se um e-mail está cadastrado | Duas camadas de isolamento; 404 para recursos de outro tenant; logs sem dados sensíveis; no cadastro, risco aceito no MVP e limite de requisições depois (§2.1) |
| **D**enial of service (negação de serviço) | Força bruta no login; consultas sem paginação | Limite de tentativas; paginação obrigatória; tamanho máximo de requisição |
| **E**levation of privilege (elevação de privilégio) | Usuário com todas as permissões tentando operações de proprietário; usuário editando as próprias permissões ou dando a outro o que não tem | Operações do proprietário verificadas separadamente; quem configura permissões não altera as próprias (`422`) e só dá ou tira o que tem (`403`) |

## 4. Mapeamento OWASP Top 10 (2021)

| Categoria | Tratamento |
|---|---|
| A01 Quebra de controle de acesso | Permissões + isolamento em duas camadas + testes |
| A02 Falhas criptográficas | TLS; hash de senha; segredos fora do código |
| A03 Injeção | JPA parametrizado; validação de entrada |
| A04 Design inseguro | Modelo de ameaças; ADRs; princípio central |
| A05 Configuração incorreta | Perfis; `ddl-auto=validate`; Actuator restrito; cabeçalhos padrão. Swagger UI/OpenAPI desligados por padrão, ligados só no perfil `local` e nos testes |
| A06 Componentes vulneráveis | Dependabot |
| A07 Falhas de identificação e autenticação | Bloqueio por tentativas; política de senha; expiração do JWT |
| A08 Falhas de integridade | CI com testes; imagens versionadas |
| A09 Falhas de log e monitoramento | Auditoria; logs estruturados (pendentes) |
| A10 SSRF | Sem chamadas a URLs informadas pelo usuário no MVP |

## 5. Resposta a incidentes
Ver [Runbook de Operação](../08-implantacao-e-operacao/runbook-de-operacao.md#4-procedimentos-de-incidente) e [Conformidade LGPD](conformidade-lgpd.md#6-incidentes-de-segurança).
