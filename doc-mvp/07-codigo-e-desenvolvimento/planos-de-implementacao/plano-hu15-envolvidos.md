# Plano de Implementação – HU15 (Envolvidos do processo)

> **Escopo:** MVP (TCC) · **Status:** Concluída (PR #28, `298253a`) · **Criado em:** 29/11/2026 · **Atualizado em:** 29/11/2026

## 1. A história

> **HU15:** Como advogado, quero vincular clientes, partes e advogados responsáveis a um processo para refletir todos os envolvidos. *(EP06, 5 pontos)*

**Critérios de aceitação** (escritos nesta HU, porque o backlog só tinha a história; decisões do autor em 29/11/2026, ver D1 a D4)
1. Dado que tenho `PROCESSO_EDITAR`, quando informo a lista de clientes de um processo, então ela substitui a atual; lista vazia desvincula todos, porque o cliente não é obrigatório.
2. Só cliente ativo do escritório entra no processo; desativado, de outro escritório ou inexistente → `422`. Quem já estava vinculado continua, mesmo se for desativado depois.
3. Dado que tenho `PROCESSO_EDITAR`, quando informo os advogados responsáveis, então eles substituem os atuais; só usuário ativo do escritório entra (qualquer grupo), senão `422`.
4. Dado que tenho `PROCESSO_EDITAR`, cadastro, edito e removo partes com nome, tipo de pessoa (PF/PJ), polo (ativo, passivo, terceiro) e documento opcional; documento inválido → `400`, repetido no mesmo processo → `409`.
5. Dado que tenho `PROCESSO_VISUALIZAR`, vejo os envolvidos do processo: clientes e advogados com nome e situação, partes por polo e nome.
6. Cliente vinculado a processo, em qualquer status, não pode ser excluído (`422`, RN13); pode ser desativado. Excluir o processo leva os vínculos e as partes.
7. Processo de outro escritório responde `404` em toda rota (RN02). Cada mudança fica na auditoria do processo (HU12).

**Requisitos relacionados:** RF12 (advogados responsáveis), RF13, RF14, RN02, RN10, RN12, RN13, Matriz de Permissões.

**Ponto de partida:** HU14 na `main` (PR #27, `369e0c0`).

---

## 2. Decisões

**D1. Cliente opcional** *(decidido pelo autor em 29/11/2026)*. Como na HU14 (só o número é obrigatório), o processo pode ficar sem cliente e ganhar os vínculos depois. `PUT /clientes` aceita lista vazia.

**D2. Só cliente ativo entra; o vínculo antigo fica** *(decidido pelo autor em 29/11/2026)*. Vincular cliente desativado → `422` (`/problemas/cliente-nao-vinculavel`), com a orientação de reativá-lo. Desativar um cliente já vinculado não mexe no processo (a RN13 permite desativar), e ele aparece nos envolvidos com `ativo = false`. A conferência vale só para os clientes novos da lista.

**D3. Advogado responsável é qualquer usuário ativo do escritório** *(decidido pelo autor em 29/11/2026)*. O grupo não importa (o estagiário também pode acompanhar o processo). Usuário desativado, de outro escritório ou inexistente → `422` (`/problemas/advogado-nao-vinculavel`). Quem já era responsável continua se for desativado depois.

**D4. Documento da parte opcional e validado** *(decidido pelo autor em 29/11/2026)*. Nome, tipo de pessoa e polo são obrigatórios; o documento não, porque nem sempre se conhece o da parte contrária. Quando vem, é um CPF (PF) ou CNPJ (PJ, inclusive alfanumérico) válido, gravado sem pontuação, e não se repete no mesmo processo (`409`, `/problemas/documento-da-parte-repetido`). A validação saiu do `Documento` do cliente para `compartilhado.dominio.CpfCnpj`, usada pelos dois módulos.

**D5. Sem ciclo entre `cliente` e `processo`.** O processo consulta o cliente pela nova `ClienteApi` (`travarParaVinculo`, `resumos`); para a RN13, o cliente pergunta pela porta `VinculosDoCliente`, declarada no `cliente` e implementada pelo `processo` (o mesmo padrão de `MembrosDoGrupo`, HU09). A dependência fica só `processo → cliente`.

**D6. Concorrência da RN13.** Ao vincular, cada cliente novo é travado para leitura (`FOR SHARE`); ao excluir, o cliente é travado para escrita (`FOR UPDATE`) antes de conferir os vínculos. Quem chega depois espera: a exclusão enxerga o vínculo gravado, ou o vínculo não encontra mais o cliente excluído. As mudanças nos envolvidos travam o processo (`FOR UPDATE`), uma de cada vez.

**D7. Advogados pela `IdentidadeApi`.** A nova `IdentidadeApi.usuarios(ids)` devolve `UsuarioResumo` (id, nome, e-mail, ativo), sem senha nem grupo. `identidade` não depende de `processo`.

**D8. Rotas.** Clientes e advogados são conjuntos substituídos inteiros (`PUT`, como as permissões do grupo na HU09); IDs repetidos contam uma vez. As partes são sub-recursos com CRUD (`POST`, `PUT`, `DELETE /partes/{parteId}`). `GET /envolvidos` traz tudo para a aba Envolvidos do wireframe. Até 50 clientes, 50 advogados e 50 partes por processo (`400` além disso). Valem para processo em qualquer status.

**D9. Modelo.** Clientes e advogados são `@ElementCollection` de IDs em `processo_cliente` e `processo_advogado`, com `tenant_id` por `DEFAULT` da transação, como em `grupo_permissao`. `Parte` é entidade do agregado `Processo` (`@OneToMany`, `orphanRemoval`). As três tabelas têm RLS e saem com o processo (`ON DELETE CASCADE`). Sem chave estrangeira para `cliente` e `usuario` (módulos diferentes).

**D10. Auditoria.** A entidade é o processo, para o histórico dele mostrar quem entrou e saiu: `PROCESSO_CLIENTES_ALTERADOS` e `PROCESSO_ADVOGADOS_ALTERADOS` (listas de IDs antes e depois, só quando o conjunto muda), `PROCESSO_PARTE_ADICIONADA`, `PROCESSO_PARTE_ALTERADA` (só os campos que mudaram) e `PROCESSO_PARTE_REMOVIDA`, sempre com o `parteId`.

**Fora do escopo:** movimentações (HU16), processos do cliente (HU17), prazos e audiências (a classificar). O cliente vinculado não vira parte automaticamente: são cadastros diferentes.

---

## 3. Contrato

```
GET    /api/processos/{id}/envolvidos                 200 | 404                     PROCESSO_VISUALIZAR
PUT    /api/processos/{id}/clientes                   200 | 400 | 404 | 422         PROCESSO_EDITAR
PUT    /api/processos/{id}/advogados                  200 | 400 | 404 | 422         PROCESSO_EDITAR
GET    /api/processos/{id}/partes                     200 | 404                     PROCESSO_VISUALIZAR
POST   /api/processos/{id}/partes                     201 | 400 | 404 | 409         PROCESSO_EDITAR
PUT    /api/processos/{id}/partes/{parteId}           200 | 400 | 404 | 409         PROCESSO_EDITAR
DELETE /api/processos/{id}/partes/{parteId}           204 | 404                     PROCESSO_EDITAR
DELETE /api/clientes/{id}                             passa a responder 422 se vinculado (RN13)

PUT /clientes   { "clienteIds": [uuid] }    → [ { id, tipo, nome, documento, ativo } ]
PUT /advogados  { "advogadoIds": [uuid] }   → [ { id, nome, email, ativo } ]
parte           { nome, tipoPessoa (PF|PJ), documento?, polo (ATIVO|PASSIVO|TERCEIRO) } → { id, ... }
envolvidos      { clientes: [...], advogados: [...], partes: [...] }
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `processo`
| Pacote | Classes |
|---|---|
| raiz (API) | `DadosParte`, `ProcessoClientesAlteradosEvent`, `ProcessoAdvogadosAlteradosEvent`, `ProcessoParteAdicionadaEvent`, `ProcessoParteAlteradaEvent`, `ProcessoParteRemovidaEvent` |
| `dominio.modelo` | `Processo` (clientes, advogados e partes), `Parte`, `Polo`, `TipoPessoa`, `ParteNaoEncontradaException`, `DocumentoDaParteRepetidoException` |
| `dominio.repositorio` | `ProcessoRepositorio.buscarParaAlterar` (`FOR UPDATE`) |
| `aplicacao.comando` | `SalvarParteComando` |
| `aplicacao.casodeuso` | `DefinirClientesDoProcessoCasoDeUso`, `DefinirAdvogadosDoProcessoCasoDeUso`, `AdicionarParteCasoDeUso`, `AlterarParteCasoDeUso`, `RemoverParteCasoDeUso`, `ClienteNaoVinculavelException`, `AdvogadoNaoVinculavelException` |
| `aplicacao.consulta` | `ConsultarEnvolvidosCasoDeUso`, `DadosEnvolvidos`, `DadosDaParte` |
| `adaptador.entrada.web` | `EnvolvidosController`, `DefinirClientesRequest`, `DefinirAdvogadosRequest`, `ParteRequest`, `ParteResponse`, `EnvolvidosResponse` |
| `adaptador.saida.persistencia` | `JpaVinculosDoCliente` (porta do cliente); `JpaProcessoRepositorio` grava com `flush` para as partes novas ganharem ID |

### `cliente`
- API: `ClienteApi`, `ClienteResumo` e a porta `VinculosDoCliente`; `ClienteFachada` implementa a API.
- `GestaoClientesServico.excluir` trava o cliente e recusa com `ClienteVinculadoAProcessoException` (`422`, `/problemas/cliente-vinculado-a-processo`).

### `identidade`
- API: `IdentidadeApi`, `UsuarioResumo`; `IdentidadeFachada` implementa.

### `compartilhado`
- `dominio.CpfCnpj`: validação de CPF e CNPJ que era do `Documento` do cliente.

### `auditoria`
- Cinco valores `PROCESSO_*` novos em `AcaoAuditoria` e os métodos no `AuditoriaListener`.

### Banco
- `V12__criar_envolvidos_processo.sql`: `processo_cliente`, `processo_advogado` e `parte`, com `tenant_id`, índices começando pelo tenant, RLS e `ON DELETE CASCADE` para o processo; `uk_parte_documento` e `CHECK` do tipo, do documento e do polo. A próxima migração passa a ser a `V13`.

---

## 5. Testes

- `EnvolvidosDoProcessoTest`: substituição dos conjuntos, lista nula, com item vazio ou acima do máximo, documento validado e sem pontuação, documento repetido, ordem por polo e nome, edição, remoção e alteração inválida sem efeito.
- `EnvolvidosCasosDeUsoTest`: só cliente e advogado ativos entram, vínculo antigo continua sem nova conferência, eventos só quando algo muda, 404 e parte inválida sem gravar.
- `GestaoClientesServicoTest`: cliente vinculado não é excluído (RN13).
- `EnvolvidosIT` (PostgreSQL real, RLS, 11 cenários): CT30 e CT31, cliente desativado e de outro escritório, `400` das listas, advogados ativos, CRUD de partes, `400` e `409`, parte de outro processo, exclusão do processo levando os vínculos, `404` entre escritórios e auditoria.
- `ControleDeAcessoIT`: as sete rotas entram na tabela e no teste de `404`; `RlsTodaTabelaNegocioIT`: as três tabelas entram na lista conhecida.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU15.
- `regras-de-negocio.md`: RN12 e RN13 implementadas.
- `casos-de-teste.md`: CT30 e CT31 detalhados e CT95 a CT100.
- `especificacao-da-api.md`: rotas dos envolvidos, seção "Envolvidos do processo (HU15)", RN13 no `DELETE` do cliente e ações novas da auditoria.
- `modelo-de-dados.md`: as três tabelas e a ordem das migrações.
- `matriz-de-permissoes.md`: o que `PROCESSO_VISUALIZAR` e `PROCESSO_EDITAR` liberam nos envolvidos.
- `diagramas-uml.md`: `IdentidadeApi.usuarios`, `ClienteApi` e `VinculosDoCliente`.
- Backend: `CLAUDE.md`.

---

## 7. Situação (29/11/2026)
- Implementada na branch `feat/envolvidos-processo`, a partir da `main` (`369e0c0`).
- `./mvnw verify` verde: 206 testes unitários/arquitetura e 189 de integração (`EnvolvidosIT` com 11).
