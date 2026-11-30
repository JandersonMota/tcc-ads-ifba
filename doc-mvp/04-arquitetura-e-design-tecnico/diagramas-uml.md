# Diagramas UML

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 (modelo de análise e projeto, a refinar na implementação) · **Atualizado em:** 27/11/2026
> **Fontes:** [README do repositório](../../README.md) · [Documento de Requisitos](../02-requisitos-e-backlog/documento-de-requisitos.md) · [Regras de Negócio](../02-requisitos-e-backlog/regras-de-negocio.md) · [Documento de Arquitetura](documento-de-arquitetura.md) · [Modelo de Dados](modelo-de-dados.md) · [Especificação da API](especificacao-da-api.md) · [Matriz de Permissões](../10-seguranca-e-conformidade/matriz-de-permissoes.md) · [Padrões de Código](../07-codigo-e-desenvolvimento/padroes-de-codigo.md)

Os diagramas usam **Mermaid** (renderizado pelo GitHub e pelo IntelliJ). Nomes de classes, eventos e permissões seguem o [Glossário](../01-concepcao-e-negocio/glossario.md) e os [Padrões de Código](../07-codigo-e-desenvolvimento/padroes-de-codigo.md).

Legenda usada nos diagramas: **(des.)** = funcionalidade desejável; **(a classificar)** = prazos e audiências, ainda sem prioridade definida; **(proposta)** = nome ou elemento sugerido neste documento, a confirmar.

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
| Proprietário | Especialização do usuário do escritório: possui todas as permissões funcionais e as operações exclusivas (RN04). |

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
            UC16(["RF16 Gerenciar prazos (a classificar)"])
            UC17(["RF17 Gerenciar audiências (a classificar)"])
        end
        subgraph ope["Gestão operacional"]
            UC18(["RF18 Gerenciar atividades"])
            UC19(["RF19 Delegar atividade"])
            UC20(["RF20 Alterar status da atividade"])
            UC21(["RF21 Gerenciar equipes (des.)"])
            UC22(["RF22 Comentar atividade (des.)"])
            UC24(["RF24 Consultar dashboard"])
        end
        subgraph fin["Gestão financeira"]
            UC25(["RF25 Registrar honorário"])
            UC26(["RF26/27 Registrar receita/despesa"])
            UC28(["RF28/29 Gerenciar contas a receber/pagar"])
            UC30(["RF30 Registrar pagamento"])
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
    usuario --- UC24
    usuario --- UC25
    usuario --- UC26
    usuario --- UC28
    usuario --- UC30
    usuario --- UC36
    usuario --- UC37

    proprietario --- UC05
    proprietario --- UC06
    proprietario --- UC07
    proprietario --- UC10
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
    end

    identidade --> escritorio
    identidade --> autorizacao
    autorizacao -->|"IDs de usuário"| identidade
    processo -->|"ClienteApi"| cliente
    atividade -->|"ClienteApi"| cliente
    atividade -->|"ProcessoApi"| processo
    financeiro -->|"ClienteApi"| cliente
    financeiro -->|"ProcessoApi"| processo
    portabilidade -->|"API pública dos demais"| cliente
    portabilidade --> processo
    portabilidade --> atividade
    portabilidade --> financeiro
    portabilidade --> documento

    atividade -.->|"AtividadeDelegadaEvent"| notificacao
    atividade -.->|"eventos de domínio"| auditoria
    financeiro -.->|"PagamentoRegistradoEvent"| auditoria
    processo -.->|"eventos de domínio"| auditoria
    cliente -.->|"eventos de domínio"| auditoria
    autorizacao -.->|"eventos de domínio"| auditoria
