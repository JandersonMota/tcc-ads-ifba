# Matriz de Permissões

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 – a distribuição padrão por grupo é **proposta** e pode ser alterada pelo proprietário (HU09), exceto no grupo Proprietário, que mantém todas as permissões e é reservado ao dono (HU10) · **Atualizado em:** 03/12/2026

## 1. Modelo

```
Usuário → Grupo → Permissões padrão → Permissões individuais (concedidas / revogadas)
```

Permissões efetivas = grupo + concedidas − revogadas (RN06). As exceções individuais (HU30) são definidas só pelo proprietário em `PUT /api/usuarios/{id}/permissoes`, ficam gravadas mesmo quando redundantes com o grupo (continuam valendo se o grupo mudar) e chegam ao usuário no próximo login, como as mudanças no grupo. O proprietário não recebe exceções.

O grupo Proprietário tem sempre o catálogo inteiro (RN04), calculado a partir do catálogo e não do que está gravado: uma permissão nova chega ao dono sem migração (HU11).

Na API, toda rota declara qual permissão (ou o papel de proprietário) exige; sem ela, `403` (HU11).

## 2. Catálogo de permissões (MVP)

| Recurso | Permissões |
|---|---|
| Clientes | `CLIENTE_VISUALIZAR`, `CLIENTE_CRIAR`, `CLIENTE_EDITAR` (editar, desativar e reativar), `CLIENTE_EXCLUIR` (excluir de vez) (HU13) |
| Processos (inclui partes, movimentações, prazos e audiências) | `PROCESSO_VISUALIZAR` (listar e consultar, inclusive os envolvidos, a linha do tempo, os prazos, as audiências e os processos de um cliente), `PROCESSO_CRIAR` (cadastrar), `PROCESSO_EDITAR` (editar, suspender, desativar e reativar; definir clientes e advogados; cadastrar, editar e remover partes; registrar, editar e remover movimentações, só em processo ativo; agendar, editar, mudar o status e remover prazos e audiências, HU27), `PROCESSO_EXCLUIR` (excluir de vez) (HU14 a HU17, HU27) |
| Atividades | `ATIVIDADE_VISUALIZAR` (listar e consultar, comentar e ver os comentários e o histórico, HU29), `ATIVIDADE_CRIAR` (criar, com quem cria como responsável), `ATIVIDADE_EDITAR` (editar os dados e os vínculos), `ATIVIDADE_EXCLUIR` (excluir de vez) (HU18), `ATIVIDADE_DELEGAR` (passar a atividade a outro usuário ativo, a uma equipe ou a um membro dela; por padrão, Proprietário, Gerente e Advogado) (HU19, HU28). Ver as equipes exige `ATIVIDADE_VISUALIZAR`; assumir a atividade da fila da equipe exige `ATIVIDADE_VISUALIZAR` e ser membro (HU28) |
| Equipes | `EQUIPE_GERENCIAR` (criar, renomear e excluir equipes e definir os membros; por padrão, Proprietário e Gerente) (HU28) |
| Financeiro | `FINANCEIRO_VISUALIZAR` (listar e consultar honorários, contratos, contas, pagamentos, receitas e despesas, categorias e centros de custo; ver e exportar os relatórios financeiros, HU32), `FINANCEIRO_CRIAR` (registrar honorários, contas e receitas e despesas avulsas; criar categorias e centros de custo, parcelar contas e registrar contratos, HU31), `FINANCEIRO_EDITAR` (editar honorários, inclusive os vínculos, editar e cancelar contas e editar receitas e despesas avulsas; renomear categorias e centros de custo, classificar contas em qualquer status e editar, encerrar, cancelar e reabrir contratos, HU31), `FINANCEIRO_EXCLUIR` (excluir honorários, contas, receitas e despesas avulsas, categorias e centros de custo sem uso, parcelamentos sem pagamento e contratos sem honorários de vez) (HU22, HU23, HU25), `FINANCEIRO_PAGAMENTO_REGISTRAR` (registrar e estornar pagamentos de contas, HU24) |
| Usuários | `USUARIO_VISUALIZAR`, `USUARIO_GERENCIAR` (cadastrar, editar, trocar o grupo, desativar e reativar; o grupo Proprietário não é atribuível) |
| Dashboard | `DASHBOARD_VISUALIZAR` (indicadores jurídicos, a agenda de prazos e audiências (HU27) e as minhas atividades; o bloco financeiro só aparece para quem também tem `FINANCEIRO_VISUALIZAR`) (HU26) |
| Auditoria | `AUDITORIA_VISUALIZAR` (consultar o registro de auditoria; atribuível a outros grupos pelo proprietário, HU12) |


## 3. Operações exclusivas do Proprietário

