# Documentação do MVP – Sistema de Gestão Jurídica SaaS

Documentação do **MVP** desenvolvido como Trabalho de Conclusão de Curso em **Análise e Desenvolvimento de Sistemas – IFBA**. Visão geral, escopo e arquitetura resumidos no [README do repositório](../README.md).

Legenda usada nos documentos: **Proposta** = sugestão a confirmar; **a definir** = decisão ainda não tomada.

## Índice

| # | Área | Documentos |
|---|---|---|
| 01 | **Concepção e negócio** | [Visão do Produto](01-concepcao-e-negocio/visao-do-produto.md) · [Modelo de Negócio](01-concepcao-e-negocio/modelo-de-negocio.md) · [Partes Interessadas](01-concepcao-e-negocio/partes-interessadas.md) · [Glossário](01-concepcao-e-negocio/glossario.md) |
| 02 | **Requisitos e backlog** | [Documento de Requisitos](02-requisitos-e-backlog/documento-de-requisitos.md) · [Regras de Negócio](02-requisitos-e-backlog/regras-de-negocio.md) · [Backlog do Produto](02-requisitos-e-backlog/backlog-do-produto.md) |
| 03 | **UX e design** | [Personas](03-ux-e-design/personas.md) · [Jornadas e Fluxos](03-ux-e-design/jornadas-e-fluxos.md) · [Mapa de Telas e Wireframes](03-ux-e-design/mapa-de-telas-e-wireframes.md) · [Guia de Interface](03-ux-e-design/guia-de-interface.md) |
| 04 | **Arquitetura e design técnico** | [Documento de Arquitetura](04-arquitetura-e-design-tecnico/documento-de-arquitetura.md) · [ADRs](04-arquitetura-e-design-tecnico/adrs.md) · [Modelo de Dados](04-arquitetura-e-design-tecnico/modelo-de-dados.md) · [Especificação da API](04-arquitetura-e-design-tecnico/especificacao-da-api.md) · [Diagramas UML](04-arquitetura-e-design-tecnico/diagramas-uml.md) |
| 05 | **Planejamento e gestão** | [Plano do Projeto](05-planejamento-e-gestao/plano-do-projeto.md) · [Roadmap do MVP](05-planejamento-e-gestao/roadmap.md) · [Gestão de Riscos](05-planejamento-e-gestao/gestao-de-riscos.md) |
| 06 | **Qualidade e testes** | [Plano de Testes](06-qualidade-e-testes/plano-de-testes.md) · [Casos de Teste](06-qualidade-e-testes/casos-de-teste.md) · [Definição de Pronto](06-qualidade-e-testes/definicao-de-pronto.md) |
| 07 | **Código e desenvolvimento** | [Configuração do Ambiente](07-codigo-e-desenvolvimento/configuracao-do-ambiente.md) · [Padrões de Código](07-codigo-e-desenvolvimento/padroes-de-codigo.md) · [Fluxo de Trabalho Git](07-codigo-e-desenvolvimento/fluxo-de-trabalho-git.md) · [Planos de Implementação das HUs](07-codigo-e-desenvolvimento/planos-de-implementacao/) |
| 08 | **Implantação e operação** | [Plano de Implantação](08-implantacao-e-operacao/plano-de-implantacao.md) · [Runbook de Operação](08-implantacao-e-operacao/runbook-de-operacao.md) |
| 09 | **Usuário final e suporte** | [Manual do Usuário](09-usuario-final-e-suporte/manual-do-usuario.md) · [FAQ e Suporte](09-usuario-final-e-suporte/faq.md) |
| 10 | **Segurança e conformidade** | [Política de Segurança e Modelo de Ameaças](10-seguranca-e-conformidade/politica-de-seguranca.md) · [Matriz de Permissões](10-seguranca-e-conformidade/matriz-de-permissoes.md) · [Conformidade LGPD](10-seguranca-e-conformidade/conformidade-lgpd.md) |

## Pendências

| Pendência | Onde aparece |
|---|---|
| Hospedagem da demonstração | Plano de Implantação, Plano do Projeto, Modelo de Negócio |
| Calendário do TCC, composição da banca e frequência das reuniões com o orientador | Plano do Projeto, Partes Interessadas, Roadmap |
| Confirmar requisitos e regras marcados como "Proposta" | Documento de Requisitos, Regras de Negócio, Modelo de Negócio |
| Testes ponta a ponta (E2E): ferramenta e implementação | Plano de Testes |
| Teste de usabilidade com advogados | Plano de Testes |

Decididas: cores e telas (no repositório do frontend, `docs/ux-ui`), framework do frontend (Angular 22, [Documento de Arquitetura](04-arquitetura-e-design-tecnico/documento-de-arquitetura.md)), emissor do JWT ([ADR-014](04-arquitetura-e-design-tecnico/adrs.md)) e formato do backup/exportação (ZIP com JSON ou CSV, [ADR-006](04-arquitetura-e-design-tecnico/adrs.md)).