```

> Todos os módulos dependem de `compartilhado` (setas omitidas). As fronteiras são verificadas com `ApplicationModules.verify()` (Spring Modulith) e ArchUnit: nenhum módulo importa `dominio`, `aplicacao` ou `adaptador` de outro.

---

## 3. Diagrama de classes – arquitetura hexagonal de um módulo

Exemplo do módulo `atividade` (caso de uso RF19 – Delegar atividade). A mesma estrutura vale para `processo`, `financeiro`, `escritorio` e `autorizacao`.

```mermaid
classDiagram
    direction LR

    class AtividadeController {
        <<adaptador.entrada.web>>
        +delegar(UUID id, DelegarAtividadeRequest request) ResponseEntity
    }
    class DelegarAtividadeRequest {
        <<record>>
        +UUID responsavelId
    }
    class DelegarAtividadeUseCase {
        <<interface · porta de entrada>>
        +executar(DelegarAtividadeCommand comando) void
    }
    class DelegarAtividadeCommand {
        <<record>>
        +UUID atividadeId
        +UUID responsavelId
    }
    class DelegarAtividadeService {
        <<aplicacao.casodeuso>>
        +executar(DelegarAtividadeCommand comando) void
    }
    class Atividade {
        <<agregado>>
        +delegar(UUID responsavelId) AtividadeDelegadaEvent
    }
    class AtividadeRepository {
        <<interface · porta de saída>>
        +buscarPorId(UUID id) Optional~Atividade~
        +salvar(Atividade atividade) void
    }
    class JpaAtividadeRepository {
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
        +UUID responsavelId
        +UUID delegadoPor
    }

    AtividadeController ..> DelegarAtividadeRequest
    AtividadeController --> DelegarAtividadeUseCase
    AtividadeController ..> DelegarAtividadeCommand
    DelegarAtividadeUseCase <|.. DelegarAtividadeService
    DelegarAtividadeService --> AtividadeRepository
    DelegarAtividadeService --> IdentidadeApi
    DelegarAtividadeService --> ApplicationEventPublisher
    DelegarAtividadeService ..> Atividade
    Atividade ..> AtividadeDelegadaEvent
    AtividadeRepository <|.. JpaAtividadeRepository
```

Fluxo hexagonal: **adaptador de entrada → porta de entrada → aplicação → domínio → porta de saída → adaptador de saída**. O controller nunca chama o repositório diretamente.

---

## 4. Diagramas de classes – domínio

Convenções (de [Modelo de Dados](modelo-de-dados.md) e [Padrões de Código](../07-codigo-e-desenvolvimento/padroes-de-codigo.md)):

- Toda entidade de negócio herda `tenantId` e as colunas de controle de `EntidadeTenant` (`compartilhado`).
- Relacionamentos **dentro** de um módulo são associações/composições; referências a **outros módulos** são apenas IDs (`UUID`), sem associação JPA (linhas tracejadas «por ID»).
- Valores monetários usam o value object `Dinheiro` (`BigDecimal`, 2 casas – RN22).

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
        <<compartilhado.infraestrutura>>
        +tenantAtual() UUID
        +tenantOpcional() Optional~UUID~
        +usuarioAtual() UUID
        +usuarioOpcional() Optional~UUID~
        +executarComo(UUID tenant, UUID usuario, acao)
    }
    class Dinheiro {
        <<value object>>
        -BigDecimal valor
        +somar(Dinheiro outro) Dinheiro
        +subtrair(Dinheiro outro) Dinheiro
        +maiorQue(Dinheiro outro) boolean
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
        +desativar() void
    }
    class Plano {
        <<enumeration>>
        FREE
    }
    class LimitesPlano {
        <<value object · configuração>>
        +int maxUsuariosAtivos = 2
        +int maxClientesAtivos = 50
        +int maxProcessosAtivos = 50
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
        +String endereco
    }

    class Grupo {
        <<agregado · autorizacao>>
        +String nome
        +boolean padrao
        +Set~Permissao~ permissoes
        +definirPermissoes(Set~Permissao~ permissoes) void
        +podeSerExcluido(int qtdUsuarios) boolean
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
        +calcular(Grupo grupo, List~PermissaoIndividual~ individuais) Set~Permissao~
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
        FINANCEIRO_VISUALIZAR
        FINANCEIRO_CRIAR
        FINANCEIRO_EDITAR
        FINANCEIRO_EXCLUIR
        FINANCEIRO_PAGAMENTO_REGISTRAR
        USUARIO_VISUALIZAR
        USUARIO_GERENCIAR
        DASHBOARD_VISUALIZAR
        AUDITORIA_VISUALIZAR
    }

    Escritorio --> Plano
    Plano ..> LimitesPlano : limites vêm de configuração (RN09)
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
        +TipoPessoa tipo
        +String nome
        +Documento documento
        +String email
        +String telefone
        +Endereco endereco
        +boolean ativo
    }
    class TipoPessoa {
        <<enumeration>>
        PF
        PJ
    }
    class Documento {
        <<value object>>
        +String numero
        +validar(TipoPessoa tipo) void
    }
    class Endereco {
        <<value object>>
    }
    class ClienteApi {
        <<interface · API pública cliente (HU15)>>
        +travarParaVinculo(UUID clienteId) Optional~ClienteResumo~
        +resumos(Collection~UUID~ clienteIds) List~ClienteResumo~
    }
    class VinculosDoCliente {
        <<interface · porta do cliente, implementada pelo processo (RN13)>>
        +possuiProcessos(UUID clienteId) boolean
    }

    class Processo {
        <<agregado · processo>>
        +NumeroCnj numeroCnj
        +String tribunal
        +String comarca
        +String vara
        +String classe
        +String assunto
        +Dinheiro valorCausa
        +LocalDate dataDistribuicao
        +StatusProcesso status
        +Set~UUID~ clienteIds
        +Set~UUID~ advogadoIds
        +vincularClientes(Set~UUID~ clienteIds) void
        +definirAdvogados(Set~UUID~ usuarioIds) void
        +adicionarParte(Parte parte) void
        +registrarMovimentacao(LocalDate data, String descricao, LocalDate hoje) Movimentacao
        +alterarMovimentacao(Movimentacao m, LocalDate data, String descricao, LocalDate hoje) boolean
        +desativar() void
    }
    class NumeroCnj {
        <<value object>>
        +String valor
        +validarDigitoVerificador() void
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
        <<entidade · a classificar>>
        +UUID responsavelId
        +LocalDate dataInicio
        +LocalDate dataFim
        +Prioridade prioridade
        +StatusPrazo status
    }
    class Audiencia {
        <<entidade · a classificar>>
        +String tipo
        +OffsetDateTime dataHora
        +String local
        +UUID responsavelId
        +String observacoes
    }
    class ProcessoApi {
        <<interface · API pública processo>>
        +travarParaVinculo(UUID processoId) Optional~ProcessoResumo~
        +contarAtivos() long
    }

    Cliente --> TipoPessoa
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
    Movimentacao --> OrigemMovimentacao
    Processo "0..*" ..> "1..*" Cliente : clienteIds (por ID, via ClienteApi)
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
        +delegar(UUID responsavelId) AtividadeDelegadaEvent
        +aplicar(AcaoDeStatus acao) boolean
        +comentar(UUID autorId, String texto) void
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
        <<entidade · des.>>
        +UUID autorId
        +String texto
        +Instant criadoEm
    }
    class HistoricoAtividade {
        <<entidade · des.>>
        +UUID usuarioId
        +String alteracao
        +Instant ocorridoEm
    }
    class Equipe {
        <<agregado · des.>>
        +String nome
        +Set~UUID~ membroIds
        +adicionarMembro(UUID usuarioId) void
        +removerMembro(UUID usuarioId) void
    }
    class AtividadeDelegadaEvent {
        <<record · evento de domínio>>
        +UUID tenantId
        +UUID atividadeId
        +UUID responsavelId
        +UUID delegadoPor
    }

    Atividade --> StatusAtividade
    Atividade --> Prioridade
    Atividade "1" *-- "0..*" ComentarioAtividade : comentarios
    Atividade "1" *-- "0..*" HistoricoAtividade : historico
    Atividade "0..*" ..> "0..1" Equipe : equipeId (por ID)
    Atividade ..> AtividadeDelegadaEvent : publica

    note for Atividade "clienteId e processoId: outros módulos (sem FK)\nresponsável = usuário ativo do mesmo escritório (RN16)"
```

