# Plano de Implementação – HU13 (Clientes PF e PJ)

> **Escopo:** MVP (TCC) · **Status:** Concluída (PR #26, na `main`) · **Criado em:** 28/11/2026 · **Atualizado em:** 28/11/2026

## 1. A história

> **HU13:** Como advogado, quero cadastrar clientes PF e PJ para centralizar os dados de quem atendo. *(EP05, 3 pontos)*

**Critérios de aceitação** (escritos nesta HU, porque o backlog só tinha a história; decisões do autor em 28/11/2026, ver D1 e D2)
1. Dado que tenho `CLIENTE_CRIAR`, quando cadastro um cliente PF (CPF) ou PJ (CNPJ, inclusive alfanumérico), então ele fica ativo no meu escritório. Documento inválido → `400`; documento já usado no escritório, ativo ou desativado → `409`; em outro escritório → permitido (RN10).
2. Dado que tenho `CLIENTE_VISUALIZAR`, quando listo os clientes, então vejo os ativos do meu escritório em ordem de nome, paginados, com busca por nome ou documento e filtro por situação (ativos, desativados ou todos).
3. Dado que tenho `CLIENTE_EDITAR`, posso editar os dados, desativar e reativar o cliente. Desativado sai da lista padrão, mas continua contando no limite do plano; cadastrar além de 50 clientes (Free), ativos e desativados, → `422`, e só a exclusão libera vaga (RN09).
4. Dado que tenho `CLIENTE_EXCLUIR`, quando excluo um cliente, então ele sai de vez e o documento fica livre.
5. Cliente de outro escritório responde `404` em toda operação e nunca aparece na lista (RN02); `tenantId` enviado no corpo é ignorado.
6. Cada operação que muda dados fica na auditoria, com antes e depois (HU12).

**Requisitos relacionados:** RF11, RN02, RN09, RN10, RN13, Matriz de Permissões, LGPD.

**Ponto de partida:** HU12 na `main` (PR #25). O módulo `cliente` só tinha os pacotes vazios.

---

## 2. Decisões

**D1. CRUD completo na HU13** *(decidido pelo autor em 28/11/2026)*. A história fala em cadastrar, mas o RF11 e a Especificação da API preveem listar, buscar, editar e excluir; a HU13 fecha o RF11, como a HU09 fez com os grupos. A rota `GET /api/clientes/{id}/processos` fica para a HU17.

**D2. Desativar e excluir** *(decidido pelo autor em 28/11/2026)*. Desativar (`POST /{id}/desativar`) tira o cliente da lista padrão e mantém o histórico; reativar (`POST /{id}/reativar`) o devolve à lista. Excluir (`DELETE /{id}`) apaga de vez, para cadastro errado ou pedido de eliminação (LGPD). Desativar e reativar exigem `CLIENTE_EDITAR`, porque são reversíveis; excluir exige `CLIENTE_EXCLUIR`. O verbo é "desativar", o mesmo dos usuários (HU08), e não "arquivar" (troca pedida pelo autor em 28/11/2026); os processos também passaram a usar "desativar" (HU14). O desativado continua contando no limite do plano, e só a exclusão libera vaga (mudança de regra pedida pelo autor em 28/11/2026): reativar não confere o limite, e a configuração passou de `clientes-ativos` para `juridora.planos.free.clientes` (`LimitesDoPlano.clientes`). A mensagem do `422` é "O plano do escritório permite até 50 clientes. Para cadastrar outro cliente, exclua um cliente para liberar espaço."

**D3. RN13 fica para a HU15.** Ainda não existe processo, então nada impede a exclusão. A HU15, que cria o vínculo entre processo e cliente, acrescenta a verificação (porta implementada pelo `processo`, como a `MembrosDoGrupo` da HU09), e o CT31 continua pendente.

**D4. Documento validado e sem máscara (RN10).** CPF com os dois dígitos verificadores; CNPJ no formato alfanumérico da Receita (IN RFB 2.229/2024, em vigor desde julho de 2026): 12 caracteres `[0-9A-Z]` e 2 dígitos, com o mesmo módulo 11 (cada caractere vale ASCII − 48), o que mantém válido o CNPJ só numérico. Documentos com todos os caracteres iguais são recusados. A entrada aceita pontuação e minúsculas; grava-se só `[0-9A-Z]`. O tipo e o documento são conferidos juntos (CPF em cliente PJ → `400`).

**D5. Unicidade pelo banco.** `UNIQUE (tenant_id, documento)` (`uk_cliente_documento`), conferido no `flush` e convertido em `409` (`/problemas/documento-ja-cadastrado`), sem consulta prévia e sem condição de corrida. Vale também para desativados: reativar nunca cria duplicata.

**D6. Limite de clientes com trava consultiva**, como o de usuários (HU08): `pg_advisory_xact_lock(2, hashtext(tenant))` antes de contar todos os clientes do escritório, então dois cadastros simultâneos não passam juntos do limite. Editar, desativar, reativar e excluir continuam liberados no limite.

**D7. Endereço em colunas, todo opcional.** O Modelo de Dados deixava "JSONB ou colunas" em aberto. Colunas (`endereco_*`, `@Embeddable`) permitem filtrar por cidade e UF depois, sem mudar o modelo. CEP com 8 dígitos e UF da lista oficial; e-mail em minúsculas. A edição substitui o cadastro inteiro (`PUT`).

**D8. Busca simples.** `busca` procura o trecho no nome (sem diferenciar maiúsculas) ou no documento (com ou sem pontuação); `%` e `_` são tratados como texto. Ordenação por `nome`, `tipo` ou `documento` (padrão `nome`), com desempate pelo `id` para a paginação ser estável.

**D9. Eventos e auditoria.** `ClienteCadastradoEvent`, `ClienteAlteradoEvent`, `ClienteDesativadoEvent`, `ClienteReativadoEvent` e `ClienteExcluidoEvent` (pacote raiz), publicados só quando algo muda. A auditoria (`entidade = CLIENTE`) guarda só os campos que mudaram. Na exclusão, o evento leva apenas tipo, nome e documento: o mínimo para saber quem saiu, sem manter o resto dos dados pessoais (LGPD, necessidade).

**D10. Qualificação civil e vários telefones** *(pedido do autor em 28/11/2026)*. Nacionalidade, estado civil e profissão (`QualificacaoCivil`, `@Embeddable`) completam a qualificação das peças (CPC, art. 319, II); são opcionais e só de PF, porque não se aplicam a pessoa jurídica (enviados para PJ → `400`, e um `CHECK` garante o mesmo no banco). Estado civil é um enum (`SOLTEIRO`, `CASADO`, `SEPARADO`, `DIVORCIADO`, `VIUVO`, `UNIAO_ESTAVEL`): a união estável não é estado civil no Código Civil, mas o CPC pede que seja informada. Nacionalidade e profissão são texto livre. O cliente tem até 5 telefones, só com os dígitos (10 a 13, com DDD), sem repetidos e na ordem informada (o primeiro é o principal), gravados em `VARCHAR(13)[]` na própria tabela: são atributos sem identidade, então uma tabela filha só traria junção, outra política de RLS e `tenant_id` repetido. Rótulo por telefone (celular, WhatsApp) fica para quando houver necessidade.

**Fora do escopo:** processos do cliente (HU17), RN13 (HU15), contratos (RF31, desejável), busca sem acento e exportação (portabilidade).

---

## 3. Contrato

```
GET    /api/clientes?busca=&situacao=ATIVO|DESATIVADO|TODOS&page=&size=&sort=   CLIENTE_VISUALIZAR
GET    /api/clientes/{id}                                                     CLIENTE_VISUALIZAR
POST   /api/clientes                 201 | 400 | 409 | 422                    CLIENTE_CRIAR
PUT    /api/clientes/{id}            200 | 400 | 404 | 409                    CLIENTE_EDITAR
POST   /api/clientes/{id}/desativar   204 | 404                                CLIENTE_EDITAR
POST   /api/clientes/{id}/reativar   204 | 404                                CLIENTE_EDITAR
DELETE /api/clientes/{id}            204 | 404                                CLIENTE_EXCLUIR

cliente: { id, tipo, nome, documento, nacionalidade, estadoCivil, profissao, email, telefones: [ ],
           endereco: { cep, logradouro, numero, complemento, bairro, cidade, uf } | null,
           ativo, cadastradoEm }
```

Detalhes em [Especificação da API §3](../../04-arquitetura-e-design-tecnico/especificacao-da-api.md).

---

## 4. Código por módulo

### `cliente` (simplificado)
| Pacote | Classes |
|---|---|
| raiz (API) | `DadosCadastraisCliente`, `ClienteCadastradoEvent`, `ClienteAlteradoEvent`, `ClienteDesativadoEvent`, `ClienteReativadoEvent`, `ClienteExcluidoEvent` |
| `dominio` | `Cliente`, `TipoCliente`, `Documento`, `QualificacaoCivil`, `EstadoCivil`, `Endereco`, `SituacaoCliente`, `FiltroClientes`, `ClienteRepositorio` (porta), `ClienteNaoEncontradoException`, `DocumentoJaCadastradoException` |
| `aplicacao` | `GestaoClientesServico`, `SalvarClienteComando`, `DadosCliente`, `DadosEndereco`, `LimiteDeClientesAtingidoException` |
| `adaptador.entrada.web` | `ClienteController`, `ClienteRequest`, `ClienteResponse` |
| `adaptador.saida.persistencia` | `JpaClienteRepositorio`, `SpringClienteRepositorio` |

### `auditoria`
- `EntidadeAuditada.CLIENTE`, cinco valores `CLIENTE_*` em `AcaoAuditoria` e os métodos no `AuditoriaListener`.

### Banco
- `V10__criar_cliente.sql`: tabela com `tenant_id`, índice `(tenant_id, ativo, lower(nome))`, RLS, `uk_cliente_documento` e `CHECK` do tipo, do formato do documento, do estado civil, da qualificação só em PF, do e-mail em minúsculas, dos telefones, do CEP e da UF. A próxima migração passa a ser a `V11`.

---

## 5. Testes

- `DocumentoTest`: CPF e CNPJ (numérico e alfanumérico) válidos e inválidos, pontuação e tipo trocado.
- `ClienteTest`: normalização, campos vazios, qualificação só de PF, telefones (repetidos, limite e formato), validações, edição do tipo e desativação.
- `GestaoClientesServicoTest`: limite do plano só no cadastro (reativar não confere), eventos só quando algo muda, exclusão e 404.
- `ClientesIT` (PostgreSQL real, RLS): cadastro PF e PJ, `400`, `409` no mesmo escritório e permitido em outro, `tenantId` do corpo ignorado, lista com busca, situação e paginação, `404` para outro escritório, edição (inclusive de desativado), limite do plano, exclusão e auditoria.
- `ControleDeAcessoIT`: as sete rotas entram na tabela e no teste de `404`; `RlsTodaTabelaNegocioIT`: a tabela entra na lista conhecida.

---

## 6. Documentação atualizada

- `backlog-do-produto.md`: critérios de aceitação da HU13.
- `regras-de-negocio.md`: RN10 confirmada (CNPJ alfanumérico); RN13 com a HU15.
- `casos-de-teste.md`: §4 com o CT26 ajustado e os CT83 a CT88.
- `especificacao-da-api.md`: clientes, com desativar e reativar.
- `modelo-de-dados.md`: `cliente` e a ordem das migrações (`V10`).
- `matriz-de-permissoes.md`: o que cada permissão de cliente libera.
- Backend: `CLAUDE.md`.

---

## 7. Situação (28/11/2026)
- Implementada na branch `feat/clientes`, a partir da `main` (`ef2778a`).
- Mergeada na `main` pelo PR #26 (merge `48fe77f`, commit `7d0076d`), com CI verde: 133 testes unitários/arquitetura e 165 de integração.
