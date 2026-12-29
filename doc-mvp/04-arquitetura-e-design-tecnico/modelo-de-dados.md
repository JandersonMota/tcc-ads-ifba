# Modelo de Dados

> **Escopo:** MVP (TCC) · **Status:** v1.0 (alinhado às migrações V1 a V31) · **Atualizado em:** 28/12/2026

## 1. Regras gerais

- Banco **PostgreSQL**; schema criado somente por **Flyway**.
- Chaves primárias `UUID`.
- Toda tabela de negócio tem `tenant_id UUID NOT NULL REFERENCES escritorio(id)`, índice iniciando por `tenant_id` e **RLS** (`ENABLE` + `FORCE`).
- Chaves únicas de negócio incluem `tenant_id` (ex.: `UNIQUE (tenant_id, numero_cnj)`).
- **Sem FK entre tabelas de módulos diferentes** (exceto `escritorio`); referência apenas pelo ID.
- FK entre tabelas do mesmo módulo inclui o tenant: `FOREIGN KEY (tenant_id, x_id) REFERENCES pai (tenant_id, id)`, com `UNIQUE (tenant_id, id)` no pai (V31). A verificação de FK ignora o RLS; só a chave composta impede que a linha de um escritório aponte para a de outro.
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
                                    │──< prazo           (desejável, HU27)
                                    └──< audiencia       (desejável, HU27)

[atividade]                                       [financeiro]
 atividade (cliente_id, processo_id, usuario_id)  honorario (cliente_id, processo_id, contrato_id)
    └──< atividade_comentario (desejável, HU29)   conta_receber ──< pagamento
         (histórico: registro_auditoria, HU29)    conta_pagar   ──< pagamento
 equipe ──< equipe_membro     (desejável, HU28)   receita / despesa
                                                  categoria, centro_custo (HU31; contas,
                                                  receitas e despesas apontam para elas)
                                                  parcelamento ──< conta_receber / conta_pagar
                                                  (HU31; cada parcela é uma conta)
                                                  contrato (cliente_id, processo_id) ──< honorario
                                                  (HU31; honorários somam até o valor)

[auditoria]           [notificacao]        [documento]       [portabilidade]                  [Spring Modulith]
 registro_auditoria    notificacao (HU34)   documento (HU33)  solicitacao_portabilidade (HU35) event_publication