### 4.5 Financeiro

```mermaid
classDiagram
    direction TB

    class Honorario {
        <<agregado · financeiro>>
        +UUID clienteId
        +UUID processoId
        +TipoHonorario tipo
        +Dinheiro valor
        +String descricao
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
        +registrarPagamento(LocalDate data, Dinheiro valor, FormaPagamento forma) Pagamento
        +saldo() Dinheiro
        +cancelar() void
        +estaAtrasada(LocalDate hoje) boolean
    }
    class ContaReceber {
        +UUID clienteId
        +UUID honorarioId
    }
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
        <<entidade>>
        +TipoPagamento tipo
        +UUID contaId
        +LocalDate data
        +Dinheiro valor
        +FormaPagamento forma
    }
    class TipoPagamento {
        <<enumeration>>
        RECEBIMENTO
        PAGAMENTO
    }
    class FormaPagamento {
        <<enumeration>>
        PIX
        BOLETO
        CARTAO
        DINHEIRO
        TRANSFERENCIA
    }
    class Receita {
        <<entidade>>
        +String descricao
        +Dinheiro valor
        +LocalDate data
        +UUID pagamentoId
    }
    class Despesa {
        <<entidade>>
        +String descricao
        +Dinheiro valor
        +LocalDate data
        +UUID pagamentoId
    }
    class PagamentoRegistradoEvent {
        <<record · evento de domínio>>
        +UUID tenantId
        +UUID pagamentoId
        +UUID contaId
        +TipoPagamento tipo
        +Dinheiro valor
    }

    Conta <|-- ContaReceber
    Conta <|-- ContaPagar
    Conta --> StatusConta
    Conta "1" *-- "0..*" Pagamento : pagamentos
    Pagamento --> TipoPagamento
    Pagamento --> FormaPagamento
    Honorario --> TipoHonorario
    Honorario "1" <.. "0..*" ContaReceber : honorarioId
    Receita "0..1" ..> "0..1" Pagamento : pagamentoId (opcional)
    Despesa "0..1" ..> "0..1" Pagamento : pagamentoId (opcional)
    Conta ..> PagamentoRegistradoEvent : publica

    note for Conta "soma dos pagamentos ≤ valor, ao atingir → PAGA (RN20)\nPAGA/CANCELADA não editável (RN21)"
    note for Pagamento "conta a receber → Receita\nconta a pagar → Despesa (RN19)"
```

