# Mapa de Telas e Wireframes

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 17/12/2026

Wireframes de baixa fidelidade, do início do projeto. As telas implementadas e o inventário atualizado ficam no repositório do frontend (`tcc-frontend-ads-ifba`, `docs/ux-ui/05-telas` e `10-inventario-de-telas.md`).

## 1. Mapa do site

```
Público
├── Cadastro do escritório
└── Login

Área autenticada
├── Dashboard
├── Clientes
│   ├── Lista
│   ├── Novo / Editar
│   └── Detalhe (dados, processos, financeiro)
├── Processos
│   ├── Lista
│   ├── Novo / Editar
│   └── Detalhe (dados, envolvidos, movimentações, atividades, [prazos/audiências])
├── Atividades
│   ├── Minhas atividades
│   ├── Todas (quadro / lista)
│   └── Detalhe (dados, [comentários], [histórico])
├── Financeiro
│   ├── Contas a receber
│   ├── Contas a pagar
│   ├── Receitas
│   ├── Despesas
│   └── Honorários
├── Configurações (proprietário)
│   ├── Usuários
│   ├── Grupos e permissões
│   ├── Escritório
│   ├── Auditoria
│   └── [Backup e exportação]
└── [Notificações]

[ ] = desejável
```

Estrutura do frontend correspondente: `nucleo`, `compartilhado`, `autenticacao`, `painel`, `clientes`, `processos`, `atividades`, `financeiro`, `documentos`, `notificacoes`, `usuarios`, `permissoes`, `configuracoes`.

## 2. Layout base

```
┌──────────────────────────────────────────────────────────────┐
│ LOGO   Escritório Silva & Associados         🔔  Helena ▾   │
├────────────┬─────────────────────────────────────────────────┤
│ Dashboard  │                                                 │
│ Clientes   │              CONTEÚDO DA PÁGINA                 │
│ Processos  │                                                 │
│ Atividades │                                                 │
│ Financeiro │                                                 │
│ ────────── │                                                 │
│ Config.    │                                                 │
└────────────┴─────────────────────────────────────────────────┘
```
Itens do menu aparecem conforme as permissões do usuário.

## 3. Dashboard

```
┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐
│ CLIENTES  │ │ PROCESSOS │ │ ATIVIDADES│ │  PRAZOS   │
│    87     │ │ ATIVOS 142│ │ PENDENT.13│ │ PRÓXIMOS 8│
└───────────┘ └───────────┘ └───────────┘ └───────────┘
┌───────────┐ ┌───────────┐ ┌───────────┐ ┌───────────┐
│ RECEITAS  │ │ DESPESAS  │ │ A RECEBER │ │  A PAGAR  │
│ R$ XX.XXX │ │ R$ XX.XXX │ │ R$ XX.XXX │ │ R$ XX.XXX │
└───────────┘ └───────────┘ └───────────┘ └───────────┘
┌─────────────────────────────┐ ┌────────────────────────────┐
│ Minhas atividades           │ │ Contas vencendo/atrasadas  │
│ • Petição inicial – Alta    │ │ • João – R$ 2.000 – 20/10  │
│ • Revisar contrato – Média  │ │ • Aluguel – R$ 3.500 – 25/10│
└─────────────────────────────┘ └────────────────────────────┘
```
Indicadores financeiros visíveis apenas com `FINANCEIRO_VISUALIZAR`.

## 4. Lista de processos

```
Processos                                        [+ Novo processo]
┌──────────────────────────────────────────────────────────────┐
│ 🔍 Buscar por número CNJ ou cliente     Status [Todos ▾]     │
├──────────────────────────┬───────────────┬──────────┬────────┤
│ Número CNJ               │ Cliente(s)    │ Tribunal │ Status │
├──────────────────────────┼───────────────┼──────────┼────────┤
│ 0001234-91.2026.8.05.0001│ João Souza    │ TJBA     │ Ativo  │
│ 0009876-36.2025.5.05.0002│ Empresa X Ltda│ TRT5     │ Suspenso│
└──────────────────────────┴───────────────┴──────────┴────────┘
                                             ◀ 1 2 3 ▶
```

## 5. Detalhe do processo

```
Processo 0001234-91.2026.8.05.0001                [Editar]
TJBA · 1ª Vara Cível · Comarca de Salvador · Status: Ativo
[ Dados ] [ Envolvidos ] [ Movimentações ] [ Atividades ]
──────────────────────────────────────────────────────────
Movimentações                            [+ Movimentação]
● 20/08/2026  Sentença publicada
● 18/08/2026  Conclusos para sentença
● 15/08/2026  Petição protocolada
```

## 6. Atividades (quadro)

```
A FAZER        EM ANDAMENTO    REFAZER        CONCLUÍDA
┌──────────┐   ┌──────────┐    ┌──────────┐   ┌──────────┐
│Petição   │   │Contestação│   │Recurso   │   │Cálculo   │
│● Alta    │   │● Média   │    │● Alta    │   │● Baixa   │
│👤 Lucas  │   │👤 Rafael │    │👤 Helena │   │👤 Lucas  │
│📅 22/10  │   │📅 25/10  │    │📅 21/10  │   │          │
└──────────┘   └──────────┘    └──────────┘   └──────────┘
```
Visão alternativa em lista com filtros (responsável, status, prioridade, processo).

## 7. Grupos e permissões

```
Grupo: Gerente                                         [Salvar]
┌──────────────┬───────────┬───────┬────────┬─────────┬────────┐
│ Recurso      │ Visualizar│ Criar │ Editar │ Excluir │ Outras │
├──────────────┼───────────┼───────┼────────┼─────────┼────────┤
│ Clientes     │    ☑      │  ☑    │   ☑    │   ☐     │        │
│ Processos    │    ☑      │  ☑    │   ☑    │   ☐     │        │
│ Atividades   │    ☑      │  ☑    │   ☑    │   ☐     │☑ Delegar│
│ Financeiro   │    ☑      │  ☑    │   ☑    │   ☐     │☑ Pagam. │
└──────────────┴───────────┴───────┴────────┴─────────┴────────┘
```
