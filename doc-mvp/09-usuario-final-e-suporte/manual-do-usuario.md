# Manual do Usuário

> **Escopo:** MVP (TCC) · **Status:** v1.0 (alinhado às telas implementadas; faltam as capturas de tela) · **Atualizado em:** 28/12/2026

## 1. Primeiros passos

### 1.1 Criar seu escritório
1. Acesse a página **Criar conta**.
2. Informe o **nome do escritório**, **seu nome**, **e-mail** e **senha**.
3. Clique em **Criar conta do escritório**.

Você será o **Proprietário**: tem sempre todas as permissões e as operações que só você faz (alterar o nome do escritório, backup e exportação). O escritório começa no plano **Free**.

**Configurações → Escritório** mostra o nome, o plano e os limites dele; só o proprietário altera o nome.

### 1.2 Entrar e sair
- **Entrar:** e-mail e senha na tela de login.
- **Sair:** menu do seu nome (canto superior direito) → **Sair**.
- Após 5 tentativas com senha errada em 15 minutos, o acesso com aquele e-mail é bloqueado por 15 minutos.
- A senha ainda não pode ser trocada nem recuperada pelo sistema: guarde-a com cuidado.
- Enquanto você usa o sistema, a sessão é renovada sozinha. Depois de 12 horas desde a entrada, é preciso entrar de novo.

### 1.3 Navegar
- **Menu lateral:** Painel, Agenda, Atividades, Clientes, Processos, Financeiro e Configurações. Só aparece o que você pode ver.
- **Busca** (no cabeçalho, ou tecla `/`): encontra clientes e processos.
- **Sino:** notificações e quantas você ainda não leu.
- **Seu nome → Meu perfil:** seus dados, o que você pode fazer e as preferências (tema claro, escuro ou automático, tabelas compactas e atalhos de teclado). Os atalhos aparecem com a tecla `?`.

## 2. Equipe e permissões *(Proprietário, ou quem tiver a permissão de cada ação)*

### 2.1 Cadastrar usuários
**Configurações → Usuários → Novo usuário**: informe nome, e-mail, senha inicial e **grupo**. O grupo **Proprietário** não aparece como opção: ele é só seu. No plano Free, o escritório tem no máximo **2 usuários ativos**, contando você.

Cada ação tem a sua permissão, que você pode dar a outros grupos: cadastrar, editar, trocar o grupo e desativar/reativar usuários.

Para impedir o acesso de alguém, use **Desativar**. A pessoa sai do sistema na hora, e o histórico dela é mantido. **Reativar** devolve o acesso, se o plano tiver vaga. Você não pode desativar a si mesmo.

### 2.2 Grupos
Grupos padrão: **Proprietário, Gerente, Advogado, Estagiário, Usuário**. Você também pode criar grupos personalizados.

**Configurações → Grupos e permissões →** escolha o grupo e marque as permissões por recurso (visualizar, criar, editar, excluir, delegar…). Os usuários do grupo recebem as permissões novas em até 15 minutos, quando a sessão se renova, ou no próximo login.

Você pode delegar essa configuração com a permissão **configurar permissões**. Quem a recebe só dá ou tira dos grupos as permissões que ele mesmo tem, e não mexe nas próprias permissões.

Qualquer grupo pode ser renomeado ou excluído, menos o Proprietário. Um grupo só é excluído quando não tem usuários, nem mesmo desativados.

> Dar todas as permissões a um usuário não o transforma em proprietário.

### 2.3 Trocar o grupo de um usuário
**Configurações → Usuários →** escolha o usuário **→ Trocar grupo**, selecione o novo grupo e salve. As permissões do grupo novo valem em até 15 minutos ou no próximo login da pessoa.

- Você continua sempre no grupo **Proprietário**, e ninguém mais pode ser colocado nele.
- Quem tem a permissão de trocar o grupo troca o grupo dos outros, mas não o próprio.

### 2.4 Permissões individuais *(Proprietário, ou quem tiver a permissão de configurar permissões)*
**Configurações → Usuários →** escolha o usuário **→ Permissões**. A tela mostra o que vem do grupo e permite **conceder** permissões a mais ou **revogar** permissões do grupo só para essa pessoa (ex.: Maria, Gerente, sem excluir processos; João, Usuário, vendo o financeiro). Valem em até 15 minutos ou no próximo login da pessoa.

