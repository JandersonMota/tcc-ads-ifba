# Plano de Implementação – HU35 (Backup e exportação dos dados do escritório)

> **Escopo:** MVP (TCC), desejável · **Status:** Concluída (PR #50) · **Criado em:** 03/12/2026 · **Atualizado em:** 03/12/2026

## 1. A história

> **HU35:** Backup e exportação dos dados do escritório. *(EP14, RF38, RF39, desejável)*

O backlog só tinha o título, o RF38 ("backup completo, somente proprietário"), o RF39 ("exportar, parcial ou total"), o RN25 (backup manual, só o proprietário, com todos os dados) e o RN26 (exportação parcial ou total, em ZIP). Os critérios foram escritos na implementação, com as decisões do autor abaixo.

**Requisitos relacionados:** RF38, RF39, RN02, RN04, RN25, RN26, ADR-006, ADR-017, CT200 a CT204.

**Ponto de partida:** HU34 concluída na `main` (PR #49, `1df6812`).

---

## 2. Decisões

**D1. Assíncrono, com tarefa** *(decidido pelo autor em 03/12/2026)*. O pedido responde `202` com a solicitação `PENDENTE`; o pacote é gerado em segundo plano, depois do commit, e fica 7 dias no armazenamento de arquivos. O proprietário acompanha a situação e baixa por uma rota própria. Um pedido por vez no escritório.

**D2. Backup em JSON, exportação em CSV ou JSON** *(decidido pelo autor em 03/12/2026)*. O backup leva todos os conjuntos, uma tabela JSON por arquivo, os arquivos dos documentos e um `manifesto.json` com versão e SHA-256 de cada arquivo. A exportação leva os conjuntos escolhidos, em CSV para planilha (como os relatórios da HU32) ou JSON.

**D3. Sem restauração** *(decidido pelo autor em 03/12/2026)*. Importar um backup fica fora do MVP; o manifesto versionado deixa a porta aberta.

**D4. Só o proprietário** (RN04, RN25). As rotas exigem `hasRole('PROPRIETARIO')`: o pacote leva todos os dados do escritório, inclusive dados pessoais (LGPD). A RN26 não dizia quem exporta; a exportação seguiu o backup.

**D5. Cada módulo exporta as suas tabelas** (ADR-006 revista). O contrato fica no `compartilhado.exportacao` (`FonteDeExportacao`, `SaidaDaExportacao`, `ConjuntoDeDados`, `ValorJson`); cada módulo o implementa no seu `adaptador.saida.persistencia`, com o `LeitorDeTabelas` (`compartilhado.infraestrutura.exportacao`: JDBC com cursor, só o tenant da transação, sem `tenant_id`). A `portabilidade` recebe a lista de fontes por injeção e não depende de nenhum módulo. Não saem: `senha_hash`, `sessoes_validas_desde`, `chave_armazenamento` e as notificações (do usuário, não do escritório).

**D6. Um retrato só.** Todas as fontes são lidas numa transação só leitura `REPEATABLE READ`: o pacote é consistente entre módulos. O ZIP é escrito num arquivo temporário (nada inteiro na memória) e depois enviado ao armazenamento (chave `<tenant>/<uuid>`).

**D7. Armazenamento compartilhado.** A porta `ArmazenamentoDeArquivos` e os adaptadores de disco e S3 (ADR-017) saíram do `documento` para o `compartilhado` (`compartilhado.armazenamento`, `compartilhado.infraestrutura.armazenamento`), para a `portabilidade` guardar os pacotes sem depender do `documento`.

**D8. Falhas e manutenção.** Erro na geração → `FALHOU` com mensagem genérica (o detalhe fica no log) e o que foi gravado é apagado. A rotina agendada (`juridora.portabilidade.intervalo-manutencao`, 1 h) chama `encerrar_solicitacoes_portabilidade()` (`SECURITY DEFINER`, como na `V6` e na `V27`): concluída vencida → `EXPIRADA` (o arquivo é apagado); pendente ou em andamento parada há mais de 2 horas → `FALHOU`. Se a aplicação reiniciar antes de começar, o Event Publication Registry entrega o evento de novo.

**D9. Download seguro e auditado.** ZIP sempre como anexo, `ETag` com o SHA-256 e `no-store`. Pedir e baixar entram na auditoria (`PORTABILIDADE_SOLICITADA`, `PORTABILIDADE_BAIXADA`, entidade `PORTABILIDADE`). Expirado → `410` (`RecursoExpiradoException`, nova no `compartilhado.excecao`).

---

## 3. Contrato da API

| Método | Caminho | Resposta |
|---|---|---|
| POST | `/api/portabilidade/backups` | `202` + `Location`; `409` `portabilidade-em-andamento` |
| POST | `/api/portabilidade/exportacoes` | `{conjuntos, formato}` → `202`; `400` se vazio ou desconhecido |
| GET | `/api/portabilidade/solicitacoes` | página, do mais recente |
| GET | `/api/portabilidade/solicitacoes/{id}` | `200`; `404` `solicitacao-nao-encontrada` |
| GET | `/api/portabilidade/solicitacoes/{id}/arquivo` | ZIP; `409` `arquivo-indisponivel`; `410` `arquivo-expirado` |

Detalhes em `especificacao-da-api.md`, seção "Backup e exportação (HU35)".

---

## 4. Código

- **Migração `V28__criar_solicitacao_portabilidade.sql`:** tabela `solicitacao_portabilidade`, `CHECK`s, índice único parcial de um pedido em andamento por escritório, RLS e a função de manutenção.
- **`compartilhado`:** armazenamento movido; `exportacao` (contrato); `infraestrutura.exportacao.LeitorDeTabelas`; `excecao.RecursoExpiradoException` (410 no `TratadorErros`).
- **Fontes:** `ExportacaoDoEscritorio`, `ExportacaoDosUsuarios` (identidade), `ExportacaoDosGrupos` (autorizacao), `ExportacaoDosClientes`, `ExportacaoDosProcessos`, `ExportacaoDasAtividades`, `ExportacaoDoFinanceiro`, `ExportacaoDosDocumentos` (com os arquivos), `ExportacaoDaAuditoria`.
- **`portabilidade`:** eventos públicos `PortabilidadeSolicitadaEvent` e `ArquivoDePortabilidadeBaixadoEvent`; domínio `SolicitacaoDePortabilidade` (+ `TipoSolicitacao`, `FormatoDosDados`, `StatusSolicitacao`, exceções, `SolicitacaoRepositorio`); aplicação `PortabilidadeServico`, `GerarPacoteServico`, porta `EmpacotadorDeDados`; adaptadores `PortabilidadeController`, `GerarPacoteListener`, `ManutencaoPortabilidadeAgendamento`, `JpaSolicitacaoRepositorio`, `EmpacotadorZip`/`PacoteZip`/`TabelaEmJson`/`TabelaEmCsv`.
- **`auditoria`:** `PORTABILIDADE_SOLICITADA`, `PORTABILIDADE_BAIXADA`, `EntidadeAuditada.PORTABILIDADE`.

---

## 5. Testes

- `PortabilidadeIT` (CT200 a CT204): backup completo aberto e conferido pelo manifesto, exportação CSV parcial, isolamento, um por vez / indisponível / expirado / manutenção, só o proprietário e validação.
- `PacoteZipTest` (JSON, CSV, contra fórmula, nomes limpos, ordem das entradas) e `SolicitacaoDePortabilidadeTest` (ciclo de vida).
- `ControleDeAcessoIT`: as cinco rotas, só o proprietário. `ArmazenamentoEmDiscoTest` e `ArmazenamentoS3IT` mudaram de pacote.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios da HU35.
- `documento-de-requisitos.md`: RF38, RF39. `regras-de-negocio.md`: RN26.
- `especificacao-da-api.md`: rotas, `410` e seção "Backup e exportação (HU35)".
- `modelo-de-dados.md`: tabela `solicitacao_portabilidade` e `V28`. `adrs.md`: implementação da ADR-006 e nota na ADR-017. `documento-de-arquitetura.md`: módulo `portabilidade`. `diagramas-uml.md`: `SolicitacaoDePortabilidade`, `FonteDeExportacao`.
- `matriz-de-permissoes.md`: só o proprietário.
- `casos-de-teste.md`: CT200 a CT204.
- `manual-do-usuario.md`: §11 Backup e exportação.
- Backend: `CLAUDE.md`.

---

## 7. Situação (03/12/2026)
- Implementada na branch `feat/portabilidade`, a partir da `main` (`1df6812`): commit `6aaeb3c`, mergeada na `main` pelo PR #50 (`e572306`) com o CI verde. HU35 concluída.
