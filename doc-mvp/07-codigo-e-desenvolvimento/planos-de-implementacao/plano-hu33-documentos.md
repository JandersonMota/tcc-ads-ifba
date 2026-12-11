# Plano de Implementação – HU33 (Anexar documentos)

> **Escopo:** MVP (TCC), desejável · **Status:** Concluída (PR #48) · **Criado em:** 03/12/2026 · **Atualizado em:** 03/12/2026

## 1. A história

> **HU33:** Anexar documentos. *(EP13, RF36, desejável)*

O backlog só tinha o título e o RF36 ("anexar documentos (upload/download) a cliente, processo ou atividade"). Os critérios foram escritos na implementação, com as decisões do autor abaixo.

**Requisitos relacionados:** RF36, RN02, RN09 (espaço do plano), RF31 (contrato assinado, HU31), CT185 a CT191.

**Ponto de partida:** HU32 concluída na `main` (PR #47, `def1a3a`).

---

## 2. Decisões

**D1. Armazenamento atrás de uma porta, em disco ou S3** *(decidido pelo autor em 03/12/2026; [ADR-017](../../04-arquitetura-e-design-tecnico/adrs.md))*. Metadados na tabela `documento` (`V26`, RLS); conteúdo na porta `ArmazenamentoDeArquivos`, com dois adaptadores escolhidos por `juridora.armazenamento.tipo`: `DISCO` (padrão, pasta local) e `S3` (AWS SDK v2; AWS S3, MinIO ou Cloudflare R2). A chave é `<tenant>/<uuid>`, gerada pela aplicação.

**D2. Donos: cliente, processo, atividade e contrato** *(decidido pelo autor em 03/12/2026)*. O RF36 mais o contrato, para o arquivo assinado prometido na HU31. Um dono por documento, referenciado pelo ID (sem FK, outros módulos), conferido e travado (`FOR SHARE`) pela API pública do módulo dono. Qualquer status do dono serve.

**D3. A permissão do dono** *(decidido pelo autor em 03/12/2026)*. Sem permissão nova: ver, listar e baixar com o `*_VISUALIZAR` do dono; anexar e excluir com o `*_EDITAR` (no contrato, `FINANCEIRO_*`). As rotas ficam debaixo do dono (`/api/clientes/{id}/documentos`...).

**D4. Limites e regras do arquivo** *(decidido pelo autor em 03/12/2026)*. Até 25 MB (`413`); lista de tipos aceitos pela extensão, com a assinatura do começo do conteúdo conferida (`415`); tipo de conteúdo definido pelo servidor; SHA-256 guardado; espaço do plano Free de 1 GB por escritório (RN09, `422`, trava consultiva classe 4). Download sempre como anexo (`attachment`, `nosniff`, `no-store`, `ETag` do hash). Recomendações do OWASP File Upload Cheat Sheet.

**D5. Ordem do upload.** Confere nome, tipo, tamanho e assinatura; confere o dono e o espaço sem trava; grava o conteúdo fora de transação (calculando o SHA-256); numa transação curta, trava o dono e o espaço e grava os metadados. Falhou, o conteúdo é apagado. Na exclusão, o conteúdo sai depois do commit.

**D6. O dono excluído leva os documentos.** O `DonosExcluidosListener` (assíncrono, depois do commit, como a auditoria) ouve `ClienteExcluidoEvent`, `ProcessoExcluidoEvent`, `AtividadeExcluidaEvent` e `ContratoExcluidoEvent`. Como quem anexa trava o dono, nenhum documento fica sem dono.

**D7. Imutável e auditado.** O documento não é editado (trocar é excluir e anexar). Auditoria `DOCUMENTO_ANEXADO` e `DOCUMENTO_EXCLUIDO` (entidade `DOCUMENTO`); os que saem com o dono não geram registro próprio.

**Fora do escopo:** versionamento de documentos, pastas e etiquetas, pré-visualização e abertura no navegador, busca no conteúdo (OCR), antivírus, URLs pré-assinadas, upload em partes acima de 25 MB, anexos em comentário, assinatura digital pela aplicação, cotas por usuário.

---

## 3. Contrato da API

```
GET    /api/{dono}/{id}/documentos                               200 | 404         *_VISUALIZAR do dono
POST   /api/{dono}/{id}/documentos              (multipart)      201 | 400 | 404 | 413 | 415 | 422   *_EDITAR do dono
GET    /api/{dono}/{id}/documentos/{documentoId}                 200 | 404         *_VISUALIZAR do dono
GET    /api/{dono}/{id}/documentos/{documentoId}/conteudo        200 | 404         *_VISUALIZAR do dono
DELETE /api/{dono}/{id}/documentos/{documentoId}                 204 | 404         *_EDITAR do dono
```

`{dono}`: `clientes`, `processos`, `atividades`, `financeiro/contratos`. Detalhes em [Especificação da API](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md), seção "Documentos (HU33)".

---

## 4. Código

| Pacote | Classes |
|---|---|
| `documento` (API pública) | `DocumentoAnexadoEvent`, `DocumentoExcluidoEvent`, `DadosDocumento` |
| `documento.dominio` | `Documento`, `TipoVinculo`, `TipoDeArquivo`, `ArquivoRecebido`, `DocumentoRepositorio`, exceções |
| `documento.aplicacao` | `DocumentosServico`, `ConferenciaDoDono`, `ArmazenamentoDeArquivos` (porta), `ArquivoEnviado`, `LimiteDeArmazenamentoAtingidoException` |
| `documento.adaptador.entrada.web` | `DocumentosDoClienteController`, `DocumentosDoProcessoController`, `DocumentosDaAtividadeController`, `DocumentosDoContratoController`, `RotasDeDocumentos`, `DocumentoResponse` |
| `documento.adaptador.entrada.evento` | `DonosExcluidosListener` |
| `documento.adaptador.saida` | `JpaDocumentoRepositorio`, `ArmazenamentoEmDisco`, `ArmazenamentoS3` |
| `documento.configuracao` | `ArmazenamentoConfiguracao`, `PropriedadesArmazenamento` |
| Outros módulos | `ProcessoApi.existe`, `AtividadeApi.travarParaVinculo`, `FinanceiroApi.contratoExiste`/`travarContratoParaVinculo`, `LimitesDoPlano.armazenamento`, `AcaoAuditoria.DOCUMENTO_*`, 413/415 no `TratadorErros` |

Migração `V26__criar_documento.sql`; a próxima é a `V27`. Dependência nova: `software.amazon.awssdk:s3` (BOM 2.59.16).

---

## 5. Testes

- `TipoDeArquivoTest` (3), `DocumentoTest` (4), `ArmazenamentoEmDiscoTest` (3).
- `ArmazenamentoS3IT` (2): S3-compatível em contêiner (Adobe S3Mock; a imagem do MinIO deixou de ser publicada).
- `DocumentosIT` (PostgreSQL real, CT185 a CT191).
- `ControleDeAcessoIT`: as 20 rotas novas (cinco por dono).

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios da HU33.
- `documento-de-requisitos.md`: RF36. `regras-de-negocio.md`: RN09 com o espaço de documentos.
- `especificacao-da-api.md`: rotas, 413 e 415, seção "Documentos (HU33)".
- `adrs.md`: ADR-017. `documento-de-arquitetura.md`: módulo `documento` e armazenamento. `modelo-de-dados.md`: tabela `documento` e `V26`. `diagramas-uml.md`: classe `Documento`.
- `matriz-de-permissoes.md`: documentos seguem a permissão do dono.
- `casos-de-teste.md`: CT185 a CT191.
- `manual-do-usuario.md`: §9 Documentos.
- Backend: `CLAUDE.md`.

---

## 7. Situação (03/12/2026)
- Implementada na branch `feat/documentos`, a partir da `main` (`def1a3a`): commit `bfd0e38`, mergeada na `main` pelo PR #48 (`a2ea386`) com o CI verde. HU33 concluída.
