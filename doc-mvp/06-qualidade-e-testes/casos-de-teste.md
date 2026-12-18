# Casos de Teste

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 17/12/2026

Massa de dados padrão: **Escritório A** (João – Proprietário; Maria – Gerente; Lucas – Estagiário; Cliente A; Processo A) e **Escritório B** (Carlos – Proprietário; Pedro – Advogado; Cliente B; Processo B).

## 1. Isolamento multi-tenant (crítico)

| ID | Cenário | Passos | Resultado esperado | Req. |
|---|---|---|---|---|
| CT01 | Leitura cruzada | João faz `GET /api/processos/{idProcessoB}` | 404 | RF09 |
| CT02 | Alteração cruzada | João faz `PUT /api/clientes/{idClienteB}` | 404; Cliente B inalterado | RF09 |
| CT03 | Exclusão cruzada | João faz `DELETE /api/processos/{idProcessoB}` | 404; Processo B existe | RF09 |
| CT04 | Listagem | João lista clientes | Só Cliente A | RF09 |
| CT05 | Tenant forjado no corpo | João cria cliente enviando `tenantId` de B | Cliente criado no escritório A | RNF02 |
| CT06 | Tenant forjado no header | João envia header `X-Tenant-Id` de B | Ignorado; dados de A | RNF02 |
| CT07 | Vínculo cruzado | João vincula Cliente B ao Processo A | 404/422; vínculo não criado | RF13 |
| CT08 | Delegação cruzada | João delega atividade para Pedro (B) | Erro de validação | RN16 |
| CT09 | RLS – consulta nativa | Com `app.tenant_id`=A, `SELECT * FROM cliente` sem filtro | Só linhas de A | RNF01 |
| CT10 | RLS – inserção | Com `app.tenant_id`=A, `INSERT` com `tenant_id` de B | Rejeitado pela política | RNF01 |
| CT11 | RLS – sem tenant | Sem `app.tenant_id`, `SELECT * FROM cliente` | Nenhuma linha | RNF01 |

> **HU03:** CT09–CT11 já são verificados para a infraestrutura em `IsolamentoMultiTenantIT`, sobre a tabela de teste `registro_isolamento`, que segue o mesmo modelo de RLS. Os mesmos cenários se repetem para cada tabela de negócio quando ela for criada (ex.: `cliente`, na HU13).
| CT12 | Token adulterado | JWT com `tenant_id` alterado e assinatura inválida | 401 | RF02 |

## 2. Autenticação

| ID | Cenário | Resultado esperado | Req. |
|---|---|---|---|
| CT13 | Cadastro de escritório válido | Tenant, proprietário e grupos padrão criados | RF01 |
| CT14 | Cadastro com e-mail existente | 400/409 | RF01 |
| CT15 | Login válido | 200 + JWT com `tenant_id` | RF02 |
| CT16 | Senha incorreta | 401 com mensagem genérica | RF02 |
| CT17 | Usuário desativado | 401 | RN08 |
| CT18 | Tentativas repetidas | 429 / bloqueio temporário | RNF04 |
| CT19 | Requisição sem token | 401 | RF08 |

## 3. Autorização

| ID | Cenário | Resultado esperado | Req. |
|---|---|---|---|
| CT20 | Maria (com `PROCESSO_CRIAR`) cria processo | 201 | RF08 |
| CT21 | Lucas (sem `PROCESSO_CRIAR`) cria processo | 403 | RF08 |
| CT22 | Usuário com todas as permissões funcionais menos `USUARIO_PERMISSOES_CONFIGURAR` (não proprietário) edita grupos | 403 | RN05 |
| CT23 | Proprietário remove `PROCESSO_EXCLUIR` do grupo Gerente; Maria tenta excluir | 403 | RF06 |
| CT24 | Permissão revogada individualmente | 403 mesmo com o grupo permitindo | RN06 *(desejável)* |
| CT25 | Usuário sem `FINANCEIRO_VISUALIZAR` acessa dashboard | Indicadores financeiros ausentes | RF24 |
| CT163 | Proprietário concede `FINANCEIRO_VISUALIZAR` e revoga `ATIVIDADE_EDITAR` de um Usuário; token antigo; novo login; perfil | 200 com grupo, exceções e efetivas; o token antigo continua sem o financeiro; no novo login, financeiro 200 e editar atividade 403; perfil com as efetivas | RF07, RN06 |
| CT164 | Concessão redundante com o grupo e troca de grupo; limpar as listas | Aceita; continua efetiva depois da troca; efetivas = grupo | RF07, RN06 |
| CT165 | Mesma permissão nas duas listas, permissão desconhecida, lista ausente; exceção para o proprietário; quem tem o catálogo inteiro menos `USUARIO_PERMISSOES_CONFIGURAR`; usuário de outro escritório | 400 sem mudar nada; 422 `/problemas/permissoes-do-proprietario`; 403; 404 | RF07, RN04, RN02 |
| CT210 | Usuária com `USUARIO_PERMISSOES_CONFIGURAR` concede a outro uma permissão que tem, uma que não tem e altera as próprias exceções | 200; 403 "Fora do seu alcance"; 422 `/problemas/auto-alteracao-de-permissoes` | RF07 |
| CT166 | Alterar as exceções, repetir as mesmas e alterar de novo | 2 registros `USUARIO_PERMISSOES_ALTERADAS` com antes e depois | RF07, RF10 |

Os CT24, CT163 a CT166 e CT210 estão automatizados em `PermissoesIndividuaisIT` e no `PermissoesEfetivasTest` (HU30).

### 3.1 Gestão de usuários (HU08)

Automatizados em `GestaoUsuariosIT`.

| ID | Cenário | Resultado esperado | Req. |
|---|---|---|---|
| CT52 | João cadastra usuário com um grupo do escritório | 201; o novo usuário já consegue entrar | RF04 |
| CT53 | João cadastra usuário com grupo do Escritório B | 400; usuário não criado | RF04, RF09 |
| CT54 | Cadastrar ou reativar usuário com o plano no limite de usuários ativos | 422 `/problemas/limite-do-plano` | RN09 |
| CT55 | João altera o e-mail de Maria | 200; Maria passa a entrar com o e-mail novo | RF04 |
| CT56 | João desativa Maria e depois a reativa | Desativada: login negado e tokens já emitidos recebem 401. Reativada: volta a entrar, mas os tokens antigos continuam inválidos | RN08 |
| CT57 | Desativar o proprietário ou a si mesmo | 422 | RF04 |
| CT58 | Usuário só com `USUARIO_VISUALIZAR` lista usuários e tenta cadastrar | 200 na listagem; 403 no cadastro | RF04, RF08 |
| CT59 | João consulta ou altera usuário do Escritório B | 404 | RF09 |

