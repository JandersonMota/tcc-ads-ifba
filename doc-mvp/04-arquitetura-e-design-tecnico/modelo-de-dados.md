# Modelo de Dados

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 (modelo lógico, a refinar na implementação) · **Atualizado em:** 28/11/2026

## 1. Regras gerais

- Banco **PostgreSQL**; schema criado somente por **Flyway**.
- Chaves primárias `UUID`.
- Toda tabela de negócio tem `tenant_id UUID NOT NULL REFERENCES escritorio(id)`, índice iniciando por `tenant_id` e **RLS** (`ENABLE` + `FORCE`).
- Chaves únicas de negócio incluem `tenant_id` (ex.: `UNIQUE (tenant_id, numero_cnj)`).
- **Sem FK entre tabelas de módulos diferentes** (exceto `escritorio`); referência apenas pelo ID.
- Valores monetários em `NUMERIC(15,2)`; datas/horas em `TIMESTAMPTZ`.
- Colunas de controle: `created_at`, `updated_at`, `created_by`.

## 2. Diagrama entidade-relacionamento (por módulo)

```
[escritorio]
 escritorio ─────────────────────────────────────────── (referenciado por todas as tabelas)

[identidade / autorizacao]
 usuario >──── grupo ──< grupo_permissao
    │
    └──< permissao_individual

[cliente]                      [processo]
 cliente                        processo ──< processo_cliente (cliente_id)
                                    │──< processo_advogado (usuario_id)
                                    │──< parte
                                    │──< movimentacao
                                    │──< prazo           (a classificar)
                                    └──< audiencia       (a classificar)

[atividade]                                       [financeiro]
 atividade (cliente_id, processo_id, usuario_id)  honorario (cliente_id, processo_id)
    │──< atividade_comentario (desejável)         conta_receber ──< pagamento
    └──< atividade_historico  (desejável)         conta_pagar   ──< pagamento
 equipe ──< equipe_membro     (desejável)         receita / despesa
                                                  categoria, centro_custo (desejáveis)

[auditoria]           [notificacao]        [documento]       [Spring Modulith]
 registro_auditoria    notificacao (des.)   documento (des.)  event_publication
```

`──<` = um para muitos. IDs de outros módulos (ex.: `cliente_id` em `processo_cliente`) não têm FK.

> Nomes técnicos permanecem em inglês: a coluna de isolamento `tenant_id`, as colunas de controle (`created_at`, `updated_at`, `created_by`) e a tabela `event_publication`, gerenciada pelo Spring Modulith.

## 3. Tabelas

### escritorio
| Coluna | Tipo | Observação |
|---|---|---|
| id | UUID PK | |
| nome | VARCHAR(200) | |
| plano | VARCHAR(20) | `FREE` no MVP |
| ativo | BOOLEAN | |
| created_at | TIMESTAMPTZ | |

`escritorio` não tem RLS por `tenant_id`; o acesso fica restrito aos módulos `escritorio` e `identidade`.

### usuario
| Coluna | Tipo | Observação |
|---|---|---|
| id | UUID PK | |
| tenant_id | UUID | |
| grupo_id | UUID | grupo do usuário |
| nome | VARCHAR(200) | |
| email | VARCHAR(254) | único na plataforma (login) |
| senha_hash | VARCHAR(255) | BCrypt/Argon2 |
| proprietario | BOOLEAN | único `true` por tenant (`ux_usuario_proprietario`, índice parcial) |
| ativo | BOOLEAN | desativado não autentica (RN08) |
| sessoes_validas_desde | TIMESTAMPTZ | nulo; tokens com `iat` anterior são recusados (HU08) |

`email` tem `UNIQUE (email)` (`uk_usuario_email`) e `CHECK (email = lower(email))`; `grupo_id` não tem FK (`grupo` é do módulo `autorizacao`). Migração `V3__criar_usuario.sql`.

`sessoes_validas_desde` é marcada ao desativar o usuário, truncada em segundos (a precisão do `iat`). Assim, reativar o usuário não devolve a validade dos tokens emitidos antes da desativação. Migração `V7__adicionar_sessoes_validas_desde_usuario.sql`.

