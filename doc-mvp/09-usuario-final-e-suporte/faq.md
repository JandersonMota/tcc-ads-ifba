# Perguntas Frequentes (FAQ)

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 28/12/2026

### Outro escritório pode ver meus dados?
Não. Cada escritório é isolado. O sistema verifica o escritório em todas as operações, e o banco de dados possui uma segunda proteção que bloqueia o acesso a dados de outro escritório.

### Quem pode cadastrar usuários e mudar permissões?
O **Proprietário** do escritório e quem receber dele a permissão de cada ação: cadastrar, editar, trocar o grupo, desativar usuários ou configurar permissões.

### Dei todas as permissões a um advogado. Ele virou proprietário?
Não. Backup, exportação e o nome do escritório continuam exclusivos do proprietário, e ninguém altera o grupo Proprietário. Gerenciar grupos e permissões é, por padrão, só do proprietário, mas ele pode delegar com a permissão `USUARIO_PERMISSOES_CONFIGURAR`; quem a recebe só dá ou tira o que tem e não altera as próprias permissões.

### Um usuário saiu do escritório. Excluo a conta?
**Desative** o usuário. Ele perde o acesso, mas o histórico (atividades, auditoria) é preservado.

### Errei a senha várias vezes e o acesso foi bloqueado. E agora?
Depois de 5 tentativas erradas em 15 minutos, o e-mail fica bloqueado por 15 minutos. Espere e tente de novo.

### Por que não consigo ver o menu Financeiro?
Seu grupo não tem a permissão de visualizar o financeiro. Fale com o proprietário.

### Posso cadastrar o mesmo processo duas vezes?
Não no mesmo escritório: o número CNJ é único por escritório.

### Um processo pode ter mais de um cliente?
Sim. Um processo pode ter vários clientes, partes e advogados responsáveis.

### As movimentações são atualizadas automaticamente pelo tribunal?
Ainda não. No MVP elas são registradas manualmente; a integração com tribunais está no roadmap.

### O sistema avisa sobre prazos por WhatsApp?
Não por WhatsApp. O sistema mostra os prazos e as audiências na **Agenda** e no **Painel** e avisa, na central de notificações, quando um prazo ou uma audiência passa a ser seu. Notificações por e-mail, WhatsApp e Telegram estão previstas para versões futuras.

### Como faço backup dos dados do meu escritório?
O proprietário faz em **Configurações → Dados do escritório**. **Fazer backup** gera um ZIP com todos os dados do escritório; **Exportar** gera só os conjuntos escolhidos, em CSV ou JSON. O arquivo fica disponível por 7 dias.

### Esqueci minha senha.
O MVP ainda não troca nem recupera senha, nem pelo proprietário: guarde a sua com cuidado. A recuperação por e-mail está prevista para uma versão futura. Se um usuário da equipe perder a senha, o proprietário pode desativá-lo e cadastrar outro acesso, com outro e-mail.

### O sistema é pago?
No MVP há apenas o plano **Free**. Planos pagos estão previstos no roadmap.

---

## Suporte

| Canal | Uso |
|---|---|
| *Issues* do repositório GitHub `tcc-ads-ifba` | Relatar defeitos e sugestões durante o TCC |

Ao relatar um problema, informe: o que tentou fazer, o que aconteceu, o que esperava, data/hora e captura de tela. **Nunca envie senhas ou dados reais de clientes.**