### 3.2 Grupos e permissões (HU09)

Automatizados em `GruposIT` (CT22, CT23 e CT209 também são cobertos ali).

| ID | Cenário | Resultado esperado | Req. |
|---|---|---|---|
| CT60 | João cria grupo personalizado com permissões e coloca um usuário nele | 201; o usuário recebe as permissões do grupo ao entrar | RF05, RF06 |
| CT61 | Criar grupo com nome que já existe no escritório, com outra caixa | 409; o mesmo nome em outro escritório é permitido | RF05 |
| CT62 | Criar grupo com permissão fora do catálogo | 400 | RF06 |
| CT63 | Renomear o grupo Proprietário ou alterar as permissões dele | 422 `/problemas/grupo-proprietario-protegido` | RN04, RN07 |
| CT64 | Excluir grupo sem usuários; com usuário, mesmo desativado; e o Proprietário | 204; 422 `/problemas/grupo-com-usuarios`; 422 `/problemas/grupo-proprietario-protegido` | RN07 |
| CT65 | João consulta ou altera grupo do Escritório B | 404 | RF09 |
| CT209 | Maria recebe `USUARIO_PERMISSOES_CONFIGURAR` no grupo: cria grupo com o que tem, inclui no grupo uma permissão que não tem, altera o resto de um grupo que tem uma permissão que ela não tem | 201; 403 "Fora do seu alcance" e o grupo não muda; 200, e a permissão que ela não tem continua no grupo | RF05, RF06 |

### 3.3 Troca de grupo (HU10)

Automatizados em `TrocaDeGrupoIT`.

| ID | Cenário | Resultado esperado | Req. |
|---|---|---|---|
| CT66 | João troca Lucas do grupo Estagiário para o Advogado | 200; no próximo login, Lucas recebe as permissões do Advogado | RF04, RF06 |
| CT67 | Trocar Lucas para o grupo em que ele já está | 200; nada muda e nenhum evento é publicado | RF04 |
| CT68 | Trocar para grupo do Escritório B ou sem `grupoId`; trocar o grupo de Pedro (B) | 400; 404 | RF09 |
| CT69 | Colocar Maria no grupo Proprietário (na troca ou no cadastro) ou tirar João dele | 422 `/problemas/grupo-reservado-ao-proprietario` | RN07 |
| CT70 | Usuário com `USUARIO_GRUPO_TROCAR` troca o próprio grupo | 422 `/problemas/auto-troca-de-grupo` | RF04 |
| CT71 | Trocar grupo sem `USUARIO_GRUPO_TROCAR`; sem token | 403; 401 | RF08 |
| CT72 | O último usuário sai de um grupo e João o exclui | 204 | RN07 |

### 3.4 Controle de acesso em toda rota (HU11)

Automatizados em `ControleDeAcessoIT`, sobre todas as rotas protegidas, e em `ControleDeAcessoTest` (arquitetura).

| ID | Cenário | Resultado esperado | Req. |
|---|---|---|---|
| CT73 | Membro só com a permissão exigida (ou o proprietário, nas rotas do dono) chama cada rota | 2xx | RF08 |
| CT74 | Membro de grupo sem permissões chama cada rota protegida; depois consulta o perfil e sai | 403 `/problemas/sem-permissao` em todas; 200 e 204 | RF08 |
| CT75 | Com a permissão, usuário ou grupo do Escritório B; sem a permissão, usuário de B ou inexistente | 404; 403 nos dois casos (não revela existência) | RNF02 |
| CT76 | Membro com o catálogo inteiro, sem ser proprietário, chama as operações do dono | 403 | RN04, RN05 |
| CT77 | Endpoint novo sem `@PreAuthorize` ou com permissão fora do catálogo | Build reprovado | RF08 |

## 4. Jurídico