> No banco, `ContaReceber` e `ContaPagar` são tabelas distintas (`conta_receber`, `conta_pagar`); a superclasse `Conta` é apenas do modelo de domínio (estratégia JPA `@MappedSuperclass`, proposta).

### 4.6 Auditoria, notificação, documento e portabilidade

```mermaid
classDiagram
    direction LR

    class RegistroAuditoria {
        <<entidade · auditoria · somente INSERT>>
        +UUID id
        +UUID tenantId
        +UUID usuarioId
        +String acao
        +String entidade
        +UUID entidadeId
        +Instant ocorridoEm
        +JSON dadosAlterados
    }
    class AuditoriaListener {
        <<@ApplicationModuleListener>>
        +aoOcorrerEvento(EventoDominio evento) void
    }
    class Notificacao {
        <<entidade · des. · proposta>>
        +UUID usuarioId
        +String mensagem
        +boolean lida
        +Instant criadaEm
        +marcarComoLida() void
    }
    class NotificacaoListener {
        <<@ApplicationModuleListener>>
        +aoDelegarAtividade(AtividadeDelegadaEvent evento) void
    }
    class Documento {
        <<entidade · des. · proposta>>
        +String nomeArquivo
        +String tipoConteudo
        +long tamanho
        +String chaveStorage
        +TipoVinculo vinculo
        +UUID vinculoId
    }
    class TipoVinculo {
        <<enumeration>>
        CLIENTE
        PROCESSO
        ATIVIDADE
    }
    class SolicitacaoPortabilidade {
        <<entidade · des. · proposta>>
        +UUID jobId
        +TipoSolicitacao tipo
        +Set~String~ conjuntos
        +StatusJob status
        +String arquivoZip
    }
    class TipoSolicitacao {
        <<enumeration>>
        BACKUP
        EXPORTACAO
    }

    AuditoriaListener ..> RegistroAuditoria : cria
    NotificacaoListener ..> Notificacao : cria
    Documento --> TipoVinculo
    SolicitacaoPortabilidade --> TipoSolicitacao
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
    participant C as AutenticacaoController
    participant UC as AutenticarUseCase
    participant R as UsuarioRepository
    participant PE as PasswordEncoder
    participant J as JwtEncoder

    U->>SPA: informa e-mail e senha
    SPA->>C: POST /api/autenticacao/login
    C->>UC: executar(AutenticarCommand)
    UC->>R: buscarPorEmail(email)
    Note over R: exceção controlada: login ocorre<br/>antes de existir tenant no contexto
    R-->>UC: Optional de Usuario
    alt muitas tentativas
        UC-->>C: TentativasExcedidasException
        C-->>SPA: 429 Too Many Requests
    else usuário inexistente, inativo ou senha incorreta
        UC->>PE: matches(senha, senhaHash)
        PE-->>UC: false
        UC-->>C: CredenciaisInvalidasException
        C-->>SPA: 401 (mensagem genérica)
    else credenciais válidas
        UC->>PE: matches(senha, senhaHash)
        PE-->>UC: true
        UC->>J: emitir(sub = usuarioId, tenant_id)
        J-->>UC: token JWT
        UC-->>C: token
        C-->>SPA: 200 OK + JWT
        SPA-->>U: Dashboard
    end
```

### 6.2 Requisição autenticada e isolamento multi-tenant (RF08, RF09)

Cenário: João (Escritório A) tenta acessar um processo do Escritório B manipulando o ID na URL.

