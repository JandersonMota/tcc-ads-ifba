# Perguntas Frequentes (FAQ)

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 17/12/2026

### Outro escritório pode ver meus dados?
Não. Cada escritório é isolado. O sistema verifica o escritório em todas as operações, e o banco de dados possui uma segunda proteção que bloqueia o acesso a dados de outro escritório.

### Quem pode cadastrar usuários e mudar permissões?
O **Proprietário** do escritório.

### Dei todas as permissões a um advogado. Ele virou proprietário?
Não. Backup, exportação e exclusão do escritório continuam exclusivos do proprietário, e ninguém altera o grupo Proprietário. Gerenciar grupos e permissões é, por padrão, só do proprietário, mas ele pode delegar com a permissão `USUARIO_PERMISSOES_CONFIGURAR`; quem a recebe só dá ou tira o que tem e não altera as próprias permissões.

### Um usuário saiu do escritório. Excluo a conta?
**Desative** o usuário. Ele perde o acesso, mas o histórico (atividades, auditoria) é preservado.

### Por que não consigo ver o menu Financeiro?
Seu grupo não tem a permissão de visualizar o financeiro. Fale com o proprietário.

### Posso cadastrar o mesmo processo duas vezes?
Não no mesmo escritório: o número CNJ é único por escritório.

### Um processo pode ter mais de um cliente?
Sim. Um processo pode ter vários clientes, partes e advogados responsáveis.

### As movimentações são atualizadas automaticamente pelo tribunal?
Ainda não. No MVP elas são registradas manualmente; a integração com tribunais está no roadmap.

### O sistema avisa sobre prazos por WhatsApp?
Ainda não. Notificações por e-mail, WhatsApp e Telegram estão previstas para versões futuras.

### Como faço backup dos dados do meu escritório?
O backup e a exportação serão feitos pelo proprietário dentro do sistema (funcionalidade prevista). O backup gera uma cópia completa dos dados do seu escritório para download.

### Esqueci minha senha.
No MVP, peça ao proprietário para redefinir sua senha. A recuperação por e-mail está prevista para a V1.

### O sistema é pago?
No MVP há apenas o plano **Free**. Planos pagos estão previstos no roadmap.

---

## Suporte

| Canal | Uso |
|---|---|
| *Issues* do repositório GitHub `tcc-ads-ifba` | Relatar defeitos e sugestões durante o TCC |

Ao relatar um problema, informe: o que tentou fazer, o que aconteceu, o que esperava, data/hora e captura de tela. **Nunca envie senhas ou dados reais de clientes.**