| ID | Cenário | Resultado esperado | Req. |
|---|---|---|---|
| CT26 | CPF ou CNPJ inválido (dígito, tamanho ou tipo trocado) | 400 | RN10 |
| CT27 | Número CNJ inválido (formato, tamanho, dígito verificador, segmento ou tribunal inexistente, ano futuro) | 400 | RN11 |
| CT28 | Número CNJ duplicado no mesmo escritório, com ou sem pontuação e em qualquer status | 409 | RN11 |
| CT29 | Mesmo número CNJ em escritórios diferentes | Permitido | RN11 |
| CT30 | Processo com dois clientes (um repetido na lista) e partes nos dois polos | 200; envolvidos com os clientes em ordem de nome e as partes por polo; lista vazia desvincula todos | RN12 |
| CT31 | Excluir cliente vinculado a processo (ativo ou desativado); desativar o cliente; desvincular e excluir | 422 `/problemas/cliente-vinculado-a-processo`; 204; 204 | RN13 |
| CT32 | Linha do tempo com movimentações em datas diferentes e duas na mesma data; pedir com `sort` | 200; da data mais recente para a mais antiga e, na mesma data, a registrada por último antes; `sort` ignorado | RF15 |
| CT83 | Cadastrar cliente PF e PJ com CNPJ alfanumérico, com pontuação | 201; documento, CEP e telefones sem pontuação (repetidos descartados); qualificação civil gravada em PF; qualificação em PJ ou mais de 5 telefones → 400 | RF11, RN10 |
| CT84 | Documento já usado no escritório (cliente ativo ou desativado); mesmo documento em outro escritório | 409; 201 | RN10 |
| CT85 | Listar com `busca` (nome ou trecho do documento) e `situacao` (`ATIVO`, `DESATIVADO`, `TODOS`) | Só os clientes do filtro, em ordem de nome | RF11 |
| CT86 | Escritório no limite de clientes cadastra; desativa um e cadastra de novo; reativa o desativado; exclui um e cadastra | 422 `/problemas/limite-do-plano`; 422; 204; 201 | RN09 |
| CT87 | Editar cliente desativado; editar para o documento de outro cliente | 200; 409 | RF11, RN09 |
| CT88 | Excluir cliente e cadastrar outro com o mesmo documento | 204, depois 404 no cliente excluído; 201 | RF11 |
| CT89 | Cadastrar processo só com o número CNJ, sem pontuação; e com todos os dados | 201, ativo, número formatado e tribunal derivado do `J.TR` (`8.05` → `TJBA`, `5.05` → `TRT5`) | RF12, RN11 |
| CT90 | Valor da causa negativo ou com 3 casas; data de distribuição no futuro ou antes do ano do número | 400 | RF12 |
| CT91 | Listar processos com `busca` (trecho do número, classe ou assunto) e `status` | Só os do filtro, do cadastrado mais recente ao mais antigo | RF12 |
| CT92 | Suspender, desativar e reativar (inclusive repetindo o status) | 204; status atualizado; um registro de auditoria por mudança | RF12 |
| CT93 | Escritório no limite de processos cadastra; desativa um e cadastra de novo; reativa e edita; exclui um e cadastra | 422 `/problemas/limite-do-plano`; 422; 204 e 200; 201 | RN09 |
| CT94 | Editar o número de um processo suspenso; editar para o número de outro processo; excluir e recadastrar o número | 200, status mantido; 409; 204 e 201 | RF12, RN11 |
| CT95 | Vincular cliente desativado, de outro escritório ou inexistente; desativar cliente já vinculado | 422 `/problemas/cliente-nao-vinculavel`; vínculo mantido, com `ativo = false` | RF13, RN02 |
| CT96 | Definir advogados ativos (de qualquer grupo); incluir usuário desativado, de outro escritório ou inexistente | 200; 422 `/problemas/advogado-nao-vinculavel` | RF12 |
| CT97 | Cadastrar parte PF com CPF e PJ com CNPJ alfanumérico, com pontuação; editar o polo; remover | 201 com documento sem pontuação; 200; 204 e depois 404 | RF14 |
| CT98 | Parte sem nome, tipo ou polo, com polo desconhecido ou documento inválido; documento repetido no mesmo processo e em outro | 400; 409 `/problemas/documento-da-parte-repetido`; 201 | RF14, RN10 |
| CT99 | Envolvidos e partes de processo de outro escritório (ler, definir, adicionar, editar, remover); parte de outro processo do mesmo escritório | 404 em todas | RN02 |
| CT100 | Excluir processo com clientes, advogados e partes; excluir o cliente que estava nele | 204; envolvidos 404; 204 | RF12, RN13 |
| CT101 | Registrar movimentação com descrição com espaços nas pontas; detalhar | 201, origem `MANUAL`, descrição sem os espaços, `registradaPor` = usuário do token; 200 | RF15, RN14 |
| CT102 | Movimentação com data futura, anterior ao ano do número CNJ ou inválida, sem data, descrição vazia ou com mais de 2.000 caracteres | 400 | RF15 |
| CT103 | Editar data e descrição; editar com descrição vazia; remover | 200; 400; 204 e depois 404 | RF15 |
| CT104 | Registrar, editar e remover em processo suspenso e desativado; ler a linha do tempo; reativar e registrar | 422 `/problemas/processo-nao-ativo`; 200; 201 | RF15 |
| CT105 | Movimentação de outro processo ou inexistente; processo de outro escritório; excluir o processo com movimentações | 404 `/problemas/movimentacao-nao-encontrada`; 404 em toda rota; 204 e linha do tempo 404 | RN02, RF15 |
| CT106 | Processos de um cliente: processos só dele, compartilhado com outro cliente, de outro cliente e sem cliente, em status diferentes | 200; só os vinculados a ele, todos os status, do cadastrado mais recente | RF13 |
| CT107 | Processos do cliente com `status` e `busca`; `status` inválido; cliente sem processos; cliente desativado; processo desvinculado | Filtrados como na lista de processos; 400; lista vazia; 200 com os processos; some da lista | RF13 |
| CT108 | Processos de cliente inexistente ou de outro escritório | 404 `/problemas/cliente-nao-encontrado` | RN02 |
| CT146 | Agendar prazo sem responsável e prioridade; prazo com data inicial depois da final, sem data final ou prioridade inválida | 201 `PENDENTE`, `MEDIA`, quem agendou como responsável; 400 | RF16 |
| CT147 | Prazos com data final passada, hoje e futura, um cumprido; filtro por status | Da data final mais próxima; `vencido` só no pendente passado; filtro com vários status | RF16 |
| CT148 | Cumprir, cancelar e reabrir prazo; cumprir prazo cancelado; editar prazo encerrado | 200; 422 `/problemas/transicao-de-status-invalida`; 422 `/problemas/prazo-finalizado` | RF16 |
| CT149 | Responsável de outro escritório ou inexistente; responsável desativado como novo; editar prazo cujo responsável foi desativado | 422 `/problemas/responsavel-nao-vinculavel`; 422; 200 mantendo o responsável | RF16 |
| CT150 | Agendar, redesignar, realizar antes da hora, cancelar e editar audiência cancelada; realizar audiência passada | 201 `AGENDADA`; 200; 422 transição inválida; 200; 422 `/problemas/audiencia-finalizada`; 200 `REALIZADA` | RF17 |
| CT151 | Em processo suspenso: agendar, editar e reabrir; cancelar prazo e audiência; remover | 422 `/problemas/processo-nao-ativo`; 200; 204 | RF16, RF17 |
| CT152 | Prazo e audiência de outro processo; processo de outro escritório; excluir o processo; auditoria | 404 `prazo-nao-encontrado`/`audiencia-nao-encontrada`; 404; saem com o processo; `PRAZO_*` e `AUDIENCIA_*` na auditoria do processo | RN02, RF10 |
| CT153 | Dashboard com prazos vencido, de hoje, em 7 e em 8 dias e um cumprido; audiências agendadas, distante e cancelada; processo suspenso com prazo e audiência | `agenda`: 1 vencido, 2 próximos, 2 audiências (a mais cedo primeiro); nada do suspenso nem de outro escritório | RF24, RF16, RF17 |

Os CT02, CT04, CT05, CT26 e CT83 a CT88 estão automatizados em `ClientesIT` e nos testes de unidade de `Documento` e `Cliente` (HU13). Os CT27 a CT29 e CT89 a CT94 estão automatizados em `ProcessosIT` e nos testes de unidade de `NumeroCnj` e `Processo` (HU14). Os CT30, CT31 e CT95 a CT100 estão automatizados em `EnvolvidosIT` e nos testes de unidade dos envolvidos do processo e da gestão de clientes (HU15). Os CT32 e CT101 a CT105 estão automatizados em `MovimentacoesIT` e nos testes de unidade das movimentações (HU16). Os CT106 a CT108 estão automatizados em `ProcessosDoClienteIT` (HU17). Os CT146 a CT152 estão automatizados em `PrazosEAudienciasIT`, `PrazosEAudienciasDoProcessoTest` e `CompromissosCasosDeUsoTest`, e o CT153 em `PainelIT` (HU27).

## 5. Atividades

