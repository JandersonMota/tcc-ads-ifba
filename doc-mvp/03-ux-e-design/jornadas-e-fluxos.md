# Jornadas do Usuário e Fluxos

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 10/10/2026

## 1. Fluxo principal do MVP

```
Proprietário cria escritório
        ↓
Cadastra usuários
        ↓
Define grupos/permissões
        ↓
Cadastra cliente
        ↓
Cadastra processo
        ↓
Cria atividade
        ↓
Delega atividade
        ↓
Usuário executa atividade
        ↓
Registra movimentação
        ↓
Controla honorário/receita
        ↓
Consulta informações no dashboard
```

## 2. Jornada – Helena (proprietária) no primeiro dia

| Etapa | Ação | Pensamento/sentimento | Oportunidade de design |
|---|---|---|---|
| Descoberta | Acessa a página de cadastro | "Será que é complicado?" | Cadastro com poucos campos |
| Cadastro | Informa escritório, nome, e-mail, senha | "Rápido." | Validação inline |
| Primeiro acesso | Vê dashboard vazio | "E agora?" | Estado vazio com checklist de primeiros passos |
| Configuração | Cadastra usuários e escolhe grupos | "Quem pode ver o financeiro?" | Grupos padrão prontos; resumo das permissões |
| Uso | Cadastra cliente e processo | "Muitos campos?" | Campos obrigatórios mínimos; demais opcionais |
| Delegação | Cria e delega atividade | "Quero saber se foi feito." | Status visível e filtro por responsável |
| Acompanhamento | Volta ao dashboard | "Agora vejo o escritório." | Indicadores clicáveis levando às listas |

## 3. Fluxos de tarefa

### 3.1 Login
```
Tela de login → informa e-mail/senha → [válido] → Dashboard
                                     → [inválido] → mensagem genérica de erro
                                     → [muitas tentativas] → bloqueio temporário
```

### 3.2 Cadastrar processo
```
Processos → Novo processo → dados do processo → [salvar]
    → Detalhe do processo → aba Envolvidos (clientes, partes, advogados)
                          → aba Movimentações (linha do tempo)
                          → aba Atividades
```

### 3.3 Delegar atividade
```
Atividades → Nova atividade (ou abrir existente) → campo Responsável → salvar
    → atividade aparece em "Minhas atividades" do responsável
    → (desejável) notificação na central
```

### 3.4 Registrar pagamento
```
Financeiro → Contas a receber → selecionar conta → Registrar pagamento
    → data, valor, forma → salvar → saldo atualizado → [quitada] status PAGA
```

### 3.5 Configurar permissões
```
Configurações → Grupos → selecionar grupo → marcar/desmarcar permissões por recurso → salvar
```

## 4. Estados que toda tela deve tratar

- **Carregando** (indicador de progresso).
- **Vazio** (mensagem + ação principal, ex.: "Cadastrar primeiro cliente").
- **Erro** (mensagem compreensível + como resolver).
- **Sem permissão** (ação oculta ou desabilitada; acesso direto mostra mensagem de acesso negado).
