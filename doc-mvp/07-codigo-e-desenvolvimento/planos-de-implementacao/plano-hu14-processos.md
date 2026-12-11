# Plano de Implementação – HU14 (Cadastro de processos)

> **Escopo:** MVP (TCC) · **Status:** Concluída (PR #27, `369e0c0`) · **Criado em:** 29/11/2026 · **Atualizado em:** 29/11/2026

## 1. A história

> **HU14:** Como advogado, quero cadastrar um processo com seus dados (número CNJ, tribunal, vara etc.) para acompanhá-lo. *(EP06, 5 pontos)*

**Critérios de aceitação** (os dois primeiros já estavam no backlog; os demais foram escritos nesta HU, com as decisões do autor em 29/11/2026, ver D1 e D2)
1. Número CNJ em formato inválido (formato, dígito verificador, segmento ou tribunal inexistente) → `400`.
2. Número CNJ já cadastrado no mesmo escritório, em qualquer status → `409`; em outro escritório → permitido (RN11).
3. Dado que tenho `PROCESSO_CRIAR`, quando cadastro um processo só com o número ou com os demais dados, então ele começa ativo e o tribunal sai do número.
4. Dado que tenho `PROCESSO_VISUALIZAR`, quando listo os processos, então vejo os do meu escritório, do mais recente ao mais antigo, com busca por número, classe ou assunto e filtro por status.
5. Dado que tenho `PROCESSO_EDITAR`, posso editar os dados e suspender, desativar ou reativar o processo; com `PROCESSO_EXCLUIR`, excluo de vez.
6. Todo processo conta no limite do plano, qualquer que seja o status (Free: 50); cadastrar além dele → `422`, e só a exclusão libera vaga (RN09).
7. Processo de outro escritório responde `404` em toda operação e nunca aparece na lista (RN02); `tenantId` enviado no corpo é ignorado. Cada mudança fica na auditoria (HU12).

**Requisitos relacionados:** RF12, RN02, RN09, RN11, Matriz de Permissões.

**Ponto de partida:** HU13 na `main` (PR #26, `48fe77f`). O módulo `processo` só tinha os pacotes vazios.

---

## 2. Decisões

**D1. CRUD completo dos dados do processo** *(decidido pelo autor em 29/11/2026)*. A história fala em cadastrar, mas o RF12 fala em gerenciar: a HU14 lista, consulta, cadastra, edita, muda o status e exclui, como a HU13 fez com os clientes. Clientes, partes e advogados responsáveis ficam para a HU15, e movimentações para a HU16.

**D2. Todo processo conta no limite do plano** *(decidido pelo autor em 29/11/2026)*. O RN09 dizia que arquivados não contavam; o autor preferiu a mesma regra dos clientes (HU13): o limite conta todos os processos cadastrados, qualquer que seja o status, e só a exclusão libera vaga. Mudar o status não confere o limite. A configuração passou de `juridora.planos.free.processos-ativos` para `juridora.planos.free.processos` (`LimitesDoPlano.processos`). Mensagem do `422`: "O plano do escritório permite até 50 processos. Para cadastrar outro processo, exclua um processo para liberar espaço."

**D3. Número CNJ validado e sem máscara (RN11).** `NumeroCnj` aceita a entrada com ou sem pontuação e guarda os 20 dígitos; a resposta devolve o número formatado (`NNNNNNN-DD.AAAA.J.TR.OOOO`), que é como o advogado o reconhece. O dígito verificador segue o Anexo VIII da Resolução CNJ 65/2008: `DD = 98 − (NNNNNNN AAAA J TR OOOO 00 mod 97)`. Os exemplos antigos da documentação (`0001234-56...` e `0009876-12...`) tinham dígito errado e foram corrigidos para `0001234-91.2026.8.05.0001` e `0009876-36.2025.5.05.0002`. O ano do número não pode estar no futuro.

**D4. Tribunal derivado do número.** O `J.TR` do número identifica o tribunal, então ele não é digitado: evita divergência entre o número e o tribunal informado e já mostra a sigla do wireframe (`TJBA`, `TRT5`). Tabela da Resolução: STF, CNJ, STJ, TRF1–6 e CJF, TST, TRT1–24 e CSJT, TSE e TRE-UF, STM e CJM1–12, TJ-UF (TJDFT no 07) e TJM de MG, RS e SP. Segmento ou tribunal inexistente → `400`. A sigla fica gravada na coluna `tribunal`, para filtrar e ordenar.

**D5. Status ATIVO, SUSPENSO e DESATIVADO** *(o verbo "desativar" foi pedido pelo autor em 29/11/2026, no lugar de "arquivar")*. O diagrama de classes tinha ativo e arquivado; o wireframe já mostrava "Suspenso" (processo sobrestado). "Desativar" é o mesmo verbo de usuários (HU08) e clientes (HU13): o processo encerrado, baixado ou fora do acompanhamento continua consultável e contando no limite. Qualquer transição é permitida, inclusive reativar um desativado. As ações são sub-recursos com `POST` (`/suspender`, `/desativar`, `/reativar`), como desativar e reativar cliente: cada uma tem permissão e auditoria próprias. Pedir o status que o processo já tem responde `204` sem gerar evento.

**D6. Só o número é obrigatório.** Comarca, vara, classe, assunto, valor da causa e data de distribuição são opcionais, para cadastrar rápido e completar depois. Classe e assunto são texto livre: as Tabelas Processuais Unificadas (TPU) do CNJ ficam para depois. Valor da causa em `NUMERIC(15, 2)`, não negativo, até 2 casas. A data de distribuição não fica no futuro (fuso de Brasília) nem antes do ano do número.

**D7. Unicidade e limite pelo banco.** `UNIQUE (tenant_id, numero_cnj)` (`uk_processo_numero_cnj`), conferido no `flush` e convertido em `409` (`/problemas/numero-cnj-ja-cadastrado`), sem consulta prévia. Trava consultiva de classe 3 (`pg_advisory_xact_lock(3, hashtext(tenant))`) antes de contar, como as de usuários (1) e clientes (2).

**D8. Lista e busca.** Por padrão, todos os status, do cadastrado mais recente ao mais antigo. `busca` procura o trecho no número (com ou sem pontuação), na classe ou no assunto, sem diferenciar maiúsculas; `%` e `_` são texto. Ordenação por `numeroCnj`, `tribunal`, `status`, `dataDistribuicao` ou `cadastradoEm`, com desempate pelo `id`.

**D9. Eventos e auditoria.** `ProcessoCadastradoEvent`, `ProcessoAlteradoEvent` (só quando algo muda), `ProcessoStatusAlteradoEvent` e `ProcessoExcluidoEvent` (só o número), no pacote raiz, com `DadosCadastraisProcesso`. A auditoria (`entidade = PROCESSO`) guarda só os campos que mudaram; o cálculo do que mudou passou a ser compartilhado com o de clientes (`registrarAlteracao`).

**D10. DDD completo.** `processo` segue a estrutura completa (`dominio.modelo`, `dominio.repositorio`, `aplicacao.casodeuso`/`comando`/`consulta`): um caso de uso por operação, como em `autorizacao`. O `FiltroProcessos` fica em `dominio.modelo`, porque o controller não pode depender de `dominio.repositorio` (`CamadasTest`). A `ProcessoApi` entra quando outro módulo precisar consultar processos (HU15, HU17, HU18).

**Fora do escopo:** clientes, partes e advogados do processo (HU15), movimentações (HU16), processos do cliente (HU17), prazos e audiências (a classificar), TPU do CNJ e consulta aos tribunais (RN14).

---

## 3. Contrato

```
GET    /api/processos?busca=&status=ATIVO|SUSPENSO|DESATIVADO&page=&size=&sort=   PROCESSO_VISUALIZAR
GET    /api/processos/{id}                                                      PROCESSO_VISUALIZAR
POST   /api/processos                 201 | 400 | 409 | 422                     PROCESSO_CRIAR
PUT    /api/processos/{id}            200 | 400 | 404 | 409                     PROCESSO_EDITAR
POST   /api/processos/{id}/suspender  204 | 404                                 PROCESSO_EDITAR
POST   /api/processos/{id}/desativar  204 | 404                                 PROCESSO_EDITAR
POST   /api/processos/{id}/reativar   204 | 404                                 PROCESSO_EDITAR
DELETE /api/processos/{id}            204 | 404                                 PROCESSO_EXCLUIR

processo: { id, numeroCnj (formatado), tribunal, comarca, vara, classe, assunto,
            valorCausa, dataDistribuicao, status, cadastradoEm }
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `processo` (DDD completo)
| Pacote | Classes |
|---|---|
| raiz (API) | `DadosCadastraisProcesso`, `ProcessoCadastradoEvent`, `ProcessoAlteradoEvent`, `ProcessoStatusAlteradoEvent`, `ProcessoExcluidoEvent` |
| `dominio.modelo` | `Processo` (agregado), `NumeroCnj` (value object), `StatusProcesso`, `FiltroProcessos`, `ProcessoNaoEncontradoException`, `NumeroCnjJaCadastradoException` |
| `dominio.repositorio` | `ProcessoRepositorio` (porta) |
| `aplicacao.comando` | `SalvarProcessoComando` |
| `aplicacao.casodeuso` | `CadastrarProcessoCasoDeUso`, `AlterarProcessoCasoDeUso`, `MudarStatusDoProcessoCasoDeUso`, `ExcluirProcessoCasoDeUso`, `LimiteDeProcessosAtingidoException`, `Retratos` (apoio) |
| `aplicacao.consulta` | `ConsultarProcessosCasoDeUso`, `DadosProcesso` |
| `adaptador.entrada.web` | `ProcessoController`, `ProcessoRequest`, `ProcessoResponse` |
| `adaptador.saida.persistencia` | `JpaProcessoRepositorio`, `SpringProcessoRepositorio` |

### `escritorio`
- `LimitesDoPlano.processos` (antes `processosAtivos`) e `juridora.planos.free.processos`.

### `auditoria`
- `EntidadeAuditada.PROCESSO`, quatro valores `PROCESSO_*` em `AcaoAuditoria` e os métodos no `AuditoriaListener`.

### Banco
- `V11__criar_processo.sql`: tabela com `tenant_id`, índice `(tenant_id, status, created_at DESC)`, RLS, `uk_processo_numero_cnj` e `CHECK` dos 20 dígitos, do status e do valor não negativo. A próxima migração passa a ser a `V12`.

---

## 5. Testes

- `NumeroCnjTest`: com e sem pontuação, dígito verificador, tamanho, os tribunais de cada segmento e combinações inexistentes.
- `ProcessoTest`: tribunal derivado, campos opcionais, valor da causa, datas, ano do número, edição do número e status.
- `ProcessoCasosDeUsoTest`: limite do plano no cadastro, validação antes da trava, eventos só quando algo muda, exclusão e 404.
- `ProcessosIT` (PostgreSQL real, RLS): cadastro completo e só com o número, `400`, `409` no mesmo escritório e permitido em outro, `tenantId` do corpo ignorado, lista com busca, status, ordenação e paginação, `404` para outro escritório, edição do número em qualquer status, mudança de status, limite do plano, exclusão e auditoria.
- `ControleDeAcessoIT`: as oito rotas entram na tabela e no teste de `404`; `RlsTodaTabelaNegocioIT`: a tabela entra na lista conhecida. No `AuditoriaIT`, o exemplo de entidade desconhecida passou de `PROCESSO` para `INEXISTENTE`.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU14.
- `regras-de-negocio.md`: RN09 (todo processo conta) e RN11 implementada.
- `modelo-de-negocio.md`: limite de processos.
- `casos-de-teste.md`: CT27 e CT28 detalhados e CT89 a CT94.
- `especificacao-da-api.md`: rotas de status, seção "Processos (HU14)", exemplo de erro e `PROCESSO` na auditoria.
- `modelo-de-dados.md`: tabela `processo` e a ordem das migrações.
- `matriz-de-permissoes.md`: o que cada permissão de processo libera.
- `diagramas-uml.md` e `diagramas-uml-gestao-juridica.html`: `SUSPENSO` em `StatusProcesso`.
- `mapa-de-telas-e-wireframes.md` e `manual-do-usuario.md`: números CNJ válidos e tribunal derivado.
- Backend: `CLAUDE.md`.

---

## 7. Situação (29/11/2026)
- Implementada na branch `feat/processos`, a partir da `main` (`48fe77f`).
- `./mvnw verify` verde: 188 testes unitários/arquitetura e 178 de integração (`ProcessosIT` com 13).
- Mergeada na `main` pelo PR #27 (`369e0c0`) em 29/11/2026, com CI verde.