| ID | Cenário | Resultado esperado | Req. |
|---|---|---|---|
| CT33 | Delegar com permissão (Proprietário, Gerente e Advogado) a usuário ativo de qualquer grupo | 200; responsável atualizado, status mantido; evento publicado; auditoria `ATIVIDADE_DELEGADA` | RF19 |
| CT34 | Delegar sem `ATIVIDADE_DELEGAR` (Estagiário e Usuário) | 403 | RN16 |
| CT35 | Iniciar e concluir (A FAZER → EM ANDAMENTO → CONCLUÍDA) | 200 em cada uma | RN15 |
| CT36 | Iniciar, retomar, reabrir, bloquear ou desbloquear uma CANCELADA; concluir uma A FAZER | 422 `/problemas/transicao-de-status-invalida` | RN15 |
| CT37 | Reabrir atividade concluída e retomar | REFAZER; depois EM ANDAMENTO | RN15 |
| CT51 | Bloquear a partir de EM ANDAMENTO e desbloquear | BLOQUEADA com `statusAnterior` EM ANDAMENTO; volta para EM ANDAMENTO, status anterior limpo | RN15 |
| CT114 | Delegar a usuário desativado ou inexistente; sem responsável; a quem já é o responsável; atividade concluída ou cancelada; atividade de outro escritório | 422 `/problemas/responsavel-nao-delegavel`; 400; 200 sem registro; 422 `/problemas/atividade-finalizada`; 404 | RN16, RN15, RN02 |
| CT115 | Responsável sem `ATIVIDADE_EDITAR` muda o status da própria atividade e não o de outra; editar ou delegar uma concluída ou cancelada; reabrir e editar; atividade de outro escritório | 200; 403; 422 `/problemas/atividade-finalizada`; 200; 404 com a permissão, 403 sem | RF20, RN02 |
| CT116 | Minhas atividades (`responsavel=eu`): criadas por mim, delegadas a mim, delegadas por mim a outro; `responsavel=<id>` de outro usuário | Só as que estão com o responsável pedido | RF18, RF19 |
| CT117 | Lista sem `status`; com `status` de vários valores; com `prioridade` | Só as pendentes; só os status pedidos; só as prioridades pedidas | RF18, RF20 |
| CT118 | Ordem padrão com prazos diferentes, mesmo prazo e prioridades diferentes, sem prazo; `sort=titulo`; filtros inválidos; responsável de outro escritório | Prazo mais próximo, depois ALTA → BAIXA, sem prazo no fim; ordem por título; 400; lista vazia | RF18, RN02 |
| CT109 | Criar atividade com todos os dados (cliente e processo, mesmo sem vínculo entre eles) e sem nenhum vínculo | 201, `A_FAZER`, responsável = quem criou, prioridade `MEDIA` por padrão | RF18 |
| CT110 | Atividade com título vazio ou longo, prioridade desconhecida, prazo ou ID inválido; cliente ou processo desativado, de outro escritório ou inexistente; processo suspenso | 400; 422 `/problemas/cliente-nao-vinculavel` ou `/problemas/processo-nao-vinculavel`; 201 | RF18, RN02 |
| CT111 | Editar mantendo cliente já desativado; tirar o vínculo; vincular de novo o desativado | 200; 200 sem cliente; 422 | RF18 |
| CT112 | Listar atividades com e sem filtro de cliente e processo; ordenar por título; excluir | Da mais recente; só as do vínculo; em ordem de título; 204 e depois 404 | RF18 |
| CT113 | Excluir o cliente e o processo de uma atividade; atividade de outro escritório (ler, editar, excluir) | A atividade fica, sem os vínculos; 404 em todas | RF18, RN02 |
| CT154 | Criar, renomear e definir os membros de uma equipe; listar com `ATIVIDADE_VISUALIZAR`; nome repetido sem diferenciar maiúsculas; mesmo nome em outro escritório; criar como Gerente e como Advogado | 201/200; em ordem de nome; 409 `/problemas/equipe-ja-existe`; 201; 201 e 403 | RF21 |
| CT155 | Membro novo desativado, de outro escritório ou inexistente; membro já existente e desativado | 422 `/problemas/membro-nao-vinculavel`; 200 mantendo-o com `ativo = false` | RF21, RN02 |
| CT156 | Delegar só à equipe; membro (sem `ATIVIDADE_DELEGAR`) vê a fila (`equipe=minhas&responsavel=nenhum`) e assume; outro membro tenta assumir; quem não é membro; atividade sem equipe | Fila sem responsável; responsável = quem assumiu, ainda na equipe, sai da fila e muda o status; 422 `/problemas/atividade-nao-assumivel`; 403; 422 | RF21 |
| CT157 | Delegar à equipe e a quem não é membro; a um membro; só a um usuário; sem nenhum; equipe vazia, só com desativados, de outro escritório ou inexistente | 422 `/problemas/responsavel-fora-da-equipe`; 200 com os dois; 200 sem equipe; 400; 422 `/problemas/equipe-nao-delegavel` | RF21, RN02 |
| CT158 | Excluir equipe com atividade na fila; depois de assumida; auditoria | 422 `/problemas/equipe-com-atividades-na-fila`; 204 e as atividades ficam sem equipe com o responsável; `EQUIPE_*`, `ATIVIDADE_DELEGADA` com `equipeId` e `ATIVIDADE_ASSUMIDA` | RF21, RF10 |
| CT159 | Comentar como Proprietário e como Usuário (só `ATIVIDADE_VISUALIZAR`); listar; detalhar; comentar atividade cancelada | 201 com `Location`, autor e texto sem espaços; do mais antigo para o mais recente; 200; 201 | RF22 |
| CT160 | Comentário vazio, só com espaços, acima de 5.000 caracteres ou sem texto; `PUT` e `DELETE` no comentário | 400 e nada gravado; 405 e o comentário igual | RF22 |
| CT161 | Comentário de outra atividade; atividade de outro escritório (listar, comentar, histórico); excluir a atividade | 404 `/problemas/comentario-nao-encontrado`; 404 `/problemas/atividade-nao-encontrada`; os comentários saem junto | RF22, RN02 |
| CT162 | Criar, editar, delegar, iniciar (pelo responsável) e comentar; histórico pelo grupo Usuário (sem `AUDITORIA_VISUALIZAR`); histórico de outra atividade | Do mais recente: `ATIVIDADE_COMENTADA`, `_STATUS_ALTERADO`, `_DELEGADA`, `_ALTERADA` (só o título), `_CRIADA`, cada um com quem fez; só os da atividade pedida | RF23, RF10 |

Os CT109 a CT113 estão automatizados em `AtividadesIT` e nos testes de unidade da atividade (HU18); o CT08, o CT33, o CT34 e o CT114 estão automatizados em `DelegacaoIT` e nos testes de unidade da delegação (HU19; a atividade concluída ou cancelada também no `StatusDaAtividadeIT`); os CT35 a CT37, CT51 e CT115 estão automatizados em `StatusDaAtividadeIT` e nos testes de unidade da atividade (HU20). Os CT116 a CT118 estão automatizados em `MinhasAtividadesIT` (HU21). Os CT154 a CT158 estão automatizados em `EquipesIT` e nos testes de unidade `EquipeTest`, `AtividadeTest` e `DelegarAtividadeCasoDeUsoTest` (HU28). Os CT159 a CT162 estão automatizados em `ComentariosEHistoricoIT` e no `AtividadeTest` (HU29).

