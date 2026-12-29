# Diagramas UML

> **Escopo:** MVP (TCC) · **Status:** v1.0 (alinhado ao código implementado) · **Atualizado em:** 28/12/2026
> **Fontes:** [README do repositório](../../README.md) · [Documento de Requisitos](../02-requisitos-e-backlog/documento-de-requisitos.md) · [Regras de Negócio](../02-requisitos-e-backlog/regras-de-negocio.md) · [Documento de Arquitetura](documento-de-arquitetura.md) · [Modelo de Dados](modelo-de-dados.md) · [Especificação da API](especificacao-da-api.md) · [Matriz de Permissões](../10-seguranca-e-conformidade/matriz-de-permissoes.md) · [Padrões de Código](../07-codigo-e-desenvolvimento/padroes-de-codigo.md)

Os diagramas usam **Mermaid** (renderizado pelo GitHub e pelo IntelliJ). Nomes de classes, eventos e permissões seguem o [Glossário](../01-concepcao-e-negocio/glossario.md) e os [Padrões de Código](../07-codigo-e-desenvolvimento/padroes-de-codigo.md).

Legenda usada nos diagramas: **(des.)** = funcionalidade desejável (todas implementadas; prazos e audiências classificados como desejáveis em 01/12/2026, HU27).

## Índice

