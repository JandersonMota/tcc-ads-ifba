# Regras de Negócio

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 28/12/2026

`Proposta` = regra sugerida neste documento, a confirmar.

## Escritório e acesso

| ID | Regra | Requisitos |
|---|---|---|
| RN01 | Todo dado operacional pertence a exatamente um escritório (tenant). | RF09 |
| RN02 | Um usuário nunca acessa dados de outro escritório, mesmo manipulando a requisição. Recursos de outro escritório são tratados como inexistentes. | RF09 |
| RN03 | Cada escritório possui um único **Proprietário**, criado no cadastro do escritório. | RF01 |
| RN04 | O Proprietário possui todas as permissões funcionais e as operações exclusivas: alterar o nome do escritório, solicitar backup e exportar dados. *(Transferir a propriedade e excluir o escritório também são reservados a ele, mas não estão implementados no MVP; usuários não são removidos, só desativados, com `USUARIO_DESATIVAR`.)* O grupo Proprietário e as permissões do proprietário não são alterados por ninguém. *(Gerenciar grupos e permissões era exclusivo até 16/12/2026; agora é delegável pela permissão `USUARIO_PERMISSOES_CONFIGURAR`, que nos grupos padrão só o Proprietário tem.)* | RF05–RF07, RF38, RF39 |
| RN05 | Conceder 100% das permissões funcionais a um usuário **não** o torna proprietário. | RF06 |
| RN06 | Permissões efetivas = permissões do grupo + permissões concedidas individualmente − permissões revogadas individualmente. *(Implementada na HU30: quem tem `USUARIO_PERMISSOES_CONFIGURAR` define as exceções, só das permissões que tem e nunca as próprias; valem na próxima renovação da sessão (em até 15 minutos) ou no próximo login (ADR-018); redundantes com o grupo são guardadas; o grupo Proprietário ignora as exceções e o proprietário não as recebe, RN04.)* | RF06, RF07 |
| RN07 | Grupos padrão e personalizados podem ser renomeados e só são excluídos se não tiverem usuários, ativos ou desativados. O grupo Proprietário não pode ser renomeado nem excluído (RN04) e é reservado ao dono do escritório: o proprietário não sai dele e nenhum outro usuário entra nele (HU10). *(Confirmada na HU09; reserva do grupo na HU10)* | RF05 |
| RN08 | Usuário desativado não consegue autenticar; seus registros permanecem. *(Proposta)* | RF04 |
| RN09 | No MVP, todo escritório está no plano **Free**, limitado a **2 usuários ativos**, **50 clientes**, **50 processos** (clientes ativos e desativados, processos em qualquer status: só a exclusão libera vaga) e **1 GB de documentos** (HU33: a soma dos arquivos anexados; excluir documentos libera espaço). Os limites vêm de configuração. Ao atingir um limite, apenas a criação é bloqueada; leitura, edição, desativação e exportação continuam permitidos. | RF01, RF04, RF11, RF12, RF39, RF36 |

## Jurídico

| ID | Regra | Requisitos |
|---|---|---|
| RN10 | Cliente é Pessoa Física (CPF) ou Pessoa Jurídica (CNPJ); o documento é válido e único dentro do escritório. O CNPJ pode ser alfanumérico (IN RFB 2.229/2024). *(Implementada na HU13: dígitos verificadores conferidos e unicidade por `UNIQUE (tenant_id, documento)`, inclusive com clientes desativados.)* | RF11 |
| RN11 | O número CNJ segue o formato `NNNNNNN-DD.AAAA.J.TR.OOOO`, tem dígito verificador válido e é único dentro do escritório. *(Implementada na HU14: dígito verificador módulo 97 da Resolução CNJ 65/2008, segmento e tribunal existentes, tribunal derivado do `J.TR` e unicidade pelo banco, inclusive para desativados.)* | RF12 |
| RN12 | Um processo pode ter múltiplos clientes, partes e advogados responsáveis (não se limita a Cliente → Processo). *(Implementada na HU15: até 50 de cada; nenhum é obrigatório; só cliente e usuário ativos entram, e quem já estava continua se for desativado.)* | RF13, RF14 |
| RN13 | Cliente vinculado a processo não pode ser excluído enquanto o vínculo existir; pode ser desativado. *(Implementada na HU15: vale para processo em qualquer status, `422` `/problemas/cliente-vinculado-a-processo`, com travas `FOR UPDATE`/`FOR SHARE` contra vínculo e exclusão simultâneos.)* | RF11 |
| RN14 | No MVP, movimentações são inseridas manualmente; a integração com tribunais não faz parte do MVP. *(Implementada na HU16: origem sempre `MANUAL`, gravada pelo sistema e fora do corpo da requisição.)* | RF15 |