## 6. Financeiro

| ID | Cenário | Resultado esperado | Req. |
|---|---|---|---|
| CT38 | Pagamento parcial | Saldo reduzido; status ABERTA | RF30 |
| CT39 | Pagamento que quita a conta | Status PAGA; receita gerada | RN19, RN20 |
| CT40 | Pagamento acima do saldo | 422 | RN20 |
| CT41 | Conta vencida e não paga | Status ATRASADA | RN18 |
| CT42 | Pagamento em conta CANCELADA | 422 | RN21 |
| CT43 | Valores com centavos (ex.: 0,10 + 0,20) | Soma exata 0,30 | RN22 |
| CT119 | Registrar honorário com cliente, processo do cliente, tipo, valor e descrição; valor em texto | 201 com o valor em duas casas; detalhe igual | RF25, RN22 |
| CT120 | Honorário sem cliente, sem processo, tipo desconhecido, valor zero, negativo, com três casas ou grande demais, descrição vazia; cliente desativado ou de outro escritório; processo desativado, de outro escritório ou sem o cliente; processo suspenso | 400; 422 `/problemas/cliente-nao-vinculavel`, `/problemas/processo-nao-vinculavel` ou `/problemas/cliente-fora-do-processo`; 201 | RF25, RN02 |
| CT121 | Editar mantendo cliente e processo já desativados; trocar cliente e processo; vincular de novo o processo desativado; tirar o processo | 200; 200; 422; 400 | RF25 |
| CT122 | Listar honorários com e sem filtros de cliente, processo e tipo; ordenar por valor | Do mais recente; só os do filtro; em ordem de valor | RF25 |
| CT123 | Excluir cliente (já fora do processo) ou processo com honorário; excluir o honorário e depois o cliente e o processo | 422 `/problemas/cliente-com-honorarios` e `/problemas/processo-com-honorarios`; 204 em todos | RF25 |
| CT124 | Honorário de outro escritório (ler, editar, excluir); registrar, editar sem mudança e excluir | 404 em todas; auditoria com `HONORARIO_REGISTRADO`, `HONORARIO_ALTERADO` (só o valor) e `HONORARIO_EXCLUIDO` | RN02, RF10 |
| CT125 | Registrar conta a receber avulsa (vencimento futuro) e conta a pagar (vencimento passado) | 201; `ABERTA` e `ATRASADA`; valor em duas casas | RF28, RF29, RN18 |
| CT126 | Conta sem cliente, fornecedor ou vencimento, valor zero ou com três casas, data inválida; cliente desativado ou de outro escritório; honorário de outro escritório ou de outro cliente | 400; 422 `/problemas/cliente-nao-vinculavel`, `/problemas/honorario-nao-vinculavel` ou `/problemas/honorario-de-outro-cliente` | RF28, RN02 |
| CT127 | Contas de um honorário de R$ 3.000: 1.000 + 2.000; mais 0,01; editar a própria conta; cancelar uma e registrar outra | 201; 422 `/problemas/contas-excedem-honorario`; 200; 201 | RF28, RN22 |
| CT128 | Honorário com conta: excluir, trocar o cliente, baixar o valor abaixo da soma; excluir a conta e depois o honorário | 422 `/problemas/honorario-com-contas` e `/problemas/honorario-abaixo-das-contas`; 204 | RF25, RF28 |
| CT129 | Cancelar conta, cancelar de novo, editar a cancelada, excluir | 200 `CANCELADA`; 200; 422 `/problemas/conta-nao-editavel`; 204 | RN21 |
| CT130 | Listar contas com filtros de status (`ATRASADA`, `ABERTA`, `CANCELADA`), período, cliente e busca; ordenar por valor | Do vencimento mais próximo; só as do filtro | RF28, RF29, RN18 |
| CT131 | Excluir cliente com conta a receber; conta de outro escritório; auditoria das contas | 422 `/problemas/cliente-com-contas`; 404; `CONTA_RECEBER_REGISTRADA`, `_ALTERADA`, `_CANCELADA`, `_EXCLUIDA` | RN02, RF10 |
| CT132 | Pagamento sem data, valor ou forma, com data futura, valor com três casas ou forma desconhecida | 400 | RF30 |
| CT133 | Pagamento em conta PAGA; editar conta PAGA | 422 `/problemas/conta-nao-permite-pagamento`; 422 `/problemas/conta-nao-editavel` | RN21 |
| CT134 | Conta com pagamento: excluir, cancelar, baixar o valor abaixo do pago; baixar até o pago | 422 `/problemas/conta-com-pagamentos`; 200 com a conta PAGA | RN20 |
| CT135 | Estornar o pagamento que quitou a conta; estornar de novo; excluir a conta | 204, conta ABERTA, receita removida; 404; 204 | RN19 |
| CT136 | Pagamento de outra conta ou de outro escritório; auditoria do pagamento e do estorno | 404; `RECEBIMENTO_REGISTRADO`, `RECEBIMENTO_ESTORNADO`, `PAGAMENTO_REGISTRADO` com o status da conta | RN02, RF10 |
| CT137 | Registrar receita e despesa avulsas; detalhar | 201 com origem `AVULSA`, valor em duas casas | RF26, RF27, RN22 |
| CT138 | Lançamento sem descrição ou data, valor zero ou com três casas, data futura; origem desconhecida no filtro | 400 | RF26, RF27 |
| CT139 | Editar e excluir a avulsa | 200; 204 e depois 404 | RF26, RF27 |
| CT140 | Receita gerada por recebimento: aparece com origem `PAGAMENTO`; editar ou excluir; estornar o pagamento | Na lista; 422 `/problemas/lancamento-de-pagamento`; some com o estorno | RN19 |
| CT141 | Listar por período e por valor; lançamento de outro escritório; auditoria | Da data mais recente; 404; `RECEITA_REGISTRADA`, `_ALTERADA`, `_EXCLUIDA` | RN02, RF10 |
| CT142 | Dashboard com clientes (um desativado), processos (um suspenso) e atividades com prazo vencido, próximo, distante, sem prazo, cancelada e delegada | Só os ativos; processos por status; pendentes do escritório e minhas; 1 vencido e 2 próximos; minhas por prazo, sem prazo no fim | RF24, RN15 |
| CT143 | Dashboard com receitas e despesas avulsas e geradas por pagamento, conta parcialmente recebida e atrasada, conta cancelada e conta paga; outro período | Soma do período sem contar o pagamento duas vezes; em aberto = valor − pago, atrasado à parte; cancelada e paga fora; contas vencendo com o cliente; o período muda só receitas e despesas | RF24, RN18, RN19 |
| CT144 | Dashboard com `dataDe` depois de `dataAte`; data inválida | 400 | RF24 |
| CT145 | Dashboard com dados só de outro escritório | Tudo zerado; nenhuma conta | RN02 |
| CT167 | Criar categoria de receita e de despesa e centro de custo; listar por tipo; renomear; nome repetido no mesmo tipo e no outro; tipo ausente ou desconhecido | 201; em ordem de nome; 200 com o tipo igual; 409 `/problemas/categoria-ja-existe` e 201; 400 | RF32, RF33 |
| CT168 | Conta a receber com categoria de receita e centro de custo; com categoria de despesa, inexistente ou de outro escritório; centro inexistente; despesa avulsa classificada; editar sem a classificação; filtrar as listas | 201 com os dois; 422 `/problemas/categoria-nao-vinculavel` e `/problemas/centro-custo-nao-vinculavel`; 201; 200 sem; só as da classificação | RF32, RF33, RN02 |
| CT169 | Receber parte de uma conta classificada; trocar a classificação na edição; quitar; editar a paga; reclassificar a paga | A receita gerada herda a classificação e acompanha a troca; 422 `/problemas/conta-nao-editavel`; 200 e as duas receitas com a nova | RF32, RF33, RN19, RN21 |
| CT170 | Excluir categoria e centro de custo em uso; renomear; excluir depois de liberados; de outro escritório; auditoria | 422 `/problemas/categoria-em-uso` e `/problemas/centro-custo-em-uso`; 200 sem mexer nos registros; 204; 404; `CATEGORIA_*`, `CENTRO_CUSTO_*` e `CONTA_PAGAR_ALTERADA` com `centroCustoId` | RF32, RF33, RN02, RF10 |
| CT171 | Parcelar R$ 1.000,00 a receber em 3 a partir de 31/01, com categoria e centro de custo; detalhar; listar as contas pelo parcelamento; auditoria | 201 com 333,34 + 333,33 + 333,33, vencimentos 31/01, 28/02 e 31/03, "Honorários (n/3)", abertas e classificadas; `parcelamentoId` e `parcela` nas contas; `CONTA_RECEBER_REGISTRADA` por parcela | RF35, RF28, RF32 |
| CT172 | Parcelar acima do que falta no honorário; o honorário inteiro; conta a mais no honorário; honorário de outro cliente; 1 ou 121 parcelas; total que não dá R$ 0,01 por parcela; categoria de despesa; cliente desativado | 422 `/problemas/contas-excedem-honorario`; 201; 422; 422; 400; 400; 422 `/problemas/categoria-nao-vinculavel`; 422 `/problemas/cliente-nao-vinculavel`, nada gravado | RF35, RN22 |
| CT173 | Editar valor e vencimento de uma parcela; trocar o cliente dela; excluí-la sozinha; cancelar outra; receber a primeira; excluir o parcelamento; estornar e excluir | 200; 422 `/problemas/parcela-de-parcelamento`; 422 idem; 200; `PAGA`; 422 `/problemas/conta-com-pagamentos`; 204, parcelas e parcelamento 404, `CONTA_RECEBER_EXCLUIDA` por parcela | RF35, RN20, RN21 |
| CT174 | Parcelar R$ 8.000,00 a pagar em 10; buscar pela rota de contas a receber; outro escritório busca e exclui | 201 com dez de 800,00, a última em outubro; 404; 404 `/problemas/parcelamento-nao-encontrado` | RF35, RF29, RN02 |
| CT175 | Registrar contrato com processo e fim; detalhar; listar por cliente e processo; auditoria; fim antes do início; cliente fora do processo; cliente desativado | 201 `VIGENTE`, objeto sem espaços, `vencido` false, `valorHonorarios` 0; filtros com o contrato; `CONTRATO_REGISTRADO`; 400; 422 `/problemas/cliente-fora-do-processo`; 422 `/problemas/cliente-nao-vinculavel` | RF31, RN22, RF10 |
| CT176 | Ligar honorários a um contrato de R$ 3.000,00 até o valor; passar do valor; de outro cliente ou processo; contrato inexistente; editar o honorário acima e sem contrato; editar o contrato abaixo da soma, trocar o cliente, excluí-lo | 201 com `contratoId`; 422 `/problemas/honorarios-excedem-contrato`; 422 `/problemas/honorario-fora-do-contrato`; 422 `/problemas/contrato-nao-vinculavel`; 422; 200 com `contratoId` nulo; 422 `/problemas/contrato-abaixo-dos-honorarios`; 422 `/problemas/contrato-com-honorarios` (duas vezes) | RF31, RF25 |
| CT177 | Encerrar; encerrar de novo; cancelar o encerrado; editar; ligar honorário novo; editar o honorário já ligado; reabrir; cancelar; filtrar por status | `ENCERRADO`; 200 sem mudança; 422 `/problemas/transicao-de-status-invalida`; 422 `/problemas/contrato-nao-editavel`; 422 `/problemas/contrato-nao-vinculavel`; 200; `VIGENTE`; `CANCELADO`; o contrato na lista; `CONTRATO_STATUS_ALTERADO` (3) | RF31, RF10 |
| CT178 | Contrato vigente com o fim passado, sem fim e encerrado depois do fim; filtrar por `vencido` | `vencido` true com status `VIGENTE`; os outros false; `vencido=true` traz só o primeiro e `false`, os outros dois | RF31 |
| CT179 | Excluir processo e cliente com contrato; excluir o contrato sem honorários; excluir o processo de novo; cliente só com contrato | 422 `/problemas/processo-com-contratos`; 422; 204 e 404 depois, `CONTRATO_EXCLUIDO`; 204; 422 `/problemas/cliente-com-contratos` | RF31, RF10 |
| CT180 | Fluxo de caixa por mês de fevereiro a abril com lançamentos antes e no período, conta a receber vencida antes, conta parcialmente recebida, conta a pagar aberta, cancelada e paga | Saldo anterior 800 e 700 a receber de antes; uma linha por mês com receitas, despesas, saldo, acumulado, a receber e a pagar pelo saldo das abertas e o projetado; cancelada e paga fora do previsto; totais do período | RF34, RN19 |
| CT181 | Fluxo por dia; sem período (por mês e por dia); 366 e 367 dias por dia; 61 meses; período invertido; agrupamento, data ou formato inválidos; relatórios por classificação com período invertido | Uma linha por dia, inclusive sem movimento; o ano atual em 12 linhas e o mês atual; 200 e 400; 400; 400; 400; 400 | RF34 |
| CT182 | Receitas e despesas classificadas e sem classificação, uma fora do período e um recebimento de conta classificada; relatório por categoria e por centro de custo | Por categoria: totais por tipo, do maior para o menor, percentuais (71,43%), a sem categoria por último, o recebimento na categoria da conta; por centro: receitas, despesas e saldo por nome, o sem centro por último; o lançamento fora do período não entra | RF34, RF32, RF33 |
| CT183 | Exportar os três relatórios com `formato=csv`, `formato=CSV` e `Accept: text/csv`; categoria com `;` no nome; erro com `Accept: text/csv` | `text/csv;charset=UTF-8`, anexo com o nome do período, BOM, `;`, vírgula decimal, datas `dd/MM/aaaa`, linha "Total"; nome entre aspas; 400 | RF34 |
| CT184 | Relatórios com dados só de outro escritório; sem `FINANCEIRO_VISUALIZAR` | Tudo zerado e listas vazias; o outro escritório vê os seus; 403 | RN02, RF08, RF09 |