1. [Diagrama de casos de uso](#1-diagrama-de-casos-de-uso)
2. [Diagrama de pacotes (módulos)](#2-diagrama-de-pacotes-módulos)
3. [Diagrama de classes – arquitetura hexagonal de um módulo](#3-diagrama-de-classes--arquitetura-hexagonal-de-um-módulo)
4. [Diagramas de classes – domínio](#4-diagramas-de-classes--domínio)
5. [Diagramas de estados](#5-diagramas-de-estados)
6. [Diagramas de sequência](#6-diagramas-de-sequência)
7. [Diagrama de atividades – fluxo principal do MVP](#7-diagrama-de-atividades--fluxo-principal-do-mvp)
8. [Diagrama de implantação](#8-diagrama-de-implantação)

---

## 1. Diagrama de casos de uso

Atores:

| Ator | Descrição |
|---|---|
| Visitante | Pessoa não autenticada (cadastro e login). |
| Usuário do escritório | Gerente, Advogado, Estagiário ou Usuário. Cada caso de uso exige a permissão correspondente (ex.: `PROCESSO_CRIAR`), conforme a [Matriz de Permissões](../10-seguranca-e-conformidade/matriz-de-permissoes.md). |
| Proprietário | Especialização do usuário do escritório: possui todas as permissões funcionais e as operações exclusivas (RN04): backup, exportação e nome do escritório. Grupos, permissões e auditoria também são dele por padrão, mas podem ser delegados por permissão (`USUARIO_PERMISSOES_CONFIGURAR`, `AUDITORIA_VISUALIZAR`). |

```mermaid
flowchart LR
    visitante(["👤 Visitante"])
    usuario(["👤 Usuário do escritório"])
    proprietario(["👤 Proprietário"])

    proprietario -.->|"generalização"| usuario

    subgraph sistema["Sistema de Gestão Jurídica SaaS"]
        direction TB
        subgraph seg["Segurança e administração"]
            UC01(["RF01 Cadastrar escritório"])
            UC02(["RF02 Autenticar"])
            UC03(["RF03 Encerrar sessão"])
            UC04(["RF04 Gerenciar usuários"])
            UC05(["RF05 Gerenciar grupos"])
            UC06(["RF06 Configurar permissões do grupo"])
            UC07(["RF07 Conceder/revogar permissão individual (des.)"])
            UC10(["RF10 Consultar auditoria"])
        end
        subgraph jur["Gestão jurídica"]
            UC11(["RF11 Gerenciar clientes"])
            UC12(["RF12 Gerenciar processos"])
            UC13(["RF13 Vincular clientes ao processo"])
            UC14(["RF14 Gerenciar partes"])
            UC15(["RF15 Registrar movimentação"])
            UC16(["RF16 Gerenciar prazos (des.)"])
            UC17(["RF17 Gerenciar audiências (des.)"])
        end
        subgraph ope["Gestão operacional"]
            UC18(["RF18 Gerenciar atividades"])
            UC19(["RF19 Delegar atividade"])
            UC20(["RF20 Alterar status da atividade"])
            UC21(["RF21 Gerenciar equipes (des.)"])
            UC22(["RF22 Comentar atividade (des.)"])
            UC23(["RF23 Consultar histórico da atividade (des.)"])
            UC24(["RF24 Consultar dashboard"])
        end
        subgraph fin["Gestão financeira"]
            UC25(["RF25 Registrar honorário"])
            UC26(["RF26/27 Registrar receita/despesa"])
            UC28(["RF28/29 Gerenciar contas a receber/pagar"])
            UC30(["RF30 Registrar pagamento"])
            UC31(["RF31 Gerenciar contratos (des.)"])
            UC32(["RF32/33 Gerenciar categorias e centros de custo (des.)"])
            UC34(["RF34 Emitir relatórios financeiros (des.)"])
            UC35(["RF35 Parcelar contas (des.)"])
        end
        subgraph out["Outros"]
            UC36(["RF36 Anexar documentos (des.)"])
            UC37(["RF37 Consultar notificações (des.)"])
            UC38(["RF38 Gerar backup do escritório (des.)"])
            UC39(["RF39 Exportar dados (des.)"])
        end
    end

    visitante --- UC01
    visitante --- UC02

    usuario --- UC03
    usuario --- UC04
    usuario --- UC11
    usuario --- UC12
    usuario --- UC13
    usuario --- UC14
    usuario --- UC15
    usuario --- UC16
    usuario --- UC17
    usuario --- UC18
    usuario --- UC19
    usuario --- UC20
    usuario --- UC21
    usuario --- UC22
    usuario --- UC23
    usuario --- UC24
    usuario --- UC25
    usuario --- UC26
    usuario --- UC28
    usuario --- UC30
    usuario --- UC31
    usuario --- UC32
    usuario --- UC34
    usuario --- UC35
    usuario --- UC36
    usuario --- UC37

    usuario --- UC05
    usuario --- UC06
    usuario --- UC07
    usuario --- UC10
    proprietario --- UC38
    proprietario --- UC39

    UC30 -.->|"«include» gerar receita/despesa (RN19)"| UC26
    UC19 -.->|"«extend» notificar responsável (RN17)"| UC37
    UC13 -.->|"«include»"| UC12
    UC14 -.->|"«include»"| UC12
    UC15 -.->|"«include»"| UC12
```

> Toda operação de negócio verifica a permissão (RF08) e o isolamento por escritório (RF09); por serem transversais, não aparecem como casos de uso separados.

---

## 2. Diagrama de pacotes (módulos)

Monólito modular com Spring Modulith. Setas contínuas = chamada síncrona pela **API pública** do módulo; setas tracejadas = **eventos de domínio** (Event Publication Registry).

```mermaid
flowchart TB
    subgraph backend["«monólito modular» Aplicação backend"]
        compartilhado["«módulo» compartilhado<br/>TenantContext, tipos base, exceções"]

        identidade["«módulo» identidade<br/>cadastro, login, JWT"]
        escritorio["«módulo» escritorio<br/>DDD completo"]
        autorizacao["«módulo» autorizacao<br/>DDD completo"]
        cliente["«módulo» cliente<br/>simplificado"]
        processo["«módulo» processo<br/>DDD completo"]
        atividade["«módulo» atividade<br/>DDD completo"]
        financeiro["«módulo» financeiro<br/>DDD completo"]
        documento["«módulo» documento (des.)"]
        notificacao["«módulo» notificacao (des.)"]
        auditoria["«módulo» auditoria"]
        portabilidade["«módulo» portabilidade (des.)"]
        painel["«módulo» painel<br/>dashboard, só leitura"]
    end

    identidade -->|"EscritorioApi"| escritorio
    identidade -->|"AutorizacaoApi"| autorizacao
    cliente -->|"EscritorioApi"| escritorio
    processo -->|"EscritorioApi"| escritorio
    processo -->|"ClienteApi"| cliente
    processo -->|"IdentidadeApi"| identidade
    atividade -->|"ClienteApi"| cliente
    atividade -->|"ProcessoApi"| processo
    atividade -->|"IdentidadeApi"| identidade
    financeiro -->|"ClienteApi"| cliente
    financeiro -->|"ProcessoApi"| processo
    documento -->|"API pública do dono"| cliente
    documento --> processo
    documento --> atividade
    documento --> financeiro
    documento -->|"EscritorioApi"| escritorio
    notificacao -->|"AtividadeApi"| atividade
    notificacao -->|"ProcessoApi"| processo
    notificacao -->|"IdentidadeApi"| identidade
    auditoria -->|"AtividadeApi (histórico)"| atividade
    painel -->|"ClienteApi"| cliente
    painel -->|"ProcessoApi"| processo
    painel -->|"AtividadeApi"| atividade
    painel -->|"FinanceiroApi"| financeiro

    atividade -.->|"AtividadeDelegadaEvent, AtividadeComentadaEvent"| notificacao
    processo -.->|"eventos de prazos e audiências"| notificacao
    escritorio -.->|"eventos de domínio"| auditoria
    identidade -.-> auditoria
    autorizacao -.-> auditoria
    cliente -.-> auditoria
    processo -.-> auditoria
    atividade -.-> auditoria
    financeiro -.->|"PagamentoRegistradoEvent e outros"| auditoria
    documento -.-> auditoria
    portabilidade -.->|"PortabilidadeSolicitadaEvent"| auditoria
```

> Todos os módulos dependem de `compartilhado` (setas omitidas). Portas implementadas por outro módulo, sem inverter a dependência: `MembrosDoGrupo` (declarada em `autorizacao`, implementada pela `identidade`), `VinculosDoCliente` (`cliente` ← `processo`) e `VinculosFinanceirosDoCliente`/`VinculosFinanceirosDoProcesso` (`cliente`/`processo` ← `financeiro`). A `portabilidade` não depende de nenhum módulo: cada um implementa a `FonteDeExportacao`, do `compartilhado`. Os eventos de exclusão também são ouvidos por `atividade` (desvincula cliente e processo), `documento` e `notificacao` (apagam o que era do dono). As fronteiras são verificadas com `ApplicationModules.verify()` (Spring Modulith) e ArchUnit: nenhum módulo importa `dominio`, `aplicacao` ou `adaptador` de outro.

---

## 3. Diagrama de classes – arquitetura hexagonal de um módulo

Exemplo do módulo `atividade` (caso de uso RF19 – Delegar atividade). A mesma estrutura vale para `processo`, `financeiro`, `escritorio` e `autorizacao`.

```mermaid
classDiagram
    direction LR

    class AtividadeController {
        <<adaptador.entrada.web>>
        +delegar(UUID id, DelegarAtividadeRequest request) AtividadeResponse
    }
    class DelegarAtividadeRequest {
        <<record>>
        +UUID responsavelId
        +UUID equipeId
    }
    class AtividadeResponse {
        <<record>>
    }
    class DelegarAtividadeCasoDeUso {
        <<aplicacao.casodeuso · porta de entrada>>
        +delegar(UUID atividadeId, UUID responsavelId, UUID equipeId) DadosDaAtividade
    }
    class DadosDaAtividade {
        <<record · aplicacao.consulta>>
    }
    class Atividade {
        <<agregado · dominio.modelo>>
        +delegar(UUID novoResponsavel, UUID novaEquipe) boolean
    }
    class AtividadeRepositorio {
        <<interface · porta de saída>>
        +buscarParaAlterar(UUID id) Optional~Atividade~
        +gravar(Atividade atividade) Atividade
    }
    class EquipeRepositorio {
        <<interface · porta de saída>>
        +buscarParaVincular(UUID id) Optional~Equipe~
    }
    class JpaAtividadeRepositorio {
        <<adaptador.saida.persistencia>>
    }
    class SpringAtividadeRepositorio {
        <<interface · Spring Data JPA>>
    }
    class JpaEquipeRepositorio {
        <<adaptador.saida.persistencia>>
    }
    class IdentidadeApi {
        <<interface · API pública identidade (HU15)>>
        +usuarios(Collection~UUID~ usuarioIds) List~UsuarioResumo~
    }
    class ApplicationEventPublisher {
        <<Spring>>
        +publishEvent(Object evento) void
    }
    class AtividadeDelegadaEvent {
        <<record>>
        +UUID tenantId
        +UUID atividadeId
        +String titulo
        +UUID responsavelAnterior
        +UUID responsavelId
        +UUID equipeAnterior
        +UUID equipeId
        +UUID delegadoPor
        +Instant ocorridoEm
    }

    AtividadeController ..> DelegarAtividadeRequest
    AtividadeController ..> AtividadeResponse
    AtividadeController --> DelegarAtividadeCasoDeUso
    DelegarAtividadeCasoDeUso --> AtividadeRepositorio
    DelegarAtividadeCasoDeUso --> EquipeRepositorio
    DelegarAtividadeCasoDeUso --> IdentidadeApi
    DelegarAtividadeCasoDeUso --> ApplicationEventPublisher
    DelegarAtividadeCasoDeUso ..> Atividade
    DelegarAtividadeCasoDeUso ..> DadosDaAtividade
    DelegarAtividadeCasoDeUso ..> AtividadeDelegadaEvent : publica
    AtividadeRepositorio <|.. JpaAtividadeRepositorio
    EquipeRepositorio <|.. JpaEquipeRepositorio
    JpaAtividadeRepositorio --> SpringAtividadeRepositorio
```

Fluxo hexagonal: **adaptador de entrada → porta de entrada → aplicação → domínio → porta de saída → adaptador de saída**. A porta de entrada é a própria classe do caso de uso (`*CasoDeUso`), sem interface separada; as portas de saída são interfaces do domínio. O controller nunca chama o repositório diretamente.

---

## 4. Diagramas de classes – domínio

Convenções (de [Modelo de Dados](modelo-de-dados.md) e [Padrões de Código](../07-codigo-e-desenvolvimento/padroes-de-codigo.md)):

- Toda entidade de negócio herda `tenantId` e as colunas de controle de `EntidadeTenant` (`compartilhado`).
- Relacionamentos **dentro** de um módulo são associações/composições; referências a **outros módulos** são apenas IDs (`UUID`), sem associação JPA (linhas tracejadas «por ID»).
- Valores monetários do `financeiro` usam o value object `Dinheiro` (`BigDecimal`, 2 casas – RN22); o valor da causa do processo é um `BigDecimal`.

### 4.1 Compartilhado

```mermaid
classDiagram
    class EntidadeTenant {
        <<abstract>>
        #UUID id
        #UUID tenantId
        #Instant createdAt
        #Instant updatedAt
        #UUID createdBy
    }
    class TenantContext {
        <<compartilhado.infraestrutura.tenant>>
        +tenantAtual() UUID
        +tenantOpcional() Optional~UUID~
        +usuarioAtual() UUID
        +usuarioOpcional() Optional~UUID~
        +executarComo(UUID tenant, UUID usuario, acao)
    }
    class EventoDominio {
        <<interface>>
        +tenantId() UUID
        +ocorridoEm() Instant
    }
    note for TenantContext "ScopedValue (ADR-012); tenant_id do JWT (RNF02),\ndefinido por adaptador de entrada antes da transação"
```

### 4.2 Escritório, identidade e autorização

```mermaid
classDiagram
    direction LR

    class Escritorio {
        <<agregado · escritorio>>
        +UUID id
        +String nome
        +Plano plano
        +boolean ativo
        +Instant createdAt
        +cadastrar(UUID id, NomeEscritorio nome, Instant agora)$ Escritorio
        +renomear(NomeEscritorio novo) boolean
    }
    class Plano {
        <<enumeration>>
        FREE
    }
    class LimitesDoPlano {
        <<value object · configuração>>
        +int usuariosAtivos = 2
        +int clientes = 50
        +int processos = 50
        +DataSize armazenamento = 1 GB
    }

    class Usuario {
        <<agregado · identidade>>
        +UUID grupoId
        +String nome
        +Email email
        +String senhaHash
        +boolean proprietario
        +boolean ativo
        +Instant sessoesValidasDesde
        +alterar(String nome, Email email) void
        +trocarGrupo(UUID novoGrupoId) boolean
        +desativar(Instant agora) void
        +reativar() void
    }
    class Email {
        <<value object>>
        +String valor
    }

    class Grupo {
        <<agregado · autorizacao>>
        +String nome
        +boolean padrao
        +Set~Permissao~ permissoes
        +renomear(String novoNome) void
        +definirPermissoes(Set~Permissao~ permissoes) void
        +garantirExcluivel() void
        +ehProprietario() boolean
    }
    class PermissaoIndividual {
        <<entidade · autorizacao>>
        +UUID usuarioId
        +Permissao permissao
        +TipoPermissaoIndividual tipo
    }
    class TipoPermissaoIndividual {
        <<enumeration>>
        CONCEDIDA
        REVOGADA
    }
    class PermissoesEfetivas {
        <<serviço de domínio>>
        +calcular(Grupo grupo, Collection~PermissaoIndividual~ individuais)$ Set~Permissao~
    }
    class Permissao {
        <<enumeration>>
        CLIENTE_VISUALIZAR
        CLIENTE_CRIAR
        CLIENTE_EDITAR
        CLIENTE_EXCLUIR
        PROCESSO_VISUALIZAR
        PROCESSO_CRIAR
        PROCESSO_EDITAR
        PROCESSO_EXCLUIR
        ATIVIDADE_VISUALIZAR
        ATIVIDADE_CRIAR
        ATIVIDADE_EDITAR
        ATIVIDADE_EXCLUIR
        ATIVIDADE_DELEGAR
        EQUIPE_CRIAR
        EQUIPE_EDITAR
        EQUIPE_EXCLUIR
        EQUIPE_MEMBROS_DEFINIR
        FINANCEIRO_VISUALIZAR
        FINANCEIRO_CRIAR
        FINANCEIRO_EDITAR
        FINANCEIRO_EXCLUIR
        FINANCEIRO_PAGAMENTO_REGISTRAR
        USUARIO_VISUALIZAR
        USUARIO_CRIAR
        USUARIO_EDITAR
        USUARIO_GRUPO_TROCAR
        USUARIO_DESATIVAR
        USUARIO_PERMISSOES_CONFIGURAR
        DASHBOARD_VISUALIZAR
        AUDITORIA_VISUALIZAR
    }

    Escritorio --> Plano
    Plano ..> LimitesDoPlano : limites vêm de configuração (RN09)
    Escritorio "1" <.. "1..*" Usuario : tenantId (por ID)
    Usuario *-- Email
    Usuario "0..*" ..> "1" Grupo : grupoId (por ID)
    Grupo "1" o-- "0..*" Permissao
    PermissaoIndividual ..> Usuario : usuarioId (por ID)
    PermissaoIndividual --> Permissao
    PermissaoIndividual --> TipoPermissaoIndividual
    PermissoesEfetivas ..> Grupo
    PermissoesEfetivas ..> PermissaoIndividual

    note for PermissoesEfetivas "efetivas = grupo + concedidas − revogadas (RN06)"
    note for Usuario "um único proprietario = true por escritório (RN03)\nemail único na plataforma"
```

> Grupos padrão: Proprietário, Gerente, Advogado, Estagiário e Usuário (RF05). Grupos só são excluídos sem usuários, e o Proprietário nunca (RN07).

### 4.3 Cliente e processo

```mermaid
classDiagram
    direction LR

    class Cliente {
        <<entidade · cliente>>
        +TipoCliente tipo
        +String nome
        +Documento documento
        +QualificacaoCivil qualificacao
        +String email
        +List~String~ telefones
        +Endereco endereco
        +boolean ativo
        +desativar() boolean
        +reativar() boolean
    }
    class TipoCliente {
        <<enumeration>>
        PF
        PJ
    }
    class QualificacaoCivil {
        <<value object · só PF>>
        +String nacionalidade
        +EstadoCivil estadoCivil
        +String profissao
    }
    class TipoPessoa {
        <<enumeration>>
        PF
        PJ
    }
    class Documento {
        <<value object>>
        +String valor
        +de(TipoCliente tipo, String informado)$ Documento
    }
    class Endereco {
        <<value object>>
        +String cep
        +String logradouro
        +String numero
        +String complemento
        +String bairro
        +String cidade
        +String uf
    }
    class ClienteApi {
        <<interface · API pública cliente (HU15)>>
        +travarParaVinculo(UUID clienteId) Optional~ClienteResumo~
        +resumos(Collection~UUID~ clienteIds) List~ClienteResumo~
        +idsPorNome(String busca) Set~UUID~
        +contarAtivos() long
    }
    class VinculosDoCliente {
        <<interface · porta do cliente, implementada pelo processo (RN13)>>
        +possuiProcessos(UUID clienteId) boolean
    }
    class VinculosFinanceirosDoCliente {
        <<interface · porta do cliente, implementada pelo financeiro (HU22, HU23)>>
        +possuiHonorarios(UUID clienteId) boolean
        +possuiContasAReceber(UUID clienteId) boolean
        +possuiContratos(UUID clienteId) boolean
    }

    class Processo {
        <<agregado · processo>>
        +NumeroCnj numeroCnj
        +String tribunal
        +String comarca
        +String vara
        +String classe
        +String assunto
        +BigDecimal valorCausa
        +LocalDate dataDistribuicao
        +StatusProcesso status
        +Set~UUID~ clienteIds
        +Set~UUID~ advogadoIds
        +definirClientes(Set~UUID~ clienteIds) boolean
        +definirAdvogados(Set~UUID~ usuarioIds) boolean
        +adicionarParte(String nome, TipoPessoa tipo, String documento, Polo polo) Parte
        +registrarMovimentacao(LocalDate data, String descricao, LocalDate hoje) Movimentacao
        +alterarMovimentacao(Movimentacao m, LocalDate data, String descricao, LocalDate hoje) boolean
        +registrarPrazo(String descricao, UUID responsavelId, LocalDate inicio, LocalDate fim, PrioridadePrazo prioridade) Prazo
        +agendarAudiencia(TipoAudiencia tipo, Instant dataHora, String local, UUID responsavelId, String observacoes) Audiencia
        +mudarStatus(StatusProcesso novo) boolean
    }
    class NumeroCnj {
        <<value object>>
        +String valor
        +de(String numero)$ NumeroCnj
        +tribunal() String
        +formatado() String
    }
    class StatusProcesso {
        <<enumeration>>
        ATIVO
        SUSPENSO
        DESATIVADO
    }
    class Parte {
        <<entidade>>
        +String nome
        +TipoPessoa tipoPessoa
        +String documento
        +Polo polo
    }
    class Polo {
        <<enumeration>>
        ATIVO
        PASSIVO
        TERCEIRO
    }
    class Movimentacao {
        <<agregado · por processoId>>
        +LocalDate data
        +String descricao
        +OrigemMovimentacao origem
    }
    class OrigemMovimentacao {
        <<enumeration>>
        MANUAL
    }
    class Prazo {
        <<entidade · des. (HU27)>>
        +String descricao
        +UUID responsavelId
        +LocalDate dataInicio
        +LocalDate dataFim
        +PrioridadePrazo prioridade
        +StatusPrazo status
        +vencido(LocalDate hoje) boolean
    }
    class StatusPrazo {
        <<enumeration>>
        PENDENTE
        CUMPRIDO
        CANCELADO
    }
    class Audiencia {
        <<entidade · des. (HU27)>>
        +TipoAudiencia tipo
        +Instant dataHora
        +String local
        +UUID responsavelId
        +String observacoes
        +StatusAudiencia status
    }
    class StatusAudiencia {
        <<enumeration>>
        AGENDADA
        REALIZADA
        CANCELADA
    }
    class ProcessoApi {
        <<interface · API pública processo>>
        +travarParaVinculo(UUID processoId) Optional~ProcessoResumo~
        +existe(UUID processoId) boolean
        +resumo(UUID processoId) Optional~ProcessoResumo~
        +contarPorStatus() ContagemDeProcessos
        +agenda(LocalDate hoje, LocalDate ate, int limite) AgendaJuridica
    }
    class VinculosFinanceirosDoProcesso {
        <<interface · porta do processo, implementada pelo financeiro (HU22)>>
        +possuiHonorarios(UUID processoId) boolean
        +possuiContratos(UUID processoId) boolean
    }

    Cliente --> TipoCliente
    Cliente *-- QualificacaoCivil
    Parte --> TipoPessoa
    Cliente *-- Documento
    Cliente *-- Endereco
    ClienteApi ..> Cliente

    Processo *-- NumeroCnj
    Processo --> StatusProcesso
    Processo "1" *-- "0..*" Parte : partes
    Processo "1" <.. "0..*" Movimentacao : processoId (agregado próprio, HU16)
    Processo "1" *-- "0..*" Prazo : prazos
    Processo "1" *-- "0..*" Audiencia : audiencias
    Parte --> Polo
    Prazo --> StatusPrazo
    Audiencia --> StatusAudiencia
    Movimentacao --> OrigemMovimentacao
    Processo "0..*" ..> "0..*" Cliente : clienteIds (por ID, via ClienteApi)
    ProcessoApi ..> Processo

    note for Processo "numeroCnj único por escritório (RN11)\nN clientes, partes e advogados (RN12)"
    note for Cliente "documento CPF/CNPJ único por escritório (RN10)\nnão excluir se vinculado a processo (RN13)"
```

### 4.4 Atividade

```mermaid
classDiagram
    direction LR

    class Atividade {
        <<agregado · atividade>>
        +String titulo
        +String descricao
        +String tipo
        +StatusAtividade status
        +Prioridade prioridade
        +UUID responsavelId
        +UUID equipeId
        +UUID clienteId
        +UUID processoId
        +StatusAtividade statusAnterior
        +LocalDate prazo
        +delegar(UUID novoResponsavel, UUID novaEquipe) boolean
        +assumir(UUID usuarioId) boolean
        +naFilaDaEquipe() boolean
        +aplicar(AcaoDeStatus acao) boolean
        +comentar(String texto) ComentarioAtividade
    }
    class StatusAtividade {
        <<enumeration>>
        A_FAZER
        EM_ANDAMENTO
        CONCLUIDA
        REFAZER
        BLOQUEADA
        CANCELADA
    }
    class Prioridade {
        <<enumeration>>
        ALTA
        MEDIA
        BAIXA
    }
    class ComentarioAtividade {
        <<agregado · des. (HU29) · por atividadeId>>
        +UUID atividadeId
        +String texto
    }
    class Equipe {
        <<agregado · des.>>
        +String nome
        +String descricao
        +Set~UUID~ membroIds
        +definirMembros(Set~UUID~ novos) boolean
        +ehMembro(UUID usuarioId) boolean
    }
    class AtividadeDelegadaEvent {
        <<record · evento de domínio>>
        +UUID tenantId
        +UUID atividadeId
        +String titulo
        +UUID responsavelAnterior
        +UUID responsavelId
        +UUID equipeAnterior
        +UUID equipeId
        +UUID delegadoPor
        +Instant ocorridoEm
    }

    Atividade --> StatusAtividade
    Atividade --> Prioridade
    Atividade "1" <.. "0..*" ComentarioAtividade : atividadeId (agregado próprio, HU29)
    Atividade "0..*" ..> "0..1" Equipe : equipeId (por ID)
    Atividade <.. AtividadeDelegadaEvent : publicado pelo caso de uso

    note for Atividade "clienteId e processoId: outros módulos (sem FK)\nresponsável = usuário ativo do mesmo escritório (RN16)\nsem responsável só na fila de uma equipe (HU28)\nhistórico: vem do registro_auditoria, sem classe própria (HU29)"
```

### 4.5 Financeiro

```mermaid
classDiagram
    direction TB

    class Honorario {
        <<agregado · financeiro (HU22)>>
        +UUID clienteId
        +UUID processoId
        +TipoHonorario tipo
        +Dinheiro valor
        +String descricao
        +UUID contratoId
        +alterar(UUID clienteId, UUID processoId, TipoHonorario tipo, Dinheiro valor, String descricao) boolean
        +vincularAoContrato(UUID contratoId) boolean
    }
    class Contrato {
        <<agregado · HU31>>
        +UUID clienteId
        +UUID processoId
        +String objeto
        +Dinheiro valor
        +LocalDate inicio
        +LocalDate fim
        +StatusContrato status
        +alterar(UUID clienteId, UUID processoId, String objeto, Dinheiro valor, LocalDate inicio, LocalDate fim) boolean
        +encerrar() boolean
        +cancelar() boolean
        +reabrir() boolean
        +vencido(LocalDate hoje) boolean
    }
    class StatusContrato {
        <<enumeration>>
        VIGENTE
        ENCERRADO
        CANCELADO
    }
    Contrato --> StatusContrato
    Honorario ..> Contrato : contratoId
    note for Contrato "honorários do mesmo cliente (e processo), só em contrato vigente
somam até o valor; vencido = vigente com o fim passado (HU31)"
    class Dinheiro {
        <<value object>>
        +BigDecimal valor
        +de(BigDecimal valor)$ Dinheiro
        +positivo(BigDecimal valor)$ Dinheiro
        +somar(Dinheiro outro) Dinheiro
        +subtrair(Dinheiro outro) Dinheiro
        +maiorQue(Dinheiro outro) boolean
    }
    class TipoHonorario {
        <<enumeration>>
        FIXO
        PARCELADO
        POR_ETAPA
    }
    class Conta {
        <<abstract · agregado>>
        +String descricao
        +Dinheiro valor
        +LocalDate vencimento
        +StatusConta status
        +List~Pagamento~ pagamentos
        +registrarPagamento(LocalDate data, Dinheiro valor, FormaPagamento forma, LocalDate hoje) Pagamento
        +estornarPagamento(UUID pagamentoId) Pagamento
        +valorPago() Dinheiro
        +saldo() Dinheiro
        +cancelar() boolean
        +situacao(LocalDate hoje) StatusConta
        +UUID parcelamentoId
        +Integer parcela
        +tornarParcela(UUID parcelamentoId, int numero)
        +exigirForaDeParcelamento()
    }
    class ContaReceber {
        +UUID clienteId
        +UUID honorarioId
        +exigirVinculosDaParcela(UUID clienteId, UUID honorarioId)
    }
    class Parcelamento {
        <<agregado · HU31>>
        +TipoParcelamento tipo
        +String descricao
        +Dinheiro valorTotal
        +int quantidade
        +LocalDate primeiroVencimento
        +parcelas() List~Parcela~
    }
    class Parcela {
        <<record>>
        +int numero
        +String descricao
        +Dinheiro valor
        +LocalDate vencimento
    }
    Parcelamento ..> Parcela : calcula
    Conta ..> Parcelamento : parcelamentoId
    note for Parcelamento "2 a 120 parcelas mensais; centavos na primeira\nparcela editada e cancelada sozinha, mantém cliente e honorário\nsó o parcelamento inteiro é excluído, sem pagamentos (HU31)"
    class ContaPagar {
        +String fornecedor
    }
    class StatusConta {
        <<enumeration>>
        ABERTA
        PAGA
        ATRASADA
        CANCELADA
    }
    class Pagamento {
        <<entidade do agregado Conta>>
        +LocalDate data
        +Dinheiro valor
        +FormaPagamento forma
    }
    class FormaPagamento {
        <<enumeration>>
        PIX
        BOLETO
        CARTAO
        DINHEIRO
        TRANSFERENCIA
    }
    class Lancamento {
        <<abstract · agregado (HU24, HU25)>>
        +String descricao
        +Dinheiro valor
        +LocalDate data
        +UUID pagamentoId
        +alterar(String descricao, Dinheiro valor, LocalDate data, LocalDate hoje) boolean
        +avulso() boolean
    }
    class Receita {
        +doRecebimento(ContaReceber conta, Pagamento pagamento)$ Receita
        +avulsa(String descricao, Dinheiro valor, LocalDate data, LocalDate hoje)$ Receita
    }
    class Despesa {
        +doPagamento(ContaPagar conta, Pagamento pagamento)$ Despesa
        +avulsa(String descricao, Dinheiro valor, LocalDate data, LocalDate hoje)$ Despesa
    }
    Lancamento <|-- Receita
    Lancamento <|-- Despesa
    note for Lancamento "avulso: pagamentoId nulo, editável e excluível (HU25)\ngerado por pagamento: só sai pelo estorno\ndata nunca futura"
    class Categoria {
        <<agregado · HU31>>
        +String nome
        +TipoCategoria tipo
        +renomear(String nome) boolean
    }
    class TipoCategoria {
        <<enumeration>>
        RECEITA
        DESPESA
    }
    class CentroCusto {
        <<agregado · HU31>>
        +String nome
        +renomear(String nome) boolean
    }
    class Classificacao {
        <<value object · HU31>>
        +UUID categoriaId
        +UUID centroCustoId
    }
    Categoria --> TipoCategoria
    Conta --> Classificacao : classificar()
    Lancamento --> Classificacao : classificar()
    Classificacao ..> Categoria : categoriaId
    Classificacao ..> CentroCusto : centroCustoId
    note for Classificacao "opcional; conta a receber e receita: categoria de receita\nconta a pagar e despesa: de despesa\ngerado por pagamento herda a da conta\nem uso não é excluída (HU31)"
    class PagamentoRegistradoEvent {
        <<record · evento de domínio>>
        +UUID tenantId
        +UUID contaId
        +TipoConta tipo
        +DadosPagamento dados
    }

    Conta <|-- ContaReceber
    Conta <|-- ContaPagar
    Conta --> StatusConta
    Conta "1" *-- "0..*" Pagamento : pagamentos
    Pagamento --> FormaPagamento
    Honorario --> TipoHonorario
    Honorario "1" <.. "0..*" ContaReceber : honorarioId
    Receita "0..1" ..> "0..1" Pagamento : pagamentoId (opcional)
    Despesa "0..1" ..> "0..1" Pagamento : pagamentoId (opcional)
    Conta ..> PagamentoRegistradoEvent : publica

    note for Conta "soma dos pagamentos ≤ valor, ao atingir → PAGA (RN20)\nPAGA/CANCELADA não editável (RN21)\nATRASADA calculada: ABERTA com vencimento antes de hoje (RN18)"
    note for ContaReceber "honorário opcional, do mesmo cliente;\ncontas não canceladas do honorário ≤ valor dele (HU23)"
    note for Pagamento "conta a receber → Receita\nconta a pagar → Despesa (RN19)\nestorno tira o pagamento e o lançamento (HU24)"
```

> No banco, `ContaReceber` e `ContaPagar` são tabelas distintas (`conta_receber`, `conta_pagar`); a superclasse `Conta` é apenas do modelo de domínio (`@MappedSuperclass`, HU23). Os pagamentos (HU24) ficam numa tabela só, `pagamento`, com `conta_receber_id` ou `conta_pagar_id`; o tipo (recebimento ou pagamento) vem da coluna preenchida, por isso não há `TipoPagamento`. Conta com pagamento não é cancelada nem excluída, e o valor não fica abaixo do que foi pago.

### 4.6 Auditoria, notificação, documento e portabilidade

```mermaid
classDiagram
    direction LR

    class RegistroAuditoria {
        <<entidade · auditoria · somente INSERT>>
        +UUID id
        +UUID tenantId
        +UUID usuarioId
        +AcaoAuditoria acao
        +EntidadeAuditada entidade
        +UUID entidadeId
        +Instant ocorridoEm
        +Map antes
        +Map depois
    }
    class AuditoriaListener {
        <<@Async @TransactionalEventListener>>
        um método por evento de domínio
    }
    class Notificacao {
        <<entidade · des. · HU34>>
        +UUID destinatarioId
        +TipoNotificacao tipo
        +String mensagem
        +EntidadeNotificada entidade
        +UUID entidadeId
        +UUID itemId
        +Instant ocorridaEm
        +Instant lidaEm
        +marcarComoLida(Instant agora) boolean
    }
    class NotificacoesListener {
        <<@TransactionalEventListener · @Async>>
        +aoDelegarAtividade(AtividadeDelegadaEvent evento) void
        +aoComentarAtividade(AtividadeComentadaEvent evento) void
        +aoRegistrarPrazo(ProcessoPrazoRegistradoEvent evento) void
        +aoAlterarPrazo(ProcessoPrazoAlteradoEvent evento) void
        +aoAgendarAudiencia(ProcessoAudienciaAgendadaEvent evento) void
        +aoAlterarAudiencia(ProcessoAudienciaAlteradaEvent evento) void
    }
    class Documento {
        <<entidade · des. · HU33>>
        +String nomeArquivo
        +String tipoConteudo
        +long tamanho
        +String sha256
        +String chaveArmazenamento
        +String descricao
        +TipoVinculo vinculo
        +UUID vinculoId
    }
    class TipoVinculo {
        <<enumeration>>
        CLIENTE
        PROCESSO
        ATIVIDADE
        CONTRATO
    }
    class SolicitacaoDePortabilidade {
        <<entidade · des. · HU35>>
        +TipoSolicitacao tipo
        +FormatoDosDados formato
        +List~ConjuntoDeDados~ conjuntos
        +StatusSolicitacao status
        +String chaveArmazenamento
        +Long tamanho
        +String sha256
        +Instant expiraEm
        +iniciar(agora) boolean
        +concluir(chave, tamanho, sha256, agora)
        +falhar(agora)
        +disponivel(agora) boolean
    }
    class StatusSolicitacao {
        <<enumeration>>
        PENDENTE
        EM_ANDAMENTO
        CONCLUIDA
        FALHOU
        EXPIRADA
    }
    class FonteDeExportacao {
        <<interface · compartilhado>>
        +conjunto() ConjuntoDeDados
        +exportar(SaidaDaExportacao)
    }
    class TipoSolicitacao {
        <<enumeration>>
        BACKUP
        EXPORTACAO
    }

    AuditoriaListener ..> RegistroAuditoria : cria
    NotificacoesListener ..> Notificacao : cria
    Documento --> TipoVinculo
    SolicitacaoDePortabilidade --> TipoSolicitacao
    SolicitacaoDePortabilidade --> StatusSolicitacao
    GerarPacoteServico ..> FonteDeExportacao : lê todas
    GerarPacoteServico ..> SolicitacaoDePortabilidade : conclui
```

---

## 5. Diagramas de estados

### 5.1 Atividade (RN15)

```mermaid
stateDiagram-v2
    [*] --> A_FAZER : criar

    A_FAZER --> EM_ANDAMENTO : iniciar
    EM_ANDAMENTO --> CONCLUIDA : concluir
    CONCLUIDA --> REFAZER : reabrir
    REFAZER --> EM_ANDAMENTO : retomar

    A_FAZER --> BLOQUEADA : bloquear
    EM_ANDAMENTO --> BLOQUEADA : bloquear
    REFAZER --> BLOQUEADA : bloquear

    BLOQUEADA --> A_FAZER : desbloquear [anterior = A_FAZER]
    BLOQUEADA --> EM_ANDAMENTO : desbloquear [anterior = EM_ANDAMENTO]
    BLOQUEADA --> REFAZER : desbloquear [anterior = REFAZER]

    A_FAZER --> CANCELADA : cancelar
    EM_ANDAMENTO --> CANCELADA : cancelar
    REFAZER --> CANCELADA : cancelar
    BLOQUEADA --> CANCELADA : cancelar

    CANCELADA --> [*]

    note right of BLOQUEADA
        Ao bloquear, o status atual é salvo
        em statusAnterior. Ao desbloquear, a
        atividade volta a esse status e
        statusAnterior é limpo (RN15)
    end note
```

### 5.2 Conta a receber / conta a pagar (RN18, RN20, RN21)

```mermaid
stateDiagram-v2
    [*] --> ABERTA : criar conta

    ABERTA --> ABERTA : pagamento parcial
    ABERTA --> PAGA : pagamentos = valor
    ABERTA --> ATRASADA : vencimento passou
    ATRASADA --> ATRASADA : pagamento parcial
    ATRASADA --> PAGA : pagamentos = valor
    ABERTA --> CANCELADA : cancelar
    ATRASADA --> CANCELADA : cancelar

    PAGA --> [*]
    CANCELADA --> [*]

    note right of PAGA
        PAGA e CANCELADA não podem ser
        editadas nem receber pagamento (RN21)
    end note
```

---

## 6. Diagramas de sequência

### 6.1 Autenticação (RF02, RNF04)

```mermaid
sequenceDiagram
    autonumber
    actor U as Usuário
    participant SPA as Aplicação web
    participant C as LoginController
    participant S as LoginServico
    participant T as ControleTentativasLogin
    participant R as UsuarioRepositorio
    participant CS as CodificadorSenha
    participant AZ as AutorizacaoApi
    participant J as EmissorToken

    U->>SPA: informa e-mail e senha
    SPA->>C: POST /api/autenticacao/login
    C->>S: entrar(LoginComando)
    S->>T: verificarLiberado(e-mail)
    alt e-mail bloqueado (5 falhas em 15 min)
        T-->>S: MuitasTentativasException
        S-->>C: erro
        C-->>SPA: 429 Too Many Requests + Retry-After
    else liberado
        S->>R: credencialPorEmail(email)
        Note over R: exceção controlada ao RLS (ADR-015):<br/>ainda não há tenant no contexto
        R-->>S: Optional de CredencialLogin
        S->>CS: confere(senha, hash)
        Note over S,CS: sem credencial, confere contra um<br/>hash fictício (mesmo tempo de resposta)
        alt e-mail inexistente, usuário inativo ou senha incorreta
            S->>T: registrarFalha(e-mail)
            S-->>C: CredenciaisInvalidasException
            C-->>SPA: 401 (mensagem genérica)
        else credenciais válidas
            S->>T: registrarSucesso(e-mail)
            Note over S: daqui em diante, dentro do<br/>tenant da credencial (executarComo)
            S->>AZ: permissoesEfetivas(grupoId, usuarioId)
            AZ-->>S: permissões
            S->>J: emitir(usuarioId, tenantId, proprietario, permissoes)
            J-->>S: TokenAcesso (JWT RS256, 15 min)
            S-->>C: TokenAcesso
            C-->>SPA: 200 OK + JWT
            SPA-->>U: Painel
        end
    end
```

### 6.2 Requisição autenticada e isolamento multi-tenant (RF08, RF09)

Cenário: João (Escritório A) tenta acessar um processo do Escritório B manipulando o ID na URL.

```mermaid
sequenceDiagram
    autonumber
    actor J as João (Escritório A)
    participant SEC as Spring Security
    participant F as TenantDoTokenFiltro
    participant TC as TenantContext
    participant C as ProcessoController
    participant UC as ConsultarProcessosCasoDeUso
    participant R as JpaProcessoRepositorio
    participant DB as PostgreSQL (RLS)

    J->>SEC: GET /api/processos/{id do Escritório B}<br/>Authorization: Bearer JWT
    SEC->>SEC: valida assinatura e validade do JWT
    SEC->>F: token validado
    F->>F: confere se a sessão ainda vale (SessoesAtivas)
    F->>TC: executarComo(tenant_id = A, usuário), lidos do token
    SEC->>SEC: @PreAuthorize PROCESSO_VISUALIZAR
    alt sem permissão
        SEC-->>J: 403 Forbidden
    else com permissão
        SEC->>C: encaminha requisição
        C->>UC: buscar(id)
        UC->>DB: início da transação: set_config('app.tenant_id', 'A')
        UC->>R: buscar(id)
        R->>DB: SELECT ... WHERE id = ? AND tenant_id = 'A'
        Note over DB: camada 1: filtro @TenantId<br/>camada 2: política RLS
        DB-->>R: nenhuma linha
        R-->>UC: Optional.empty()
        UC-->>C: ProcessoNaoEncontradoException
        C-->>J: 404 Not Found (Problem Details)
    end
```

> O recurso de outro escritório é tratado como **inexistente** (404, e não 403), para não revelar sua existência (RN02).

### 6.3 Delegar atividade (RF19, RN16, RN17)

```mermaid
sequenceDiagram
    autonumber
    actor G as Gerente
    participant C as AtividadeController
    participant UC as DelegarAtividadeCasoDeUso
    participant ID as IdentidadeApi
    participant R as AtividadeRepositorio
    participant A as Atividade
    participant EV as Event Publication Registry
    participant N as NotificacoesListener
    participant AU as AuditoriaListener

    G->>C: POST /api/atividades/{id}/delegar
    Note over C: @PreAuthorize ATIVIDADE_DELEGAR
    C->>UC: delegar(atividadeId, responsavelId, equipeId)
    UC->>R: buscarParaAlterar(atividadeId) (FOR UPDATE)
    R-->>UC: Atividade
    UC->>ID: usuarios([responsavelId])
    alt responsável inativo ou de outro escritório
        ID-->>UC: vazio ou ativo = false
        UC-->>C: ResponsavelNaoDelegavelException
        C-->>G: 422 Unprocessable Entity
    else responsável válido
        ID-->>UC: UsuarioResumo ativo
        UC->>A: delegar(responsavelId, equipeId)
        A-->>UC: true (mudou)
        UC->>R: gravar(atividade)
        UC->>EV: publishEvent(AtividadeDelegadaEvent)
        UC-->>C: DadosDaAtividade
        C-->>G: 200 OK (AtividadeResponse)
        Note over EV: após o commit da transação
        EV-)N: AtividadeDelegadaEvent (HU34)
        N->>N: cria Notificacao para o responsável (não para quem delegou)
        EV-)AU: AtividadeDelegadaEvent
        AU->>AU: grava RegistroAuditoria
    end
```

### 6.4 Registrar pagamento de conta a receber (RF30, RN19, RN20, RN21)

```mermaid
sequenceDiagram
    autonumber
    actor P as Proprietário
    participant C as PagamentoController
    participant UC as RegistrarPagamentoCasoDeUso
    participant R as ContaReceberRepositorio
    participant CR as ContaReceber
    participant RR as LancamentoRepositorio
    participant EV as Event Publication Registry
    participant AU as AuditoriaListener

    P->>C: POST /api/financeiro/contas-receber/{id}/pagamentos<br/>data, valor, forma
    Note over C: @PreAuthorize FINANCEIRO_PAGAMENTO_REGISTRAR
    C->>UC: registrarNaContaReceber(id, RegistrarPagamentoComando)
    UC->>R: buscarParaAlterar(contaId) (FOR UPDATE)
    R-->>UC: ContaReceber
    UC->>CR: registrarPagamento(data, valor, forma, hoje)
    alt conta PAGA ou CANCELADA
        CR-->>UC: ContaNaoPermitePagamentoException
        UC-->>C: erro
        C-->>P: 422 Unprocessable Entity
    else valor maior que o saldo
        CR-->>UC: PagamentoAcimaDoSaldoException
        UC-->>C: erro
        C-->>P: 422 Unprocessable Entity
    else pagamento válido
        CR->>CR: adiciona Pagamento
        opt soma dos pagamentos = valor
            CR->>CR: status = PAGA
        end
        CR-->>UC: Pagamento
        UC->>R: gravar(conta)
        UC->>RR: gravar(Receita com pagamentoId)
        UC->>EV: publishEvent(PagamentoRegistradoEvent)
        UC-->>C: Pagamento
        C-->>P: 201 Created + Location
        EV-)AU: PagamentoRegistradoEvent
        AU->>AU: grava RegistroAuditoria
    end
```

---

## 7. Diagrama de atividades – fluxo principal do MVP

```mermaid
flowchart TD
    inicio((" ")) --> A["Proprietário cria escritório (RF01)"]
    A --> B["Cadastra usuários (RF04)"]
    B --> L{"Limite do plano Free<br/>atingido? (RN09)"}
    L -- sim --> X["Criação bloqueada<br/>(leitura e edição continuam)"]
    L -- não --> C["Cadastra cliente (RF11)"]
    X --> E
    C --> D["Cadastra processo e vincula cliente (RF12, RF13)"]
    D --> E["Cria atividade (RF18)"]
    E --> F["Define grupos e permissões (RF05, RF06)"]
    F --> G["Delega atividade (RF19)"]
    G --> H["Usuário executa e altera status (RF20)"]
    H --> I["Registra movimentação (RF15)"]
    I --> J["Controla honorário / receita (RF25, RF26, RF30)"]
    J --> K["Consulta o dashboard (RF24)"]
    K --> fim(((" ")))
```

---

## 8. Diagrama de implantação

```mermaid
flowchart LR
    subgraph cliente_no["«dispositivo» Computador do usuário"]
        browser["«navegador»<br/>Chrome / Firefox / Edge"]
    end

    subgraph host["«nó» Servidor de hospedagem"]
        spa["Aplicação web Angular<br/>arquivos estáticos (ng build)<br/>local: ng serve com proxy"]
        subgraph docker["«ambiente de execução» Docker"]
            app["«contêiner»<br/>juridora-api · Spring Boot 4.2.0<br/>Java 25 · Spring Modulith 2.2"]
            db[("«contêiner»<br/>PostgreSQL 18<br/>schema compartilhado + RLS<br/>Flyway · event_publication")]
        end
    end

    email["«sistema externo»<br/>Serviço de e-mail (fora do MVP)"]
    storage["«sistema externo»<br/>Storage S3 (opcional; padrão: disco)"]
    tribunais["«sistema externo»<br/>APIs dos tribunais (fora do MVP)"]

    browser -- "HTTPS" --> spa
    browser -- "HTTPS / JSON + JWT" --> app
    app -- "JDBC" --> db
    app -.->|"futuro"| email
    app -.->|"S3 API"| storage
    app -.->|"futuro"| tribunais
```

---

## Observações

- Os diagramas foram conferidos com o código em 28/12/2026 (backend `797bca3`, frontend `c1543c6`). Em caso de divergência, vale o código e a documentação gerada pelo Spring Modulith (`Documenter`, em `target/spring-modulith-docs/`).
- `StatusPrazo`: `PENDENTE`, `CUMPRIDO`, `CANCELADO`; "vencido" é calculado (HU27).
- `BLOQUEADA`: a atividade volta ao status anterior ao bloqueio, guardado em `statusAnterior` (RN15).