Não são permissões atribuíveis; dependem de o usuário ser o proprietário:
- gerenciar grupos e permissões (inclusive individuais); na API, essas rotas exigem o papel `ROLE_PROPRIETARIO`, derivado da claim `proprietario` do token (HU09);
- remover usuários;
- gerenciar configurações críticas do escritório;
- solicitar backup completo e exportar dados; na API, as rotas de `/api/portabilidade` exigem `ROLE_PROPRIETARIO` (HU35), e nenhuma permissão individual as libera;
- transferir a propriedade;
- excluir o escritório.

## 4. Permissões padrão por grupo *(proposta)*

Legenda: ✓ concedida · — não concedida

| Permissão | Proprietário | Gerente | Advogado | Estagiário | Usuário |
|---|:-:|:-:|:-:|:-:|:-:|
| CLIENTE_VISUALIZAR | ✓ | ✓ | ✓ | ✓ | ✓ |
| CLIENTE_CRIAR | ✓ | ✓ | ✓ | — | — |
| CLIENTE_EDITAR | ✓ | ✓ | ✓ | — | — |
| CLIENTE_EXCLUIR | ✓ | ✓ | — | — | — |
| PROCESSO_VISUALIZAR | ✓ | ✓ | ✓ | ✓ | ✓ |
| PROCESSO_CRIAR | ✓ | ✓ | ✓ | — | — |
| PROCESSO_EDITAR | ✓ | ✓ | ✓ | ✓ | — |
| PROCESSO_EXCLUIR | ✓ | ✓ | — | — | — |
| ATIVIDADE_VISUALIZAR | ✓ | ✓ | ✓ | ✓ | ✓ |
| ATIVIDADE_CRIAR | ✓ | ✓ | ✓ | ✓ | — |
| ATIVIDADE_EDITAR | ✓ | ✓ | ✓ | ✓ | ✓ |
| ATIVIDADE_EXCLUIR | ✓ | ✓ | — | — | — |
| ATIVIDADE_DELEGAR | ✓ | ✓ | ✓ | — | — |
| EQUIPE_GERENCIAR | ✓ | ✓ | — | — | — |
| FINANCEIRO_VISUALIZAR | ✓ | ✓ | — | — | — |
| FINANCEIRO_CRIAR | ✓ | ✓ | — | — | — |
| FINANCEIRO_EDITAR | ✓ | ✓ | — | — | — |
| FINANCEIRO_EXCLUIR | ✓ | — | — | — | — |
| FINANCEIRO_PAGAMENTO_REGISTRAR | ✓ | ✓ | — | — | — |
| USUARIO_VISUALIZAR | ✓ | ✓ | ✓ | ✓ | ✓ |
| USUARIO_GERENCIAR | ✓ | — | — | — | — |
| DASHBOARD_VISUALIZAR | ✓ | ✓ | ✓ | ✓ | ✓ |
| AUDITORIA_VISUALIZAR | ✓ | — | — | — | — |

Observações:
- `EQUIPE_GERENCIAR` (HU28) entra no grupo Gerente dos escritórios criados a partir da HU28; nos já existentes, o proprietário a concede pela gestão de grupos (HU09). O Proprietário a tem sempre (RN04).
- Assumir uma atividade da fila da equipe (HU28) não exige `ATIVIDADE_DELEGAR`: basta ser membro da equipe. Passá-la a outra pessoa é delegar.
- Mudar o status (HU20) exige `ATIVIDADE_EDITAR` ou ser o responsável pela atividade: num grupo sem a permissão, o usuário muda só o status das atividades sob sua responsabilidade. Ser responsável não libera editar, delegar nem excluir.
- A consulta do escritório (`GET /api/escritorio`, HU05) não tem permissão própria, como o perfil: todo usuário autenticado vê o próprio escritório. Alterar o nome (`PUT /api/escritorio`) é só do proprietário (`hasRole('PROPRIETARIO')`, RN04), como os grupos.
- A central de notificações (HU34) não tem permissão própria, como o perfil: todo usuário autenticado vê, marca como lida e exclui só as suas notificações.
- Backup e exportação (HU35) não têm permissão atribuível: só o proprietário pede, acompanha e baixa (RN04), porque o pacote leva todos os dados do escritório. Um Gerente com todas as permissões recebe `403`.
- Documentos (HU33) não têm permissão própria: seguem o dono. Ver, listar e baixar os documentos de um cliente, processo, atividade ou contrato exigem `CLIENTE_VISUALIZAR`, `PROCESSO_VISUALIZAR`, `ATIVIDADE_VISUALIZAR` ou `FINANCEIRO_VISUALIZAR`; anexar e excluir, o `*_EDITAR` correspondente (no contrato, `FINANCEIRO_EDITAR`).
- Exemplos de exceções individuais (desejável no MVP): Maria (Gerente) sem `PROCESSO_EXCLUIR`; João (Usuário) com `ATIVIDADE_DELEGAR` e `FINANCEIRO_VISUALIZAR` adicionais.