O CT43 está automatizado no `DinheiroTest`, os CT119 a CT124 em `HonorariosIT` e nos testes de unidade do honorário (HU22), e os CT125 a CT131 em `ContasIT`, `ContaTest` e `ContaCasosDeUsoTest` (HU23). O CT41 (conta vencida aparece como `ATRASADA`) também está coberto pela HU23. Os CT38 a CT40, CT42 e CT132 a CT136 estão automatizados em `PagamentosIT`, `PagamentoDaContaTest` e `PagamentoCasosDeUsoTest` (HU24); o CT39 confere também a receita gerada (RN19). Os CT137 a CT141 estão em `LancamentosIT`, `LancamentoTest` e `LancamentosAvulsosCasoDeUsoTest` (HU25). O CT25 e os CT142 a CT145 estão em `PainelIT` e `ConsultarPainelCasoDeUsoTest` (HU26). Os CT167 a CT170 estão em `ClassificacoesIT`, `ClassificacaoTest` e `ConferenciaDaClassificacaoTest` (HU31, categorias e centros de custo), e os CT171 a CT174 em `ParcelamentosIT` e `ParcelamentoTest` (HU31, parcelas), e os CT175 a CT179 em `ContratosIT`, `ContratoTest` e `HonorarioCasosDeUsoTest` (HU31, contratos). Os CT180 a CT184 estão em `RelatoriosIT`, `FluxoDeCaixaTest` e `RelatoriosCsvTest` (HU32); o 403 do CT184, no `ControleDeAcessoIT`.