- A exceção fica guardada mesmo que o grupo já dê (ou não dê) a permissão, e continua valendo se a pessoa mudar de grupo.
- Você, como proprietário, tem sempre todas as permissões e não recebe exceções.
- Quem configura sem ser o proprietário só concede ou revoga o que tem e não altera as próprias exceções.

## 3. Clientes
**Clientes → Novo cliente**: escolha **Pessoa Física** (CPF) ou **Pessoa Jurídica** (CNPJ) e preencha os dados.
A ficha do cliente tem as abas **Dados**, **Processos**, **Financeiro** e **Documentos**. Ali também dá para editar, desativar, reativar e excluir.

O plano Free aceita **50 clientes** e **50 processos**, contando os desativados. Perto do limite, a lista mostra um aviso.

## 4. Processos
1. **Processos → Novo processo**.
2. Informe o **número CNJ** (`NNNNNNN-DD.AAAA.J.TR.OOOO`), o único dado obrigatório: o tribunal é identificado pelo próprio número. Comarca, vara, classe, assunto, valor da causa e data de distribuição podem ser preenchidos depois. O processo começa **Ativo** e pode ser suspenso, desativado e reativado.
3. Na aba **Envolvidos**, vincule clientes, partes (polo ativo/passivo/terceiro) e advogados responsáveis.
4. Na aba **Movimentações**, registre os andamentos; eles aparecem em linha do tempo.
5. Na aba **Prazos e audiências**, cadastre prazos (data final, prioridade e responsável) e audiências (tipo, data, hora e local). Use **Cumprir** no prazo e **Marcar como realizada** na audiência; os dois também podem ser cancelados e reabertos. Para agendar, o processo precisa estar ativo.
6. As abas **Atividades**, **Financeiro** e **Documentos** mostram o que está ligado ao processo.

### 4.1 Agenda
**Agenda** reúne os prazos vencidos e os prazos e audiências dos próximos 7 dias, de todos os processos.

## 5. Atividades
- **Criar:** Atividades → Nova atividade (título, descrição, prioridade, prazo, cliente/processo).
- **Delegar** *(exige permissão de delegar)*: ao criar, use **Criar e delegar…**; numa atividade existente, **Delegar…**. Escolha **uma pessoa** ou **uma equipe**. Sem delegar, a atividade fica com quem a criou.
- **Andamento:** mude o status: A fazer → Em andamento → Concluída (também: Bloqueada, Cancelada). Concluídas podem ser reabertas e passam para Refazer. Ao desbloquear, a atividade volta ao status em que estava.
- **Minhas:** lista do que está com você, com filtros por status e prioridade.
- **Todas:** quadro com as atividades do escritório por status (A fazer, Em andamento, Refazer, Bloqueada e Concluída). As canceladas não aparecem no quadro.

### 5.1 Equipes
- **Montar equipes** *(Proprietário e Gerente, ou quem tiver as permissões de criar, editar, excluir equipes e definir os membros)*: Configurações → Equipes → **Nova equipe** (ex.: Equipe Trabalhista), com os membros. Só entram usuários ativos; quem for desativado depois continua na lista, marcado como inativo.
- **Delegar à equipe:** em **Delegar…**, escolha **Uma equipe**. A atividade vai para a **fila da equipe**, sem responsável. Também dá para escolher a equipe e um membro dela.
- **Assumir:** em **Fila das minhas equipes**, qualquer membro clica em **Assumir** e passa a ser o responsável (não precisa da permissão de delegar). Depois de assumida, só quem pode delegar a passa para outra pessoa.
- Uma equipe com atividades na fila não pode ser excluída: delegue-as ou peça que um membro as assuma antes.

### 5.2 Comentários e histórico
- **Comentar:** no detalhe da atividade, aba **Comentários** → escreva e envie. Quem vê a atividade pode comentar, mesmo depois de concluída ou cancelada. O comentário não pode ser editado nem apagado: revise antes de enviar.
- **Histórico:** aba **Histórico** do detalhe da atividade, com cada mudança (criação, edição, delegação, status, comentários), quem fez, quando e o antes/depois. Uma mudança recente pode levar alguns segundos para aparecer.

