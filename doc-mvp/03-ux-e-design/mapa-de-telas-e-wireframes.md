# Mapa de Telas e Wireframes

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 28/12/2026

Wireframes de baixa fidelidade, do início do projeto. As telas implementadas e o inventário atualizado ficam no repositório do frontend (`tcc-frontend-ads-ifba`, `docs/ux-ui/05-telas` e `10-inventario-de-telas.md`).

## 1. Mapa do site

```
Público
├── Entrar
└── Criar conta (cadastro do escritório)

Área autenticada
├── Painel
├── Agenda (prazos e audiências: vencidos e próximos 7 dias)
├── Atividades
│   ├── Minhas
│   ├── Fila das minhas equipes
│   ├── Todas (quadro por status)
│   ├── Nova / Editar
│   └── Detalhe (comentários, histórico, documentos)
├── Clientes
│   ├── Lista
│   ├── Novo / Editar
│   └── Ficha (dados, processos, financeiro, documentos)
├── Processos
│   ├── Lista
│   ├── Novo / Editar
│   └── Ficha (resumo, envolvidos, movimentações, prazos e audiências,
│              atividades, financeiro, documentos)
├── Financeiro
│   ├── A receber
│   ├── A pagar
│   ├── Honorários
│   ├── Contratos
│   ├── Caixa (receitas e despesas)
│   └── Relatórios
├── Configurações
│   ├── Escritório
│   ├── Usuários (lista, novo, ficha com dados e permissões)
│   ├── Grupos e permissões
│   ├── Equipes
│   ├── Categorias e centros de custo
│   ├── Auditoria
│   └── Dados do escritório (backup e exportação; só o proprietário)
└── No cabeçalho: busca global, Notificações, Meu perfil
```

Cada item do menu aparece conforme a permissão do usuário. Estrutura do frontend correspondente (`src/app`): `api`, `nucleo`, `compartilhado`, `autenticacao`, `painel`, `agenda`, `clientes`, `processos`, `atividades`, `financeiro`, `notificacoes`, `perfil`, `configuracoes`.

> Os desenhos das seções 2 a 7 são os wireframes originais, mantidos como registro do projeto. Diferenças das telas implementadas: o cabeçalho mostra a marca, a busca, o sino e o usuário, e o nome do escritório fica em Configurações → Escritório; o menu tem também Agenda, e os itens de Configurações ficam abertos nele; o quadro de atividades tem ainda a coluna BLOQUEADA; a ficha do processo tem mais abas.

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
