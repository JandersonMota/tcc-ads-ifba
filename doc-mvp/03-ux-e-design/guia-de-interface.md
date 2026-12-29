# Guia de Interface (Design System)

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 28/12/2026

> Este guia define princípios e padrões independentes de tecnologia. O frontend foi decidido em 04/12/2026: **Angular 22 + Angular Material 22**, no repositório `tcc-frontend-ads-ifba`. Os tokens, os componentes concretos e as telas estão na documentação de UX/UI desse repositório (`docs/ux-ui`: design system, padrões de interação, acessibilidade, microcopy, inventário de telas), que prevalece sobre este guia nos detalhes.

## 1. Princípios

1. **Simplicidade primeiro:** o problema central é que as ferramentas jurídicas não são intuitivas. Cada tela tem uma ação principal clara.
2. **Poucos campos obrigatórios:** pedir o mínimo para salvar; o restante é opcional e editável depois.
3. **Contexto sempre visível:** no detalhe de processo/cliente, mostrar o que está vinculado (atividades, financeiro).
4. **Permissão reflete na interface:** ações sem permissão não aparecem; o backend continua sendo a garantia.
5. **Inspiração em gestão de trabalho** (estilo Jira Service Management) para atividades: quadro por status, prioridade e responsável.

## 2. Padrões visuais

| Elemento | Padrão |
|---|---|
| Cores semânticas | Primária (ações), sucesso, alerta, erro, neutros. Valores definidos no design system do frontend (`tcc-frontend-ads-ifba/docs/ux-ui/03-design-system.md`: tokens `--jd-*`, contraste WCAG conferido, tema claro e escuro) |
| Prioridade | Alta (vermelho), Média (amarelo), Baixa (cinza/azul), sempre com texto além da cor |
| Status de conta | ABERTA, PAGA, ATRASADA, CANCELADA como *badges* |
| Tipografia | Uma família sem serifa; escala de 4 a 5 tamanhos |
| Espaçamento | Escala em múltiplos de 4 px |
| Tema | Claro, escuro ou automático (segue o sistema), escolhido em Meu perfil |

## 3. Formatos brasileiros

| Dado | Formato |
|---|---|
| Data | `dd/mm/aaaa` |
| Data e hora | `dd/mm/aaaa hh:mm` |
| Moeda | `R$ 1.234,56` |
| CPF | `000.000.000-00` |
| CNPJ | `00.000.000/0000-00` |
| Número CNJ | `NNNNNNN-DD.AAAA.J.TR.OOOO` |
| Telefone | `(00) 00000-0000` |

Campos com máscara e validação no cliente; validação definitiva no backend.

## 4. Componentes

| Componente | Uso |
|---|---|
| Tabela com busca, filtros e paginação | Listas de clientes, processos, contas |
| Formulário com validação inline | Cadastros |
| Abas | Detalhe de processo e cliente |
| Linha do tempo | Movimentações |
| Quadro (kanban) | Atividades por status |
| Cartão de indicador | Dashboard |
| *Badge* | Status e prioridade |
| Busca global no cabeçalho | Clientes e processos (atalho `/`) |
| Diálogo de confirmação | Exclusões e ações irreversíveis |
| *Toast* | Confirmação de sucesso/erro |

## 5. Mensagens

- Linguagem simples, sem jargão técnico. Ex.: "Não foi possível salvar o processo: o número CNJ já está cadastrado."
- Login com erro: mensagem genérica ("E-mail ou senha inválidos").
- Recurso inexistente ou de outro escritório: "Registro não encontrado."

## 6. Acessibilidade

- Seguir **WCAG 2.1 nível AA** como referência.
- Contraste mínimo 4,5:1 para texto.
- Navegação completa por teclado e foco visível.
- Rótulos em todos os campos; erros associados ao campo.
- Não usar apenas cor para transmitir informação.

## 7. Responsividade

Prioridade para desktop (uso no escritório); layout funcional em tablet e celular para consulta (dashboard, minhas atividades).