### 6.1 Documentos (HU33)

| ID | Cenário | Resultado esperado | Req. |
|---|---|---|---|
| CT185 | Anexar PDF a um processo com nome `C:\fakepath\Petição inicial.PDF` e descrição; consultar; baixar | 201 com `Location`, nome sem caminho, `application/pdf`, tamanho, SHA-256, descrição sem espaços nas pontas e quem anexou; download com os mesmos bytes, `attachment` com `filename*=UTF-8''…`, `ETag` do hash e `nosniff`; auditoria `DOCUMENTO_ANEXADO` | RF36 |
| CT186 | Anexar a cliente (PDF e JPG), atividade (TXT) e contrato (PDF); listar cada dono; buscar o documento do cliente pela rota da atividade | Lista do mais recente com o tipo de cada um; cada dono só com os seus; 404 `documento-nao-encontrado` | RF36 |
| CT187 | Anexar `.exe`; executável renomeado para `.pdf`; `.html`; arquivo sem extensão; arquivo vazio; PDF acima de 25 MB | 415 `tipo-de-arquivo-nao-aceito` (quatro primeiros); 400; 413 `arquivo-muito-grande`; nada gravado | RF36 |
| CT188 | Com o espaço do plano em 8 KB, anexar 5 KB e mais 5 KB; outro escritório anexar 5 KB; excluir o primeiro e anexar de novo | 201; 422 `limite-do-plano`; 201 (espaço próprio); 204 e 201 | RN09 |
| CT189 | Excluir documento do contrato; consultar, baixar e excluir de novo | 204; arquivo apagado do armazenamento; 404 nas três; auditoria `DOCUMENTO_EXCLUIDO` | RF36 |
| CT190 | Excluir atividade com dois documentos e cliente com um | Os documentos e os arquivos saem junto; a rota da atividade responde 404 `atividade-nao-encontrada`; o espaço volta para o escritório | RF36, RN09 |
| CT191 | Outro escritório lista, consulta, baixa, anexa e exclui documentos do cliente; anexar a processo e listar contrato inexistentes | 404 `cliente-nao-encontrado` em todas, documento intacto; 404 `processo-nao-encontrado` e `contrato-nao-encontrado` | RN02 |

Os CT185 a CT191 estão automatizados em `DocumentosIT`, com o conteúdo no armazenamento em disco; o adaptador S3 em `ArmazenamentoS3IT` (Adobe S3Mock), e as regras de nome, tipo e assinatura em `DocumentoTest`, `TipoDeArquivoTest` e `ArmazenamentoEmDiscoTest` (HU33). As permissões das rotas de documentos estão no `ControleDeAcessoIT`.

### 6.2 Notificações (HU34)

| ID | Cenário | Resultado esperado | Req. |
|---|---|---|---|
| CT192 | Proprietário delega a atividade "Protocolar recurso" ao advogado; o advogado a devolve ao proprietário | O advogado recebe `ATIVIDADE_DELEGADA` ("Atividade delegada a você: “Protocolar recurso”."), com a atividade, o autor e não lida; o proprietário recebe a da devolução; quem delegou não recebe a própria | RF37, RN17 |
| CT193 | Delegar só à equipe com o proprietário, o advogado e um membro desativado; o advogado assume | Só o advogado recebe `ATIVIDADE_NA_FILA_DA_EQUIPE` com o nome da equipe; o proprietário e o desativado, nada; assumir não notifica | RF37, RN17 |
| CT194 | Na atividade do advogado, ele comenta e depois o proprietário comenta | O advogado recebe só `ATIVIDADE_COMENTADA` do comentário do proprietário, com o trecho e o ID do comentário | RF37 |
| CT195 | Prazo e audiência de instrução com o advogado como responsável; prazo do próprio proprietário; redesignar a audiência | `PRAZO_ATRIBUIDO` e `AUDIENCIA_ATRIBUIDA` com o número do processo e a data no fuso do escritório; `AUDIENCIA_REDESIGNADA` com a nova data e hora; nada para o proprietário | RF37 |
| CT196 | Três notificações; contar, listar, filtrar, marcar uma como lida duas vezes, marcar todas, excluir uma | Contagem 3 → 2 → 0; da mais recente; `lida=false`/`true` filtram; a primeira leitura fica; `marcadas` 2 e depois 0; `204` e depois `404` `notificacao-nao-encontrada` | RF37 |
| CT197 | Outro usuário do escritório e outro escritório consultam, marcam e excluem a notificação do advogado | `404` em todas; não aparece na lista deles; marcar todas não toca nela; ela continua não lida | RN02 |
| CT198 | Excluir a audiência, depois a atividade, depois o processo com prazo | As notificações de cada um saem junto (3 → 2 → 1 → 0) | RF37 |
| CT199 | Lidas há 100, 40 e 1 dia e uma não lida; limpeza com retenção de 90 dias e depois de 1 dia | A de 100 dias sai; depois a de 40 (o mínimo é 30 dias); a de 1 dia e a não lida ficam | RF37 |