> O login acontece antes de existir tenant no contexto. A busca por e-mail é a única exceção ao RLS: a função `credencial_por_email(email)` (`SECURITY DEFINER`, dona `app_owner`) devolve só `id`, `tenant_id`, `senha_hash` e `ativo`, com a política `leitura_credencial_login` (`FOR SELECT TO app_owner`). Migração `V5__criar_funcao_credencial_login.sql` ([ADR-015](adrs.md#adr-015)).

### token_revogado
| Coluna | Tipo | Observação |
|---|---|---|
| jti | UUID | PK; claim `jti` do token encerrado no logout |
| tenant_id | UUID | `DEFAULT` do tenant da transação; RLS valida |
| usuario_id | UUID | sem FK |
| expira_em | TIMESTAMPTZ | `exp` do token; índice para a limpeza |
| created_at | TIMESTAMPTZ | `DEFAULT now()` |

Registro técnico de vida curta (HU07): dura até o token expirar. A limpeza, sem tenant, é feita pela função `remover_tokens_revogados_vencidos()` (`SECURITY DEFINER`, dona `app_owner`), que só apaga registros com `expira_em` mais de 5 minutos no passado. Migração `V6__criar_token_revogado.sql` ([ADR-016](adrs.md#adr-016)).

### grupo / grupo_permissao / permissao_individual
| Tabela | Colunas principais |
|---|---|
| grupo | id, tenant_id, nome, padrao (BOOLEAN) |
| grupo_permissao | tenant_id, grupo_id, permissao (VARCHAR) — PK (grupo_id, permissao) |
| permissao_individual | tenant_id, usuario_id, permissao, tipo (`CONCEDIDA`/`REVOGADA`) *(desejável, migração futura)* |

`grupo` tem o índice único `ux_grupo_tenant_nome` em `(tenant_id, lower(nome))`: o nome não se repete no escritório, sem diferenciar maiúsculas (migração `V8__nome_grupo_unico_sem_caixa.sql`, HU09, que substituiu o `UNIQUE (tenant_id, nome)` da V4). O campo `padrao = true` marca os grupos criados no cadastro; eles podem ser renomeados e excluídos como os personalizados, menos o Proprietário. Um grupo só é excluído sem usuários (RN07), conferidos pela identidade por meio da porta `MembrosDoGrupo`. Em `grupo_permissao`, `tenant_id` tem `DEFAULT NULLIF(current_setting('app.tenant_id', true), '')::uuid`, porque o Hibernate não aplica `@TenantId` em tabelas de coleção; o RLS (`WITH CHECK`) continua validando. Migração `V4__criar_grupo.sql`.

### cliente
| Coluna | Tipo | Observação |
|---|---|---|
| id, tenant_id | UUID | |
| tipo | VARCHAR(2) | `PF` / `PJ` |
| nome | VARCHAR(200) | nome ou razão social |
| documento | VARCHAR(14) | CPF (11 dígitos) ou CNPJ (14, alfanumérico) sem máscara; `UNIQUE (tenant_id, documento)` (`uk_cliente_documento`) |
| nacionalidade | VARCHAR(60) | opcional, só PF |
| estado_civil | VARCHAR(20) | opcional, só PF: `SOLTEIRO`, `CASADO`, `SEPARADO`, `DIVORCIADO`, `VIUVO`, `UNIAO_ESTAVEL` |
| profissao | VARCHAR(100) | opcional, só PF |
| email | VARCHAR(254) | opcional, em minúsculas |
| telefones | VARCHAR(13)[] | até 5, só dígitos (10 a 13); o primeiro é o principal; vazio por padrão |
| endereco_cep, endereco_logradouro, endereco_numero, endereco_complemento, endereco_bairro, endereco_cidade, endereco_uf | VARCHAR | opcionais; CEP com 8 dígitos e UF com 2 letras |
| ativo | BOOLEAN | `false` = desativado: fora da lista padrão, mas ainda conta no limite do plano (RN09) |

Endereço em colunas, e não em JSONB, para filtrar por cidade e UF sem mudar o modelo. Telefones em array na própria tabela: são atributos do cliente, sem identidade própria, e ficam sob a mesma RLS. `CHECK` do tipo, do formato do documento por tipo, do estado civil, da qualificação só em PF, do e-mail em minúsculas, dos telefones, do CEP e da UF; índice `(tenant_id, ativo, lower(nome))` para a lista e a busca. Migração `V10__criar_cliente.sql` (HU13).

### processo
| Coluna | Tipo | Observação |
|---|---|---|
| id, tenant_id | UUID | |
| numero_cnj | VARCHAR(20) | só os 20 dígitos do número CNJ (RN11); `UNIQUE (tenant_id, numero_cnj)` (`uk_processo_numero_cnj`) |
| tribunal | VARCHAR(10) | sigla derivada do `J.TR` do número (`TJBA`, `TRT5`, `TRF1`, `TRE-SP`...), gravada para filtrar e ordenar |
| comarca | VARCHAR(100) | opcional |
| vara | VARCHAR(150) | opcional (vara ou órgão julgador) |
| classe | VARCHAR(150) | opcional (texto livre; a TPU do CNJ fica para depois) |
| assunto | VARCHAR(200) | opcional (idem) |
| valor_causa | NUMERIC(15, 2) | opcional, não negativo |
| data_distribuicao | DATE | opcional; não fica no futuro nem antes do ano do número |
| status | VARCHAR(10) | `ATIVO`, `SUSPENSO`, `DESATIVADO`; todos contam no limite do plano (RN09) |

O dígito verificador e o tribunal são conferidos pela aplicação (`NumeroCnj`); o banco confere os 20 dígitos, o status e o valor não negativo. Índice `(tenant_id, status, created_at DESC)` para a lista. Migração `V11__criar_processo.sql` (HU14).

### relacionadas ao processo
| Tabela | Colunas principais |
|---|---|
| processo_cliente | tenant_id, processo_id, cliente_id (PK `(processo_id, cliente_id)`) |
| processo_advogado | tenant_id, processo_id, usuario_id (PK `(processo_id, usuario_id)`) |
| parte | id, tenant_id, processo_id, nome, tipo_pessoa (`PF`/`PJ`), documento (opcional, único no processo), polo (`ATIVO`/`PASSIVO`/`TERCEIRO`) |
| movimentacao | id, tenant_id, processo_id, data, descricao (até 2.000), origem (`MANUAL`); quem registrou e quando em `created_by` e `created_at` |
| prazo | id, tenant_id, processo_id, responsavel_id, data_inicio, data_fim, prioridade, status |
| audiencia | id, tenant_id, processo_id, tipo, data_hora, local, responsavel_id, observacoes |

Envolvidos (HU15, `V12__criar_envolvidos_processo.sql`): as três primeiras tabelas saem com o processo (`ON DELETE CASCADE`) e têm RLS. `processo_cliente` e `processo_advogado` são coleções de IDs (`@ElementCollection`), com `tenant_id` preenchido pelo `DEFAULT` da transação, como `grupo_permissao`; índices `(tenant_id, cliente_id)` (RN13 e HU17) e `(tenant_id, usuario_id)`. `cliente_id` e `usuario_id` não têm chave estrangeira (outros módulos): o cliente vinculado não pode ser excluído (RN13), e o usuário só é desativado. Em `parte`, `uk_parte_documento (processo_id, documento)` e `CHECK` do CPF (11 dígitos) ou CNPJ (14, alfanumérico) conforme o tipo.

Movimentações (HU16, `V13__criar_movimentacao.sql`): `movimentacao` é um agregado próprio do módulo `processo`, ligado pelo `processo_id` com chave estrangeira (mesmo módulo), e sai com o processo (`ON DELETE CASCADE`). `CHECK` da descrição não vazia e da origem `MANUAL` (RN14); índice `(tenant_id, processo_id, data DESC, created_at DESC, id DESC)` na ordem da linha do tempo; RLS.

### atividade
| Coluna | Tipo | Observação |
|---|---|---|
| id, tenant_id | UUID | |
| titulo, descricao, tipo | VARCHAR(200), VARCHAR(5000), VARCHAR(60) | só o título é obrigatório; tipo em texto livre |
| status | VARCHAR(20) | A_FAZER, EM_ANDAMENTO, CONCLUIDA, REFAZER, BLOQUEADA, CANCELADA |
| status_anterior | VARCHAR(20) | status antes do bloqueio; preenchido só quando status = BLOQUEADA (RN15) |
| prioridade | VARCHAR(10) | ALTA, MEDIA, BAIXA |
| responsavel_id | UUID | quem criou, até a delegação (HU19); quem criou fica em `created_by` |
| cliente_id, processo_id | UUID | opcionais e independentes; sem FK (outros módulos); a exclusão do cliente ou do processo os anula |
| prazo | DATE | opcional |

`V14__criar_atividade.sql` (HU18): `CHECK` do título não vazio, do status, da prioridade e do status anterior (só em `BLOQUEADA`, vindo de `A_FAZER`, `EM_ANDAMENTO` ou `REFAZER`, RN15); índices `(tenant_id, created_at DESC)`, `(tenant_id, cliente_id)` e `(tenant_id, processo_id)`; RLS. `equipe_id` (equipes, desejável) entra quando as equipes existirem. `V15__indice_atividade_responsavel.sql` (HU21): índice `(tenant_id, responsavel_id, status, prazo)` para "minhas atividades".

### financeiro (tabelas)
| Tabela | Colunas principais |
|---|---|
| honorario | id, tenant_id, cliente_id, processo_id, tipo (`FIXO`/`PARCELADO`/`POR_ETAPA`), valor, descricao |
| conta_receber | id, tenant_id, cliente_id, honorario_id, descricao, valor, vencimento, status |
| conta_pagar | id, tenant_id, fornecedor, descricao, valor, vencimento, status |
| pagamento | id, tenant_id, tipo (`RECEBIMENTO`/`PAGAMENTO`), conta_id, data, valor, forma (PIX, boleto, cartão, dinheiro, transferência) |
| receita | id, tenant_id, descricao, valor, data, pagamento_id (opcional) |
| despesa | id, tenant_id, descricao, valor, data, pagamento_id (opcional) |

### registro_auditoria
| Coluna | Tipo |
|---|---|
| id | UUID (`uuidv7()`) |
| tenant_id | UUID (DEFAULT do tenant da transação) |
| usuario_id | UUID (nulo só no cadastro público do escritório) |
| acao | VARCHAR(30) (fato: `GRUPO_RENOMEADO`, `USUARIO_DESATIVADO`...) |
| entidade / entidade_id | VARCHAR(60) (`ESCRITORIO`, `USUARIO`, `GRUPO`, `CLIENTE`, `PROCESSO`) / UUID |
| ocorrido_em | TIMESTAMPTZ |
| dados_alterados | JSONB (`{"antes": {...}, "depois": {...}}`) |

Somente `INSERT` (HU12, `V9`): o usuário da aplicação não tem `UPDATE`, `DELETE` nem `TRUNCATE`, e gatilhos recusam essas operações de qualquer papel. Chave única `(tenant_id, acao, entidade_id, ocorrido_em)` para o mesmo evento reentregue não duplicar.

## 4. Ordem prevista das migrações

```
V1__criar_event_publication.sql    (tabela técnica do Spring Modulith)   ✅ implementada
V2__criar_escritorio.sql                                                 ✅ implementada (HU03)
V3__criar_usuario.sql              (módulo identidade)                  ✅ implementada (HU05)
V4__criar_grupo.sql                (grupo, grupo_permissao – autorizacao) ✅ implementada (HU05)
V5__criar_funcao_credencial_login.sql (função de login – identidade)  ✅ implementada (HU06)
V6__criar_token_revogado.sql       (logout – identidade)                 ✅ implementada (HU07)
V7__adicionar_sessoes_validas_desde_usuario.sql (gestão de usuários)    ✅ implementada (HU08)
V8__nome_grupo_unico_sem_caixa.sql (nome de grupo único sem caixa)        ✅ implementada (HU09)
V9__criar_registro_auditoria.sql   (auditoria, somente inserção)          ✅ implementada (HU12)
V10__criar_cliente.sql             (cliente PF/PJ)                          ✅ implementada (HU13)
V11__criar_processo.sql            (processo)                               ✅ implementada (HU14)
V12__criar_envolvidos_processo.sql (envolvidos do processo)                 ✅ implementada (HU15)
V13__criar_movimentacao.sql        (movimentações do processo)              ✅ implementada (HU16)
V14__criar_atividade.sql           (atividades)                              ✅ implementada (HU18)
V15__indice_atividade_responsavel.sql (minhas atividades)                 ✅ implementada (HU21)
V16__criar_financeiro.sql
```

O processo foi dividido por história: a `V11` cria só o processo, e os envolvidos (HU15) e as movimentações (HU16) vêm em migrações próprias, para cada branch caber em uma história (Fluxo de Trabalho Git).

A auditoria foi antecipada (era a `V13`), porque a HU12 veio antes dos módulos jurídicos.

A `event_publication` veio primeiro porque o Spring Modulith a exige para a aplicação subir (`ddl-auto: validate`). A ordem prevista das demais segue a dependência entre as tabelas. Migrações aplicadas não são renumeradas.

Os testes de isolamento usam uma tabela própria, `registro_isolamento`, criada por `src/test/resources/db/migration-teste/V9999__criar_registro_isolamento.sql`. Ela segue o mesmo modelo de toda tabela de negócio (`tenant_id`, índice, colunas de controle e RLS) e não existe fora dos testes.