## 6. Financeiro
| Aba | Para quê |
|---|---|
| A receber | Valores que o escritório vai receber |
| A pagar | Obrigações do escritório |
| Honorários | Valores cobrados de um cliente/processo |
| Contratos | Acordos com os clientes e os honorários ligados a eles |
| Caixa | Receitas e despesas realizadas |
| Relatórios | Fluxo de caixa, por categoria e por centro de custo |

**Registrar pagamento:** abra a conta → **Registrar recebimento** (a receber) ou **Registrar pagamento** (a pagar) → data, valor, forma. Pode ser parcial, e **Estornar** desfaz um pagamento lançado por engano. Quando o valor total é pago, a conta fica **PAGA** e a receita/despesa é gerada. Contas vencidas e não pagas aparecem como **ATRASADA**.

### 6.1 Categorias e centros de custo
- **Cadastrar:** Configurações → Categorias e centros de custo: categorias de receita (ex.: Honorários) ou de despesa (ex.: Aluguel) e centros de custo (ex.: Trabalhista, Cível). O tipo da categoria não muda depois de criada.
- **Classificar:** ao registrar ou editar uma conta, receita ou despesa, escolha a categoria e o centro de custo (opcionais). A receita ou despesa gerada por um pagamento já vem com a classificação da conta.
- **Corrigir a classificação de uma conta paga:** no detalhe da conta, **Classificar**. Funciona em qualquer situação, e as receitas ou despesas dela acompanham.
- Filtre as listas por categoria e centro de custo. Uma categoria ou um centro de custo em uso não pode ser excluído: renomeie-o ou reclassifique os registros antes.

### 6.2 Parcelamentos
- **Parcelar:** em A receber (ou A pagar) → nova conta → informe em **Parcelas** mais de uma → cliente (e, se quiser, o honorário) ou fornecedor, descrição, valor total, quantidade de parcelas (2 a 120) e o primeiro vencimento. As demais parcelas vencem no mesmo dia dos meses seguintes (num mês mais curto, no último dia). Se o valor não dividir em centavos exatos, a diferença fica na primeira parcela.
- Cada parcela aparece nas contas como "Descrição (2/3)" e é recebida, editada (valor, vencimento) e cancelada como qualquer conta. O cliente e o honorário da parcela não mudam.
- **Excluir:** uma parcela não é excluída sozinha; abra o parcelamento e exclua-o inteiro. Se alguma parcela já tiver pagamento, estorne-o antes. Para desistir só de uma parcela, cancele-a.

### 6.3 Contratos
- **Registrar:** Financeiro → Contratos → **Novo contrato** → cliente (e, se quiser, o processo), objeto, valor combinado, início e, se houver, o fim da vigência. O contrato começa **vigente**.
- **Honorários do contrato:** ao registrar ou editar um honorário, escolha o contrato (vigente, do mesmo cliente e, se o contrato tiver processo, do mesmo processo). A soma dos honorários não passa do valor do contrato; o detalhe do contrato mostra quanto já foi usado e quanto ainda cabe. Para tirar um honorário do contrato, edite-o sem contrato.
- **Situação:** **Encerrar** quando o serviço terminar, **Cancelar** se o contrato for desfeito e **Reabrir** para voltar a vigente. Encerrado ou cancelado não é editado e não recebe honorários novos (os que já estavam continuam). Um contrato vigente com o fim já passado aparece como **vencido**: encerre-o ou edite o fim.
- **Excluir:** só o contrato sem honorários. Cliente ou processo com contrato não é excluído; desative-o.

### 6.4 Relatórios
- **Fluxo de caixa:** Financeiro → Relatórios → **Fluxo de caixa** → período e agrupamento (por mês ou por dia). Cada linha mostra o que entrou e saiu (receitas e despesas, inclusive as dos pagamentos de contas), o saldo e o saldo acumulado desde antes do período; e o que ainda falta receber e pagar das contas em aberto que vencem ali, com o **saldo projetado** (o caixa se tudo for recebido e pago em dia).
- **Por categoria e por centro de custo:** veja quanto entrou e saiu no período em cada categoria (com o percentual de cada uma) e em cada centro de custo (com o resultado). O que não foi classificado aparece como "Sem categoria" ou "Sem centro de custo".
- **Exportar:** em qualquer relatório, **Exportar CSV** baixa um arquivo que abre direto no Excel ou no LibreOffice, com acentos e valores em reais.