```mermaid
sequenceDiagram
    autonumber
    actor J as João (Escritório A)
    participant SEC as Spring Security
    participant TC as TenantContext
    participant C as ProcessoController
    participant UC as ConsultarProcessoUseCase
    participant R as JpaProcessoRepository
    participant DB as PostgreSQL (RLS)

    J->>SEC: GET /api/processos/{id do Escritório B}<br/>Authorization: Bearer JWT
    SEC->>SEC: valida assinatura e validade do JWT
    SEC->>TC: tenant_id = A (lido do token)
    SEC->>SEC: @PreAuthorize PROCESSO_VISUALIZAR
    alt sem permissão
        SEC-->>J: 403 Forbidden
    else com permissão
        SEC->>C: encaminha requisição
        C->>UC: executar(ConsultarProcessoQuery)
        UC->>R: buscarPorId(id)
        R->>DB: set_config('app.tenant_id', 'A')
        R->>DB: SELECT ... WHERE id = ? AND tenant_id = 'A'
        Note over DB: camada 1: filtro @TenantId<br/>camada 2: política RLS
        DB-->>R: nenhuma linha
        R-->>UC: Optional.empty()
        UC-->>C: RecursoNaoEncontradoException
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
    participant UC as DelegarAtividadeService
    participant ID as IdentidadeApi
    participant R as AtividadeRepository
    participant A as Atividade
    participant EV as Event Publication Registry
    participant N as NotificacaoListener
    participant AU as AuditoriaListener

    G->>C: POST /api/atividades/{id}/delegar
    Note over C: @PreAuthorize ATIVIDADE_DELEGAR
    C->>UC: executar(DelegarAtividadeCommand)
    UC->>ID: usuarios([responsavelId])
    alt responsável inativo ou de outro escritório
        ID-->>UC: vazio ou ativo = false
        UC-->>C: ResponsavelInvalidoException
        C-->>G: 422 Unprocessable Entity
    else responsável válido
        ID-->>UC: true
        UC->>R: buscarPorId(atividadeId)
        R-->>UC: Atividade
        UC->>A: delegar(responsavelId)
        A-->>UC: AtividadeDelegadaEvent
        UC->>R: salvar(atividade)
        UC->>EV: publishEvent(AtividadeDelegadaEvent)
        UC-->>C: ok
        C-->>G: 204 No Content
        Note over EV: após o commit da transação
        EV-)N: AtividadeDelegadaEvent (des.)
        N->>N: cria Notificacao para o responsável
        EV-)AU: AtividadeDelegadaEvent
        AU->>AU: grava RegistroAuditoria
    end
```

### 6.4 Registrar pagamento de conta a receber (RF30, RN19, RN20, RN21)

```mermaid
sequenceDiagram
    autonumber
    actor P as Proprietário
    participant C as ContaReceberController
    participant UC as RegistrarPagamentoService
    participant R as ContaReceberRepository
    participant CR as ContaReceber
    participant RR as ReceitaRepository
    participant EV as Event Publication Registry
    participant AU as AuditoriaListener

    P->>C: POST /api/financeiro/contas-receber/{id}/pagamentos<br/>data, valor, forma
    Note over C: @PreAuthorize FINANCEIRO_PAGAMENTO_REGISTRAR
    C->>UC: executar(RegistrarPagamentoCommand)
    UC->>R: buscarPorId(contaId)
    R-->>UC: ContaReceber
    UC->>CR: registrarPagamento(data, valor, forma)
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
        UC->>R: salvar(conta)
        UC->>RR: salvar(Receita com pagamentoId)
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
        subgraph docker["«ambiente de execução» Docker"]
            spa["«contêiner»<br/>Aplicação web"]
            app["«contêiner»<br/>Backend Spring Boot 4.2.0<br/>Java 25 · Spring Modulith 2.2"]
            db[("«contêiner»<br/>PostgreSQL<br/>schema compartilhado + RLS<br/>Flyway · event_publication")]
        end
    end

    email["«sistema externo»<br/>Serviço de e-mail (des.)"]
    storage["«sistema externo»<br/>Storage de arquivos (des.)"]
    tribunais["«sistema externo»<br/>APIs dos tribunais (fora do MVP)"]

    browser -- "HTTPS" --> spa
    browser -- "HTTPS / JSON + JWT" --> app
    app -- "JDBC" --> db
    app -.->|"SMTP / API"| email
    app -.->|"API"| storage
    app -.->|"futuro"| tribunais
```

---

## Pendências relacionadas

- Confirmar os nomes marcados como **(proposta)**: `IdentidadeApi`, entidades de `notificacao`, `documento` e `portabilidade`, e a superclasse `Conta`.
- Definir os valores de `StatusPrazo`.
- Retorno de `BLOQUEADA` definido: a atividade volta ao status anterior ao bloqueio, guardado em `statusAnterior` (RN15).
- Classificar prazos e audiências (RF16, RF17) como obrigatórios ou desejáveis.
- Atualizar os diagramas quando o código for implementado (a fonte da verdade passa a ser o código e a documentação gerada pelo Spring Modulith – `Documenter`).