Os CT192 a CT199 estão automatizados em `NotificacoesIT`; as regras de quem recebe em `GerarNotificacoesServicoTest`, e os textos e a mensagem em `MensagensDeNotificacaoTest` e `NotificacaoTest` (HU34). O `ControleDeAcessoIT` confere que a central não exige permissão.

### 6.3 Backup e exportação (HU35)

| ID | Cenário | Resultado esperado | Requisito |
|---|---|---|---|
| CT200 | Proprietário com dois clientes, documento, processo, atividade e conta pede o backup, espera concluir e baixa | `202` com `Location` e `PENDENTE`; concluído com tamanho, SHA-256 e prazo; ZIP anexo `juridora-backup-<data>.zip` com `ETag` do SHA-256 e `no-store`; uma tabela JSON por arquivo em cada conjunto, o PDF igual ao enviado, sem `tenant_id`, hash de senha, chave do armazenamento e notificações; manifesto versão 1 com tamanho, linhas e SHA-256 conferidos de cada arquivo; auditoria `PORTABILIDADE_SOLICITADA` e `PORTABILIDADE_BAIXADA` | RF38, RN25 |
| CT201 | Exportar processos e clientes em CSV, com cliente "Silva; José" | Conjuntos na ordem do catálogo; ZIP `juridora-exportacao-…` só com `clientes/`, `processos/` e o manifesto; CSV com BOM, `;`, CRLF e o nome entre aspas | RF39, RN26 |
| CT202 | Outro escritório com cliente próprio; backup do primeiro | O pacote não traz o cliente nem o usuário do outro; o outro recebe `404` `solicitacao-nao-encontrada` ao consultar e baixar e vê a lista vazia | RN02 |
| CT203 | Pedido parado em andamento há 3 horas e um concluído vencido; pedir outro; baixar os dois; rodar a manutenção; pedir de novo | `409` `portabilidade-em-andamento`; `409` `arquivo-indisponivel`; `410` `arquivo-expirado`; a manutenção marca `EXPIRADA` (sem SHA-256) e `FALHOU` (com mensagem); o pedido seguinte é aceito e é o primeiro da lista | RF38, RN25 |
| CT204 | Gerente pede backup e exportação, lista, consulta e baixa; exportação vazia, de formato `XML` ou de conjunto desconhecido | `403` em todas para o Gerente (RN04); `400` nas inválidas; solicitação inexistente → `404` | RN04 |

Os CT200 a CT204 estão automatizados em `PortabilidadeIT`; o formato do pacote (JSON, CSV contra fórmula, nomes limpos, manifesto) em `PacoteZipTest` e o ciclo de vida em `SolicitacaoDePortabilidadeTest` (HU35). As rotas estão no `ControleDeAcessoIT` (só o proprietário).

### 6.4 Consulta e alteração do escritório (HU05)

| ID | Cenário | Resultado esperado | Requisito |
|---|---|---|---|
| CT205 | Proprietário consulta `GET /api/escritorio` | `200` com o ID e o nome do cadastro, plano `FREE`, ativo, data do cadastro e limites do plano (2 usuários ativos, 50 clientes, 50 processos, 1 GB) | RF01, RN09 |
| CT206 | Usuário sem permissões, proprietário de outro escritório e chamada sem token | Cada um vê só o próprio escritório; sem token → `401` | RF01, RN02 |
| CT207 | Proprietário altera o nome com `PUT /api/escritorio` (com espaços nas pontas) e repete o mesmo nome | `200` com o nome sem espaços; o `GET` mostra o novo nome e o outro escritório não muda; um único `ESCRITORIO_ALTERADO` na auditoria, com o nome antes e depois e o proprietário como autor | RF01, RN02, RN04, RN24 |
| CT208 | Gerente tenta alterar; proprietário envia nome vazio ou com 201 caracteres; chamada sem token | `403` `sem-permissao`; `400`; `401`; o nome não muda | RN04 |

Os CT205 a CT208 estão automatizados em `EscritorioIT`; o `ControleDeAcessoIT` confere que a consulta não exige permissão e que a alteração é só do proprietário.

## 7. Auditoria e arquitetura

| ID | Cenário | Resultado esperado | Req. |
|---|---|---|---|
| CT44 | Alterar status de processo | Registro em `registro_auditoria` com antes/depois, usuário e data | RF10 |
| CT45 | Tentar `UPDATE`/`DELETE`/`TRUNCATE` em `registro_auditoria` com o usuário da aplicação ou com o dono das tabelas | Negado (`42501`) | RN23 |
| CT46 | Proprietário de A consulta auditoria | Só registros de A | RF09, RF10 |
| CT78 | João renomeia um grupo, altera as permissões e o exclui; edita, troca o grupo, desativa e reativa Lucas | Um registro por operação, com autor, data, ação, entidade e antes/depois | RN24 |
| CT79 | Salvar os mesmos dados, desativar quem já está desativado, excluir grupo com usuários | Nenhum registro | RF10 |
| CT80 | Consultar com `entidade`, `entidadeId`, `usuario`, `acao`, `de`/`ate`; `de` depois de `ate` | Só os registros do filtro, do mais recente ao mais antigo; 400 | RF10 |
| CT81 | Usuário sem `AUDITORIA_VISUALIZAR` consulta; grupo personalizado com a permissão consulta | 403; 200 | RF08 |
| CT82 | O mesmo evento é entregue duas vezes ao listener | Um registro só | RNF05 |

Os CT45, CT46 e CT78 a CT82 estão automatizados em `AuditoriaIT` e `RegistroAuditoriaIT` (HU12); o CT44 espera o módulo `processo`.
| CT47 | `ApplicationModules.verify()` | Sem violações | RNF06 |
| CT48 | Pacote `dominio` sem dependência de `adaptador` (ArchUnit) | Sem violações | RNF06 |

## 8. Ponta a ponta

| ID | Cenário | Resultado esperado |
|---|---|---|
| CT49 | Fluxo principal: criar escritório → usuários → grupos → cliente → processo → atividade → delegar → executar → movimentação → honorário/receita → dashboard | Concluído sem erros; dashboard reflete os dados |
| CT50 | Demonstração da banca: João tenta acessar processo do Escritório B manipulando a requisição | Acesso negado |