## 7. Painel
É a tela inicial. Mostra clientes ativos, processos por situação, atividades pendentes (do escritório e suas), prazos das atividades, a **agenda** com os prazos processuais e as audiências dos próximos 7 dias, as suas próximas atividades e, para quem vê o financeiro, receitas, despesas e contas a receber e a pagar do mês (ou do período escolhido), com as contas atrasadas ou vencendo.

## 8. Auditoria *(Proprietário, ou quem tiver a permissão de ver a auditoria)*
**Configurações → Auditoria**: consulte quem fez cada alteração, quando, e os valores antes/depois. Filtre por usuário, entidade e período.

## 9. Documentos
Anexe arquivos a um **cliente**, **processo**, **atividade** ou **contrato** (por exemplo, a procuração, a petição protocolada ou o contrato assinado), na aba **Documentos** de cada um.
- **Anexar:** **Anexar documento** → escolha o arquivo e, se quiser, uma descrição. Aceita PDF, imagens (JPG, PNG, WEBP, HEIC), Word, Excel, PowerPoint, OpenDocument, RTF, TXT, CSV, ZIP e assinatura digital (P7S), com até 25 MB. Um arquivo de outro tipo ou renomeado (um programa com nome de PDF, por exemplo) é recusado.
- **Baixar:** clique no documento; ele é baixado com o nome original. A lista mostra quem anexou, quando e o tamanho.
- **Excluir:** remove o documento e o arquivo. Excluído o cliente, o processo, a atividade ou o contrato, os documentos dele saem junto.
- **Espaço:** os documentos do escritório somam até 1 GB no plano Free; perto do limite, exclua o que não precisa mais.
- **Quem pode:** quem vê o cliente, o processo, a atividade ou o contrato vê e baixa os documentos dele; quem pode editá-lo anexa e exclui.

## 10. Notificações
A central de notificações mostra os avisos para você, do mais recente, e quantos você ainda não leu. Você é avisado quando:
- uma atividade é delegada a você, ou entra na fila de uma equipe sua (para alguém assumir);
- alguém comenta uma atividade sua;
- um prazo ou uma audiência de processo passa a ser seu, ou uma audiência sua muda de data ou hora.

Quem fez a ação não é avisado. Clique na notificação para abrir a atividade ou o processo. **Marcar como lida** (uma ou **todas**) tira do contador; **Excluir** tira da lista. As lidas há mais de 90 dias somem sozinhas, e as de uma atividade ou processo excluído saem junto.

## 11. Backup e exportação *(Proprietário)*
**Configurações → Dados do escritório**: leve uma cópia dos dados do escritório para fora do sistema.
- **Backup completo:** **Fazer backup** gera um arquivo ZIP com todos os dados do escritório (equipe, clientes, processos, atividades, financeiro, documentos com os arquivos e auditoria), em JSON. Guarde-o em local seguro: ele tem dados pessoais dos clientes.
- **Exportação:** escolha o que exportar (por exemplo, só clientes e processos) e o formato: **CSV**, para abrir no Excel ou no LibreOffice, ou **JSON**, para outro sistema.
- **Acompanhar e baixar:** o pedido aparece na lista como pendente e é gerado em segundo plano; atualize a página até ficar **Concluído** e clique em **Baixar**. Um pedido por vez: espere o atual terminar para pedir outro.
- **Prazo:** o arquivo fica disponível por 7 dias e depois é apagado; peça outro quando precisar. Se a geração falhar, peça de novo.
- **Conferência:** o arquivo `manifesto.json`, dentro do ZIP, lista cada arquivo com o tamanho e o código SHA-256, para conferir que nada foi alterado.
- **Não entram:** senhas (nem cifradas) e notificações. Restaurar um backup no sistema ainda não é possível.
- **Quem pode:** só o proprietário. Pedir e baixar ficam registrados na auditoria.
