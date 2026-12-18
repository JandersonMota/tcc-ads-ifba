# Padrões de Código

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 17/12/2026

Regras de arquitetura detalhadas (com exemplos de código): [README do repositório](../../README.md) e [Documento de Arquitetura](../04-arquitetura-e-design-tecnico/documento-de-arquitetura.md).

## 1. Idioma

| Elemento | Idioma | Exemplo |
|---|---|---|
| Pacotes e módulos | Português (minúsculas, sem acentos) | `processo`, `notificacao`, `adaptador.entrada.web` |
| Classes | Português, inclusive os sufixos de camada (`CasoDeUso`, `Repositorio`, `Comando`, `Consulta`, `Servico`); ficam em inglês só os sufixos que são convenção do Java/Spring (`Controller`, `Request`, `Response`, `Event`, `Exception`, `Api`, `Test`, `IT`) | `DelegarAtividadeCasoDeUso`, `ProcessoRepositorio`, `ClienteController` |
| Tabelas e colunas | Português, exceto colunas técnicas (`tenant_id`, `created_at`) | `conta_receber`, `processo_id` |
| Endpoints REST | Português, minúsculas, sem acentos, no plural, hífen entre palavras; ações como verbo no infinitivo | `/api/processos`, `/api/financeiro/contas-receber`, `/api/atividades/{id}/delegar` |
| Campos JSON (DTOs) | Português, *camelCase* | `nomeEscritorio`, `numeroCnj` |
| Eventos de domínio | Português (conforme README) | `AtividadeDelegadaEvent` |
| Permissões | Português, `RECURSO_ACAO` | `PROCESSO_CRIAR` |
| Termos jurídicos sem tradução precisa | Português | `numeroCnj`, `comarca`, `vara` |
| Mensagens ao usuário | Português | "Registro não encontrado." |
| Commits e documentação | Português | |

Use o [Glossário](../01-concepcao-e-negocio/glossario.md) para manter os nomes consistentes.

## 2. Java

- Java 25: usar `record` para commands, queries, eventos, DTOs e value objects.
- Classes internas do módulo **package-private** sempre que possível.
- Injeção de dependência **por construtor**; sem `@Autowired` em campos.
- Sem `null` em retornos de busca: usar `Optional`.
- Valores monetários com `BigDecimal` (nunca `double`).
- Datas com `java.time` (`LocalDate`, `Instant`, `OffsetDateTime`).
- Exceções de negócio específicas (ex.: `NumeroCnjDuplicadoException`), traduzidas para Problem Details em um `@RestControllerAdvice`.
- Formatação padrão do IntelliJ; imports sem curinga.

## 3. Nomenclatura

| Elemento | Padrão | Exemplo |
|---|---|---|
| Caso de uso (porta de entrada) | Verbo + substantivo + `CasoDeUso` | `DelegarAtividadeCasoDeUso` |
| Comando / Consulta | `record` com sufixo `Comando` / `Consulta` | `DelegarAtividadeComando`, `ListarProcessosConsulta` |
| Porta de saída | Substantivo + `Repositorio` (persistência) ou o papel do serviço externo | `ProcessoRepositorio`, `CodificadorSenha` |
| Adaptador de saída | Tecnologia + porta | `JpaProcessoRepositorio`, `BCryptCodificadorSenha` |
| Interface Spring Data (dentro do adaptador) | `Spring` + porta | `SpringGrupoRepositorio` |
| Controller | Recurso + `Controller` (o sufixo é exigido pelo `CamadasTest`). Uma classe por arquivo. Quando um caminho base agrupa operações independentes (ex.: `/api/autenticacao`), cada operação tem o próprio controller, e a `@Tag` do OpenAPI as agrupa na documentação | `ProcessoController`, `CadastroController` e `LoginController` |
| DTO web | Ação + recurso + `Request`/`Response` | `CriarClienteRequest` |
| API pública do módulo | Módulo + `Api` | `ClienteApi` |
| Evento | Fato no passado + `Event` | `PagamentoRegistradoEvent` |
| Teste unitário / integração | `*Test` / `*IT` | `AtividadeTest`, `ClienteIsolamentoIT` |
| Migração | `V{n}__descricao.sql` | `V10__criar_cliente.sql` |

## 4. Regras obrigatórias (resumo)

1. `tenant_id` só vem do JWT; nunca em DTO de entrada.
2. Toda tabela de negócio com `tenant_id`, índice e RLS.
3. Nenhum import de `dominio`/`aplicacao`/`adaptador` de outro módulo.
4. Sem JOIN/relacionamento JPA com tabelas de outro módulo.
5. Controller chama caso de uso, nunca repositório.
6. Efeitos colaterais entre módulos por eventos.
7. Schema somente via Flyway.
8. Todo endpoint declara `@PreAuthorize` com permissão do catálogo (ou `hasRole('PROPRIETARIO')`, `isAuthenticated()`, `permitAll()`), cobrado pelo `ControleDeAcessoTest`.
9. Uma permissão por ação (`RECURSO_ACAO`); permissão nova entra no enum `Permissao` do backend e no `permissoes.ts` do frontend.
10. Records de resposta: todo campo obrigatório na especificação OpenAPI, e o que pode vir nulo leva `@Nullable` (JSpecify); endpoint de criação declara `@ResponseStatus(CREATED)`.

## 5. SQL

- Nomes de tabelas e colunas em `snake_case`.
- Chaves únicas de negócio incluem `tenant_id`. Exceção: `usuario.email`, único na plataforma (login).
- Chave estrangeira entre tabelas do mesmo módulo inclui o tenant: `(tenant_id, x_id) REFERENCES pai (tenant_id, id)` (V31).
- Evitar consultas nativas; quando necessárias, lembrar que só o RLS as protege.

## 6. Testes

- Padrão *Arrange / Act / Assert* (ou *Given / When / Then*).
- Nome do método descrevendo o comportamento: `naoPermiteDelegarAtividadeConcluida`.
- Testes independentes entre si; cada teste cria seus dados.
- Sufixo obrigatório: `*Test` (unitário, Surefire) ou `*IT` (integração, Failsafe). Um teste com outro sufixo não roda no `./mvnw verify` nem no CI.
- Testes que acessam dados definem o tenant com `TenantContext.executarComo` e rodam dentro de transação, como os casos de uso (ADR-012).
