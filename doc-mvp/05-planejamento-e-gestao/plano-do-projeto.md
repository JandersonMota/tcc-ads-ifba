# Plano do Projeto (MVP – TCC)

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 28/12/2026

## 1. Identificação

| Item | Valor |
|---|---|
| Projeto | Sistema de Gestão Jurídica SaaS – MVP |
| Natureza | Trabalho de Conclusão de Curso, na forma de relatório técnico |
| Curso / Instituição | Análise e Desenvolvimento de Sistemas – IFBA |
| Autor | Janderson de Jesus Teixeira Mota |
| Orientador | Professor João Manoel Andrade Moreira |
| Coordenador do curso | Professor Bruno dos Santos Silva |
| Repositórios | `tcc-ads-ifba` (documentação), `tcc-backend-ads-ifba` (backend) e `tcc-frontend-ads-ifba` (frontend), no GitHub |
| Período | *a definir conforme calendário acadêmico* |

## 2. Objetivo e escopo

Desenvolver um MVP funcional que demonstre a viabilidade técnica de um SaaS multi-tenant para escritórios de advocacia. Escopo detalhado em [Documento de Requisitos](../02-requisitos-e-backlog/documento-de-requisitos.md).

**Foco:** SaaS multi-tenant + controle de permissões + gestão jurídica + delegação de atividades + financeiro básico.

## 3. Entregáveis

| Entregável | Descrição |
|---|---|
| E1 – Documento acadêmico | Relatório técnico |
| E2 – MVP funcional | Backend, frontend, banco, Docker, testes |
| E3 – Documentação técnica | Pasta `doc-mvp/` e README do repositório |
| E4 – Apresentação | Slides e demonstração para a banca, incluindo a prova de isolamento entre escritórios |

## 4. Metodologia

Desenvolvimento **iterativo e incremental**, inspirado em Scrum/Kanban adaptado a uma pessoa:
- **Sprints de 2 semanas** *(proposta)*.
- Backlog priorizado: **obrigatórias antes de desejáveis**.
- Quadro Kanban no GitHub Projects (A fazer → Em andamento → Em revisão → Concluído).
- Ao fim de cada sprint: incremento funcionando, revisão com o orientador e atualização da documentação.
- Critérios de pronto em [Definição de Pronto](../06-qualidade-e-testes/definicao-de-pronto.md).

## 5. Fases e marcos

Duração em sprints é estimativa; datas serão definidas conforme o calendário do IFBA.

| Fase | Conteúdo | Épicos | Sprints (estim.) | Marco |
|---|---|---|---|---|
| 0 – Fundação | Projeto Maven, Spring Boot, Spring Modulith, Docker, Flyway, CI, infraestrutura de tenant + RLS | EP01 | 2 | Isolamento comprovado por teste |
| 1 – Segurança | Escritório, login/JWT, usuários, grupos, permissões, auditoria | EP02–EP04 | 2 | Fluxo de acesso completo |
| 2 – Jurídico | Clientes, processos, partes, movimentações (prazos/audiências se classificados) | EP05–EP07 | 2 | Cadastro jurídico completo |
| 3 – Operacional | Atividades, delegação, status | EP08 | 1 | Delegação funcionando |
| 4 – Financeiro e dashboard | Núcleo financeiro e indicadores | EP10, EP12 | 2 | **MVP obrigatório concluído** |
| 5 – Desejáveis | Conforme prazo restante | EP09, EP11, EP13, EP14 | 1–2 | — |
| 6 – Encerramento | Testes finais, documentação, escrita do relatório técnico, ensaio da apresentação | — | 1–2 | Defesa |

O frontend de cada funcionalidade é desenvolvido na mesma fase do backend correspondente.

## 6. Recursos

| Recurso | Descrição |
|---|---|
| Pessoas | Autor (Janderson de Jesus Teixeira Mota: desenvolvimento e documentação); orientador (Professor João Manoel Andrade Moreira) |
| Ferramentas | Java 25, Maven 3.10.3, IntelliJ IDEA, Docker, PostgreSQL 18, Angular 22, Git/GitHub |
| Custos | Hospedagem da demonstração *(a definir; preferir plano gratuito ou execução local)* |

## 7. Comunicação e acompanhamento

- Reuniões com o orientador (Professor João Manoel Andrade Moreira): *frequência a definir*.
- Acompanhamento: GitHub Projects (backlog e sprints) e histórico de commits.
- Registro de decisões: [ADRs](../04-arquitetura-e-design-tecnico/adrs.md).

## 8. Gestão de mudanças no escopo

1. Nova funcionalidade entra no backlog como **desejável**, salvo justificativa.
2. Só substitui uma obrigatória se houver acordo com o orientador.
3. Mudanças de arquitetura geram novo ADR.

Riscos: [Gestão de Riscos](gestao-de-riscos.md). Evolução pós-TCC: [Roadmap](roadmap.md).
