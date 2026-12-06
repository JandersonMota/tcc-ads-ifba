# Gestão de Riscos

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 10/10/2026

Escala: Probabilidade e Impacto de 1 (baixo) a 3 (alto). Exposição = P × I.

| ID | Risco | P | I | Exp. | Resposta | Plano |
|---|---|:-:|:-:|:-:|---|---|
| R01 | **Escopo maior que o prazo** (principal risco, sobretudo o financeiro) | 3 | 3 | 9 | Mitigar | Obrigatórias antes de desejáveis; financeiro reduzido ao núcleo; revisão de escopo a cada sprint |
| R02 | Complexidade do RLS + `@TenantId` atrasar a fundação | 2 | 3 | 6 | Mitigar | Fazer na Fase 0 com testes de isolamento; prova de conceito antes dos módulos |
| R03 | Incompatibilidade de bibliotecas com Java 25 | 2 | 2 | 4 | Mitigar | Validar versões de Spring Boot, Hibernate, Spring Modulith e Testcontainers no início |
| R04 | Curva de aprendizado (Spring Modulith, DDD, hexagonal) | 2 | 2 | 4 | Mitigar | Aplicar DDD completo só nos módulos centrais (ADR-009) |
| R05 | Frontend ainda indefinido atrasar as telas | 2 | 3 | 6 | Mitigar | Decidir o framework até o fim da Fase 0; usar biblioteca de componentes pronta. Framework decidido em 04/12/2026: Angular 22 + Angular Material, projeto criado no `tcc-frontend-ads-ifba`; o risco agora é o prazo das telas |
| R06 | Desenvolvedor único (doença, trabalho, outras disciplinas) | 2 | 3 | 6 | Aceitar/mitigar | Margem de 1–2 sprints no cronograma; desejáveis como amortecedor |
| R07 | Vazamento de dados entre escritórios por erro de implementação | 1 | 3 | 3 | Mitigar | Duas camadas de isolamento; teste de isolamento obrigatório por recurso |
| R08 | Uso de dados pessoais reais em testes/demonstração | 1 | 3 | 3 | Evitar | Somente dados fictícios (ver [LGPD](../10-seguranca-e-conformidade/conformidade-lgpd.md)) |
| R09 | Falha na infraestrutura no dia da defesa | 2 | 3 | 6 | Mitigar | Ambiente local com Docker como plano B; vídeo de demonstração gravado |
| R10 | Requisitos pouco validados com usuários reais | 2 | 2 | 4 | Mitigar | Entrevistas/testes de usabilidade com pelo menos 2–3 advogados |
| R11 | Divergência entre documentação e código | 2 | 1 | 2 | Mitigar | Atualizar docs na Definição de Pronto |
| R12 | Perda de código ou documentos | 1 | 3 | 3 | Mitigar | Repositório GitHub; commits frequentes; pasta sincronizada (OneDrive) |

## Monitoramento

- Revisar esta tabela ao fim de cada sprint.
- Riscos com exposição ≥ 6 são discutidos com o orientador (Professor João Manoel Andrade Moreira).
- Risco materializado vira item no backlog ou ajuste de escopo registrado.