```

`──<` = um para muitos. IDs de outros módulos (ex.: `cliente_id` em `processo_cliente`) não têm FK.

> Nomes técnicos permanecem em inglês: a coluna de isolamento `tenant_id`, as colunas de controle (`created_at`, `updated_at`, `created_by`) e as tabelas `event_publication` e `event_publication_archive`, do Spring Modulith (a de arquivo fica vazia, porque as publicações entregues são apagadas).

## 3. Tabelas

### escritorio
| Coluna | Tipo | Observação |
|---|---|---|
| id | UUID PK | |
| nome | VARCHAR(200) | |
| plano | VARCHAR(20) | `FREE` no MVP |
| ativo | BOOLEAN | |
| created_at | TIMESTAMPTZ | |

`escritorio` não tem `tenant_id` (é o próprio tenant), mas tem RLS por `id = app.tenant_id` desde a V31: cada escritório só vê e altera a própria linha; o cadastro público define o tenant do escritório novo antes do `INSERT`, e a aplicação (`app_user`) não exclui escritório. O acesso fica restrito aos módulos `escritorio` e `identidade`.

### usuario
| Coluna | Tipo | Observação |
|---|---|---|
| id | UUID PK | |
| tenant_id | UUID | |
| grupo_id | UUID | grupo do usuário |
| nome | VARCHAR(200) | |
| email | VARCHAR(254) | único na plataforma (login) |
| senha_hash | VARCHAR(255) | BCrypt (com o prefixo `{bcrypt}`) |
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
| permissao_individual | id, tenant_id, usuario_id, permissao, tipo (`CONCEDIDA`/`REVOGADA`) — único `(tenant_id, usuario_id, permissao)` (HU30) |

`grupo` tem o índice único `ux_grupo_tenant_nome` em `(tenant_id, lower(nome))`: o nome não se repete no escritório, sem diferenciar maiúsculas (migração `V8__nome_grupo_unico_sem_caixa.sql`, HU09, que substituiu o `UNIQUE (tenant_id, nome)` da V4). O campo `padrao = true` marca os grupos criados no cadastro; eles podem ser renomeados e excluídos como os personalizados, menos o Proprietário. Um grupo só é excluído sem usuários (RN07), conferidos pela identidade por meio da porta `MembrosDoGrupo`. Em `grupo_permissao`, `tenant_id` tem `DEFAULT NULLIF(current_setting('app.tenant_id', true), '')::uuid`, porque o Hibernate não aplica `@TenantId` em tabelas de coleção; o RLS (`WITH CHECK`) continua validando. Migração `V4__criar_grupo.sql`.

`permissao_individual` (HU30, `V22__criar_permissao_individual.sql`): exceções por usuário em relação ao grupo (RN06), com RLS e `CHECK` do tipo. `usuario_id` sem chave estrangeira (usuário da identidade, nunca excluído). A restrição única `uk_permissao_individual` começa por `tenant_id` e atende à busca das exceções do usuário. As exceções são guardadas mesmo quando redundantes com o grupo; as efetivas são calculadas no login, não gravadas.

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
| prazo | id, tenant_id, processo_id, descricao (até 500), responsavel_id, data_inicio (opcional), data_fim, prioridade (`BAIXA`/`MEDIA`/`ALTA`), status (`PENDENTE`/`CUMPRIDO`/`CANCELADO`) |
| audiencia | id, tenant_id, processo_id, tipo, data_hora (`TIMESTAMPTZ`), local (até 300, opcional), responsavel_id, observacoes (até 2.000, opcional), status (`AGENDADA`/`REALIZADA`/`CANCELADA`) |

Prazos e audiências (HU27, `V19__criar_prazo_audiencia.sql`): entidades do agregado processo (como `parte`), ligadas pelo `processo_id` com chave estrangeira e `ON DELETE CASCADE`. `responsavel_id` sem chave estrangeira (usuário de outro módulo). "Vencido" não é gravado: é o prazo pendente com `data_fim` antes de hoje. `CHECK` da descrição não vazia, de `data_inicio <= data_fim`, da prioridade, dos tipos e dos status; índices `(tenant_id, processo_id, data_fim)`, `(tenant_id, status, data_fim)`, `(tenant_id, processo_id, data_hora)` e `(tenant_id, status, data_hora)` (lista do processo e dashboard); RLS.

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
| responsavel_id | UUID | quem criou, até a delegação (HU19); quem criou fica em `created_by`; nulo só enquanto a atividade está na fila de uma equipe (HU28) |
| equipe_id | UUID | equipe a que foi delegada (HU28); FK para `equipe` (mesmo módulo), sem cascata |
| cliente_id, processo_id | UUID | opcionais e independentes; sem FK (outros módulos); a exclusão do cliente ou do processo os anula |
| prazo | DATE | opcional |

`V14__criar_atividade.sql` (HU18): `CHECK` do título não vazio, do status, da prioridade e do status anterior (só em `BLOQUEADA`, vindo de `A_FAZER`, `EM_ANDAMENTO` ou `REFAZER`, RN15); índices `(tenant_id, created_at DESC)`, `(tenant_id, cliente_id)` e `(tenant_id, processo_id)`; RLS. `V15__indice_atividade_responsavel.sql` (HU21): índice `(tenant_id, responsavel_id, status, prazo)` para "minhas atividades".

### equipe e equipe_membro (HU28)
| Tabela | Colunas principais |
|---|---|
| equipe | id, tenant_id, nome (até 100, único no escritório sem diferenciar maiúsculas, `ux_equipe_tenant_nome`), descricao (até 500, opcional) |
| equipe_membro | tenant_id (`DEFAULT` da transação, como `grupo_permissao`), equipe_id (FK, `ON DELETE CASCADE`), usuario_id (sem FK, usuário da identidade); PK `(equipe_id, usuario_id)` |

`V20__criar_equipe.sql` (HU28): as duas tabelas com RLS, índice `(tenant_id, usuario_id)` em `equipe_membro` ("minhas equipes"); em `atividade`, a coluna `equipe_id`, `responsavel_id` passa a aceitar nulo, `CHECK ck_atividade_responsavel_ou_equipe` (sempre responsável ou equipe) e índice `(tenant_id, equipe_id)`. A aplicação tira a equipe das atividades já assumidas antes de excluí-la e recusa a exclusão com atividade na fila.

### atividade_comentario (HU29)
| Coluna | Tipo | Observação |
|---|---|---|
| id, tenant_id | UUID | |
| atividade_id | UUID | FK para `atividade`, `ON DELETE CASCADE` |
| texto | VARCHAR(5000) | obrigatório; imutável |
| created_at, created_by | TIMESTAMPTZ, UUID | quando e quem comentou (o autor) |

`V21__criar_comentario_atividade.sql` (HU29): `CHECK` do texto não vazio, índice `(tenant_id, atividade_id, created_at, id)` na ordem da lista, RLS. O comentário é agregado próprio, ligado à atividade pelo ID (como a movimentação ao processo). O histórico da atividade (RF23) não tem tabela própria: vem do `registro_auditoria` (entidade `ATIVIDADE`), sem duplicar dados (decisão do autor em 02/12/2026).

### financeiro (tabelas)
| Tabela | Colunas principais |
|---|---|
| honorario | id, tenant_id, cliente_id (obrigatório), processo_id (obrigatório), tipo (`FIXO`/`PARCELADO`/`POR_ETAPA`), valor `NUMERIC(15,2)` (total, > 0), descricao `VARCHAR(500)` — **implementada (HU22)** |
| conta_receber | id, tenant_id, cliente_id (obrigatório), honorario_id (opcional, FK `honorario`), descricao `VARCHAR(500)`, valor `NUMERIC(15,2)` (> 0), vencimento `DATE`, status (`ABERTA`/`PAGA`/`CANCELADA`) — **implementada (HU23)** |
| conta_pagar | id, tenant_id, fornecedor `VARCHAR(200)`, descricao `VARCHAR(500)`, valor `NUMERIC(15,2)` (> 0), vencimento `DATE`, status (`ABERTA`/`PAGA`/`CANCELADA`) — **implementada (HU23)** |
| pagamento | id, tenant_id, conta_receber_id ou conta_pagar_id (exatamente um, FK), data `DATE`, valor `NUMERIC(15,2)` (> 0), forma (`PIX`/`BOLETO`/`CARTAO`/`DINHEIRO`/`TRANSFERENCIA`) — **implementada (HU24)** |
| receita | id, tenant_id, descricao, valor, data, pagamento_id (opcional, único, FK `ON DELETE CASCADE`) — **implementada (HU24 as geradas por pagamento; HU25 as avulsas, com `pagamento_id` nulo)** |
| despesa | id, tenant_id, descricao, valor, data, pagamento_id (opcional, único, FK `ON DELETE CASCADE`) — **implementada (HU24 as geradas por pagamento; HU25 as avulsas, com `pagamento_id` nulo)** |
| categoria | id, tenant_id, nome `VARCHAR(100)`, tipo (`RECEITA`/`DESPESA`, não muda) — **implementada (HU31)** |
| centro_custo | id, tenant_id, nome `VARCHAR(100)` — **implementada (HU31)** |
| parcelamento | id, tenant_id, tipo (`RECEBER`/`PAGAR`), descricao `VARCHAR(490)`, valor_total `NUMERIC(15,2)` (> 0), quantidade `SMALLINT` (2 a 120), primeiro_vencimento `DATE` — **implementada (HU31)**; `conta_receber` e `conta_pagar` ganham `parcelamento_id` (FK) e `parcela` (número) |
| contrato | id, tenant_id, cliente_id (obrigatório), processo_id (opcional), objeto `VARCHAR(500)`, valor `NUMERIC(15,2)` (> 0), inicio `DATE`, fim `DATE` (opcional, não antes do início), status (`VIGENTE`/`ENCERRADO`/`CANCELADO`) — **implementada (HU31)**; `honorario` ganha `contrato_id` (FK, opcional) |

`V16__criar_honorario.sql` (HU22): cliente e processo obrigatórios, sem chave estrangeira (outros módulos); `CHECK` do tipo, do valor maior que zero e da descrição não vazia; índices `(tenant_id, created_at DESC)`, `(tenant_id, cliente_id)` e `(tenant_id, processo_id)`; RLS. Quem registrou e quando vêm de `created_by`/`created_at`. Cliente e processo com honorário não são excluídos (portas `VinculosFinanceirosDoCliente` e `VinculosFinanceirosDoProcesso`, implementadas pelo `financeiro`). As demais tabelas do financeiro vieram nas migrações seguintes, uma por história.

`V17__criar_contas.sql` (HU23): `conta_receber` e `conta_pagar` em tabelas distintas (a superclasse `Conta` é `@MappedSuperclass`). O cliente fica sem chave estrangeira (outro módulo); o honorário, do próprio módulo, tem chave estrangeira sem cascata. `CHECK` do status, do valor maior que zero e dos textos não vazios; índices `(tenant_id, vencimento, status)` nas duas, e `(tenant_id, cliente_id)` e `(tenant_id, honorario_id)` nas contas a receber; RLS nas duas. Só `ABERTA`, `PAGA` e `CANCELADA` são gravados: `ATRASADA` é calculada na leitura (aberta com vencimento antes de hoje, RN18), sem rotina noturna. Cliente com conta a receber não é excluído (`VinculosFinanceirosDoCliente.possuiContasAReceber`).

`V18__criar_pagamentos.sql` (HU24): `pagamento` aponta para a conta a receber ou para a conta a pagar (`CHECK num_nonnulls(...) = 1`, chaves estrangeiras), sem coluna `tipo` (vem da coluna preenchida); é parte do agregado da conta (`@OneToMany` em cada subclasse). `receita` e `despesa` com `pagamento_id` único e `ON DELETE CASCADE`: o estorno tira o lançamento junto. `CHECK` do valor, da forma e da descrição; índices por conta e por data; RLS nas três.

`V23__criar_categoria_centro_custo.sql` (HU31): `categoria` com nome único por tipo sem diferenciar maiúsculas (`ux_categoria_tenant_tipo_nome`) e `centro_custo` com nome único (`ux_centro_custo_tenant_nome`), `CHECK` do nome não vazio e do tipo, RLS nas duas. `conta_receber`, `conta_pagar`, `receita` e `despesa` ganham `categoria_id` e `centro_custo_id` opcionais, com chave estrangeira sem cascata (mesmo módulo: a aplicação recusa excluir o que está em uso) e índices `(tenant_id, categoria_id)` e `(tenant_id, centro_custo_id)` em cada uma (filtros, conferência de uso e relatórios da HU32). A receita ou despesa gerada por pagamento recebe a classificação da conta e a acompanha quando ela muda.

`V24__criar_parcelamento.sql` (HU31, parcelas): `parcelamento` guarda o que foi informado ao parcelar (`CHECK` do tipo, da descrição não vazia, do valor maior que zero e da quantidade de 2 a 120; índice `(tenant_id, tipo)`; RLS). Cada parcela é uma linha de `conta_receber` ou `conta_pagar` com `parcelamento_id` (chave estrangeira sem cascata: a aplicação exclui as parcelas antes do parcelamento) e `parcela`, os dois juntos ou nenhum (`CHECK`), com o número único no parcelamento (`ux_conta_receber_parcela`, `ux_conta_pagar_parcela`, índices parciais que também atendem ao filtro e à busca das parcelas).

`V25__criar_contrato.sql` (HU31, contratos): `contrato` com cliente e processo sem chave estrangeira (outros módulos; cliente e processo com contrato não são excluídos, `possuiContratos` nas portas `VinculosFinanceirosDo*`), `CHECK` do objeto não vazio, do valor maior que zero, da vigência (`fim` nulo ou não antes do `inicio`) e do status; índices `(tenant_id, inicio DESC)`, `(tenant_id, cliente_id)`, `(tenant_id, processo_id)` e `(tenant_id, status, fim)`; RLS. Só `VIGENTE`, `ENCERRADO` e `CANCELADO` são gravados: "vencido" (vigente com o fim antes de hoje) é calculado na leitura. `honorario.contrato_id` tem chave estrangeira sem cascata (contrato com honorários não sai) e índice `(tenant_id, contrato_id)`, que atende à soma dos honorários do contrato.

### documento (HU33)
| Coluna | Tipo | Observação |
|---|---|---|
| id, tenant_id | UUID | |
| vinculo | VARCHAR(20) | dono: `CLIENTE`, `PROCESSO`, `ATIVIDADE` ou `CONTRATO` |
| vinculo_id | UUID | ID do dono, sem FK (outros módulos) |
| nome_arquivo | VARCHAR(255) | nome limpo (sem caminho nem controles) |
| tipo_conteudo | VARCHAR(100) | definido pela extensão, nunca pelo navegador |
| tamanho | BIGINT | bytes, > 0 (até 25 MB) |
| sha256 | VARCHAR(64) | hash do conteúdo em hexadecimal minúsculo |
| chave_armazenamento | VARCHAR(200) | `<tenant>/<uuid>` no armazenamento (disco ou S3, ADR-017); única |
| descricao | VARCHAR(500) | opcional |
| created_at, created_by | TIMESTAMPTZ, UUID | quando e quem anexou |

`V26__criar_documento.sql` (HU33): só os metadados; o conteúdo fica no armazenamento de arquivos. `CHECK` do vínculo, do nome não vazio, do tamanho maior que zero e do hash; `uk_documento_chave`; índice `(tenant_id, vinculo, vinculo_id, created_at DESC, id DESC)` na ordem da lista; RLS. Sem FK para o dono: o documento sai com ele pelos eventos de exclusão (`DonosExcluidosListener`). O espaço usado (RN09) é a soma de `tamanho` do escritório.

### notificacao (HU34)
| Coluna | Tipo | Observação |
|---|---|---|
| id, tenant_id | UUID | |
| destinatario_id | UUID | usuário que recebe |
| tipo | VARCHAR(40) | `ATIVIDADE_DELEGADA`, `ATIVIDADE_NA_FILA_DA_EQUIPE`, `ATIVIDADE_COMENTADA`, `PRAZO_ATRIBUIDO`, `AUDIENCIA_ATRIBUIDA`, `AUDIENCIA_REDESIGNADA` |
| mensagem | VARCHAR(500) | montada na hora do evento, texto puro |
| entidade, entidade_id | VARCHAR(20), UUID | `ATIVIDADE` ou `PROCESSO` e o ID, sem FK (outros módulos) |
| item_id | UUID | prazo, audiência ou comentário, quando houver |
| ocorrida_em | TIMESTAMPTZ | momento do evento |
| lida_em | TIMESTAMPTZ | nula enquanto não lida |
| created_at, created_by | TIMESTAMPTZ, UUID | quando e quem fez a ação |

`V27__criar_notificacao.sql` (HU34): `CHECK` do tipo, da entidade e da mensagem não vazia; `uk_notificacao_evento (tenant_id, destinatario_id, tipo, entidade_id, item_id, ocorrida_em)` com `NULLS NOT DISTINCT`, para o mesmo evento entregue de novo não duplicar; índices da central `(tenant_id, destinatario_id, ocorrida_em DESC, id DESC)` e das não lidas (parcial), da exclusão por entidade e por item, e de `lida_em` para a limpeza; RLS. As lidas antigas saem pela função `remover_notificacoes_lidas(dias)` (`SECURITY DEFINER`, no mínimo 30 dias), com políticas só para o `app_owner`, como a limpeza dos tokens revogados (`V6`). Sem FK para a atividade ou o processo: as notificações saem com eles pelos eventos de exclusão.

### solicitacao_portabilidade (HU35)
| Coluna | Tipo | Observação |
|---|---|---|
| id, tenant_id | UUID | |
| tipo | VARCHAR(20) | `BACKUP` ou `EXPORTACAO` |
| formato | VARCHAR(10) | `JSON` ou `CSV` |
| conjuntos | VARCHAR(20)[] | os conjuntos de dados, ao menos um |
| status | VARCHAR(20) | `PENDENTE`, `EM_ANDAMENTO`, `CONCLUIDA`, `FALHOU`, `EXPIRADA` |
| chave_armazenamento | VARCHAR(200) | onde o ZIP está no armazenamento (`<tenant>/<uuid>`), só na concluída |
| tamanho, sha256 | BIGINT, VARCHAR(64) | do ZIP, só na concluída |
| erro | VARCHAR(200) | mensagem genérica, na que falhou |
| iniciada_em, concluida_em, expira_em | TIMESTAMPTZ | a geração e o prazo (7 dias) |
| created_at, created_by | TIMESTAMPTZ, UUID | quando e quem pediu |

`V28__criar_solicitacao_portabilidade.sql` (HU35): `CHECK` do tipo, do formato, dos conjuntos não vazios, do status, do hash e de que só a concluída tem o arquivo; `uk_solicitacao_portabilidade_chave`; índice único parcial `ux_solicitacao_portabilidade_em_andamento (tenant_id)` nas `PENDENTE`/`EM_ANDAMENTO` (um pedido por vez no escritório); índices da lista `(tenant_id, created_at DESC, id DESC)` e da manutenção (parcial); RLS. A manutenção de todos os escritórios é a função `encerrar_solicitacoes_portabilidade()` (`SECURITY DEFINER`, políticas só para o `app_owner`, como na `V6` e na `V27`): expira as concluídas vencidas, devolvendo as chaves para a aplicação apagar os arquivos, e dá como falhas as paradas há mais de 2 horas. O pacote não tem tabela: é montado a partir das tabelas de cada módulo, lidas pelo próprio módulo.

### registro_auditoria
| Coluna | Tipo |
|---|---|
| id | UUID (`uuidv7()`) |
| tenant_id | UUID (DEFAULT do tenant da transação) |
| usuario_id | UUID (nulo só no cadastro público do escritório) |
| acao | VARCHAR(30) (fato: `GRUPO_RENOMEADO`, `USUARIO_DESATIVADO`...) |
| entidade / entidade_id | VARCHAR(60) (as 17 de `EntidadeAuditada`: `ESCRITORIO`, `USUARIO`, `GRUPO`, `CLIENTE`, `PROCESSO`, `ATIVIDADE`, `EQUIPE`, `HONORARIO`, `CONTA_RECEBER`, `CONTA_PAGAR`, `RECEITA`, `DESPESA`, `CATEGORIA`, `CENTRO_CUSTO`, `CONTRATO`, `DOCUMENTO`, `PORTABILIDADE`) / UUID |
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
V16__criar_honorario.sql           (honorários – financeiro)                 ✅ implementada (HU22)
V17__criar_contas.sql              (contas a receber e a pagar)              ✅ implementada (HU23)
V18__criar_pagamentos.sql          (pagamentos, receitas e despesas)         ✅ implementada (HU24; a HU25 usa as mesmas tabelas, sem migração)
V19__criar_prazo_audiencia.sql     (prazos e audiências do processo)         ✅ implementada (HU27)
V20__criar_equipe.sql              (equipes – atividade)                     ✅ implementada (HU28)
V21__criar_comentario_atividade.sql (comentários da atividade)              ✅ implementada (HU29)
V22__criar_permissao_individual.sql (permissões individuais – autorizacao)  ✅ implementada (HU30)
V23__criar_categoria_centro_custo.sql (categorias e centros de custo)       ✅ implementada (HU31, parte 1)
V24__criar_parcelamento.sql        (parcelamento de contas)                  ✅ implementada (HU31, parte 2)
V25__criar_contrato.sql            (contratos e honorario.contrato_id)       ✅ implementada (HU31, parte 3)
V26__criar_documento.sql           (documentos anexados – documento)          ✅ implementada (HU33)
V27__criar_notificacao.sql         (central de notificações – notificacao)    ✅ implementada (HU34)
V28__criar_solicitacao_portabilidade.sql (backup e exportação – portabilidade) ✅ implementada (HU35)
V29__dividir_permissoes_de_equipe_e_usuario.sql (uma permissão por ação)  ✅ implementada
V30__separar_acoes_de_equipe_e_usuario.sql (membros, trocar grupo, desativar) ✅ implementada
V31__chaves_por_tenant_e_rls_do_escritorio.sql (FK com tenant, RLS no escritório) ✅ implementada
```

O financeiro também foi dividido por história: a `V16` cria só o honorário, a `V17` só as contas e a `V18` os pagamentos com as receitas e despesas que eles geram.

O processo foi dividido por história: a `V11` cria só o processo, e os envolvidos (HU15) e as movimentações (HU16) vêm em migrações próprias, para cada branch caber em uma história (Fluxo de Trabalho Git).

A auditoria foi antecipada (era a `V13`), porque a HU12 veio antes dos módulos jurídicos.

A `event_publication` veio primeiro porque o Spring Modulith a exige para a aplicação subir (`ddl-auto: validate`). A ordem prevista das demais segue a dependência entre as tabelas. Migrações aplicadas não são renumeradas.

Os testes de isolamento usam uma tabela própria, `registro_isolamento`, criada por `src/test/resources/db/migration-teste/V9999__criar_registro_isolamento.sql`. Ela segue o mesmo modelo de toda tabela de negócio (`tenant_id`, índice, colunas de controle e RLS) e não existe fora dos testes.