## Operacional

| ID | Regra | Requisitos |
|---|---|---|
| RN15 | Fluxo de status da atividade: A FAZER → EM ANDAMENTO → CONCLUÍDA; atividade concluída pode ser reaberta e passa para REFAZER, de onde é retomada para EM ANDAMENTO. BLOQUEADA e CANCELADA podem ocorrer a partir de qualquer status não final (A FAZER, EM ANDAMENTO, REFAZER). Ao bloquear, o sistema guarda o status anterior; ao desbloquear, a atividade volta exatamente a esse status. BLOQUEADA também pode ser cancelada. CANCELADA é final. *(Implementada na HU20: uma rota por ação; ação fora do fluxo → `422` `/problemas/transicao-de-status-invalida`; repetir a ação do status atual não muda nada; concluída e cancelada não são editadas nem delegadas.)* | RF20 |
| RN16 | Delegar exige a permissão `ATIVIDADE_DELEGAR`; o responsável deve ser usuário ativo do mesmo escritório. *(Implementada na HU19: nos grupos padrão, a permissão é do Proprietário, do Gerente e do Advogado; responsável inválido → `422` `/problemas/responsavel-nao-delegavel`. Na HU28, delegar a uma equipe do escritório com membro ativo também exige `ATIVIDADE_DELEGAR`; a atividade fica na fila, e um membro a assume sem a permissão.)* | RF19, RF21 |
| RN17 | Atividade delegada gera notificação ao responsável (HU34); delegada só à equipe, a todos os membros ativos. Quem delegou não é notificado. | RF19, RF37 |

## Financeiro

| ID | Regra | Requisitos |
|---|---|---|
| RN18 | Status de conta/parcela: ABERTA, PAGA, ATRASADA, CANCELADA. Fica ATRASADA quando o vencimento passou e não está paga. *(Implementada na HU23: ATRASADA é calculada na leitura, pelo dia de hoje no fuso do escritório; o banco guarda ABERTA, PAGA e CANCELADA)* | RF28, RF29 |
| RN19 | Registrar pagamento de conta a receber gera uma **receita**; de conta a pagar gera uma **despesa**. *(Implementada na HU24; o estorno do pagamento tira o lançamento junto)* | RF26, RF27, RF30 |
| RN20 | A soma dos pagamentos não pode ultrapassar o valor da conta; ao atingir o valor, a conta passa a PAGA. *(Implementada na HU24)* | RF30 |
| RN21 | Conta PAGA ou CANCELADA não pode ser editada nem receber pagamento. *(Implementada nas HU23 e HU24)* | RF28–RF30 |
| RN22 | Valores monetários em reais, com duas casas decimais, nunca em ponto flutuante. *(Proposta)* | RF25–RF30 |

## Dados e auditoria

| ID | Regra | Requisitos |
|---|---|---|
| RN23 | Registros de auditoria são somente inserção: não podem ser alterados nem excluídos. *(Implementada na HU12: sem rota na API, `REVOKE` e gatilhos no banco)* | RF10 |
| RN24 | A auditoria registra usuário, data/hora, ação, entidade, identificador e valores anterior/posterior. *(Implementada na HU12; o cadastro público do escritório não tem usuário, e o registro do proprietário, na mesma operação, identifica quem fez)* | RF10 |
| RN25 | Backup é **manual**, solicitado somente pelo proprietário, e contém todos os dados do escritório; não há backup automático no computador do proprietário. | RF38 |
| RN26 | Exportação é independente do backup e pode ser parcial (clientes, processos, atividades, financeiro, documentos, usuários) ou total, em pacote ZIP. Na HU35, a exportação também é só do proprietário (RN04), em CSV ou JSON, e o arquivo fica disponível por 7 dias, como o do backup; um pedido por vez no escritório. | RF39 |
