# Matriz de Permissões

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 – a distribuição padrão por grupo é **proposta** e pode ser alterada pelo proprietário (HU09), exceto no grupo Proprietário, que mantém todas as permissões e é reservado ao dono (HU10) · **Atualizado em:** 28/12/2026

## 1. Modelo

```
Usuário → Grupo → Permissões padrão → Permissões individuais (concedidas / revogadas)
```

Permissões efetivas = grupo + concedidas − revogadas (RN06). As exceções individuais (HU30) são definidas por quem tem `USUARIO_PERMISSOES_CONFIGURAR` (por padrão, só o proprietário) em `PUT /api/usuarios/{id}/permissoes`, ficam gravadas mesmo quando redundantes com o grupo (continuam valendo se o grupo mudar) e chegam ao usuário na próxima renovação da sessão (em até 15 minutos) ou no próximo login, como as mudanças no grupo. O proprietário não recebe exceções. Quem configura sem ser o proprietário só dá ou tira permissões que tem (`403`, "Fora do seu alcance") e não altera as próprias exceções (`422`): assim ninguém amplia as próprias permissões por meio de outro grupo ou usuário.

O grupo Proprietário tem sempre o catálogo inteiro (RN04), calculado a partir do catálogo e não do que está gravado: uma permissão nova chega ao dono sem migração (HU11).

Na API, toda rota declara qual permissão (ou o papel de proprietário) exige; sem ela, `403` (HU11).

## 2. Catálogo de permissões (MVP)

| Recurso | Permissões |
|---|---|
| Clientes | `CLIENTE_VISUALIZAR`, `CLIENTE_CRIAR`, `CLIENTE_EDITAR` (editar, desativar e reativar), `CLIENTE_EXCLUIR` (excluir de vez) (HU13) |
| Processos (inclui partes, movimentações, prazos e audiências) | `PROCESSO_VISUALIZAR` (listar e consultar, inclusive os envolvidos, a linha do tempo, os prazos, as audiências e os processos de um cliente), `PROCESSO_CRIAR` (cadastrar), `PROCESSO_EDITAR` (editar, suspender, desativar e reativar; definir clientes e advogados; cadastrar, editar e remover partes; registrar, editar e remover movimentações, só em processo ativo; agendar, editar, mudar o status e remover prazos e audiências, HU27), `PROCESSO_EXCLUIR` (excluir de vez) (HU14 a HU17, HU27) |
| Atividades | `ATIVIDADE_VISUALIZAR` (listar e consultar, comentar e ver os comentários e o histórico, HU29), `ATIVIDADE_CRIAR` (criar, com quem cria como responsável), `ATIVIDADE_EDITAR` (editar os dados e os vínculos), `ATIVIDADE_EXCLUIR` (excluir de vez) (HU18), `ATIVIDADE_DELEGAR` (passar a atividade a outro usuário ativo, a uma equipe ou a um membro dela; por padrão, Proprietário, Gerente e Advogado) (HU19, HU28). Ver as equipes exige `ATIVIDADE_VISUALIZAR`; assumir a atividade da fila da equipe exige `ATIVIDADE_VISUALIZAR` e ser membro (HU28) |
| Equipes | `EQUIPE_CRIAR`, `EQUIPE_EDITAR` (renomear), `EQUIPE_EXCLUIR`, `EQUIPE_MEMBROS_DEFINIR` (definir os membros, o conjunto inteiro); por padrão, Proprietário e Gerente (HU28; até a V29, um só `EQUIPE_GERENCIAR`) |
| Financeiro | `FINANCEIRO_VISUALIZAR` (listar e consultar honorários, contratos, contas, pagamentos, receitas e despesas, categorias e centros de custo; ver e exportar os relatórios financeiros, HU32), `FINANCEIRO_CRIAR` (registrar honorários, contas e receitas e despesas avulsas; criar categorias e centros de custo, parcelar contas e registrar contratos, HU31), `FINANCEIRO_EDITAR` (editar honorários, inclusive os vínculos, editar e cancelar contas e editar receitas e despesas avulsas; renomear categorias e centros de custo, classificar contas em qualquer status e editar, encerrar, cancelar e reabrir contratos, HU31), `FINANCEIRO_EXCLUIR` (excluir honorários, contas, receitas e despesas avulsas, categorias e centros de custo sem uso, parcelamentos sem pagamento e contratos sem honorários de vez) (HU22, HU23, HU25), `FINANCEIRO_PAGAMENTO_REGISTRAR` (registrar e estornar pagamentos de contas, HU24) |
| Usuários, grupos e permissões | `USUARIO_VISUALIZAR`, `USUARIO_CRIAR` (cadastrar; o grupo Proprietário não é atribuível), `USUARIO_EDITAR` (nome e e-mail), `USUARIO_GRUPO_TROCAR` (trocar o grupo, HU10), `USUARIO_DESATIVAR` (desativar e reativar; usuário não é excluído), `USUARIO_PERMISSOES_CONFIGURAR` (criar, renomear e excluir grupos, definir as permissões deles e as exceções individuais, HU09 e HU30). Listar os grupos (`GET /api/grupos`) vem de `USUARIO_CRIAR`, `USUARIO_GRUPO_TROCAR` ou `USUARIO_PERMISSOES_CONFIGURAR`. Até as V29/V30, `USUARIO_GERENCIAR` cobria cadastrar, editar, trocar o grupo e desativar |
| Dashboard | `DASHBOARD_VISUALIZAR` (indicadores jurídicos, a agenda de prazos e audiências (HU27) e as minhas atividades; o bloco financeiro só aparece para quem também tem `FINANCEIRO_VISUALIZAR`) (HU26) |
| Auditoria | `AUDITORIA_VISUALIZAR` (consultar o registro de auditoria; atribuível a outros grupos pelo proprietário, HU12) |


## 3. Operações exclusivas do Proprietário

Não são permissões atribuíveis; dependem de o usuário ser o proprietário:
- alterar o grupo Proprietário ou as permissões do proprietário: ninguém o faz, nem quem tem `USUARIO_PERMISSOES_CONFIGURAR` (`422`, RN04). Gerenciar os demais grupos e as permissões individuais foi exclusivo do proprietário (`ROLE_PROPRIETARIO`) até 16/12/2026; agora é a permissão atribuível `USUARIO_PERMISSOES_CONFIGURAR` (§2), que nos grupos padrão só o Proprietário tem;
- alterar o nome do escritório (`PUT /api/escritorio`);
- solicitar backup completo e exportar dados; na API, as rotas de `/api/portabilidade` exigem `ROLE_PROPRIETARIO` (HU35), e nenhuma permissão individual as libera;

Reservadas ao proprietário, mas **não implementadas no MVP**: transferir a propriedade e excluir o escritório. Usuários não são removidos, só desativados, e isso é uma permissão atribuível (`USUARIO_DESATIVAR`).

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
| EQUIPE_CRIAR | ✓ | ✓ | — | — | — |
| EQUIPE_EDITAR | ✓ | ✓ | — | — | — |
| EQUIPE_EXCLUIR | ✓ | ✓ | — | — | — |
| EQUIPE_MEMBROS_DEFINIR | ✓ | ✓ | — | — | — |
| FINANCEIRO_VISUALIZAR | ✓ | ✓ | — | — | — |
| FINANCEIRO_CRIAR | ✓ | ✓ | — | — | — |
| FINANCEIRO_EDITAR | ✓ | ✓ | — | — | — |
| FINANCEIRO_EXCLUIR | ✓ | — | — | — | — |
| FINANCEIRO_PAGAMENTO_REGISTRAR | ✓ | ✓ | — | — | — |
| USUARIO_VISUALIZAR | ✓ | ✓ | ✓ | ✓ | ✓ |
| USUARIO_CRIAR | ✓ | — | — | — | — |
| USUARIO_EDITAR | ✓ | — | — | — | — |
| USUARIO_GRUPO_TROCAR | ✓ | — | — | — | — |
| USUARIO_DESATIVAR | ✓ | — | — | — | — |
| USUARIO_PERMISSOES_CONFIGURAR | ✓ | — | — | — | — |
| DASHBOARD_VISUALIZAR | ✓ | ✓ | ✓ | ✓ | ✓ |
| AUDITORIA_VISUALIZAR | ✓ | — | — | — | — |

Observações:
- As `EQUIPE_*` (HU28) entram no grupo Gerente dos escritórios novos; nos criados antes da HU28, o proprietário as concede pela gestão de grupos (HU09). O Proprietário as tem sempre (RN04).
- Uma permissão por ação (V29 e V30, 15 e 16/12/2026): `EQUIPE_GERENCIAR` e `USUARIO_GERENCIAR` viraram as permissões acima, e `EQUIPE_MEMBROS_DEFINIR`, `USUARIO_GRUPO_TROCAR` e `USUARIO_DESATIVAR` saíram de `EQUIPE_EDITAR` e `USUARIO_EDITAR`. As migrações deram as novas a quem tinha a antiga, nos grupos e nas permissões individuais: ninguém ganhou nem perdeu acesso. O catálogo tem 30 permissões.
- Assumir uma atividade da fila da equipe (HU28) não exige `ATIVIDADE_DELEGAR`: basta ser membro da equipe. Passá-la a outra pessoa é delegar.
- Mudar o status (HU20) exige `ATIVIDADE_EDITAR` ou ser o responsável pela atividade: num grupo sem a permissão, o usuário muda só o status das atividades sob sua responsabilidade. Ser responsável não libera editar, delegar nem excluir.
- A consulta do escritório (`GET /api/escritorio`, HU05) não tem permissão própria, como o perfil: todo usuário autenticado vê o próprio escritório. Alterar o nome (`PUT /api/escritorio`) é só do proprietário (`hasRole('PROPRIETARIO')`, RN04).
- A central de notificações (HU34) não tem permissão própria, como o perfil: todo usuário autenticado vê, marca como lida e exclui só as suas notificações.
- Backup e exportação (HU35) não têm permissão atribuível: só o proprietário pede, acompanha e baixa (RN04), porque o pacote leva todos os dados do escritório. Um Gerente com todas as permissões recebe `403`.
- Documentos (HU33) não têm permissão própria: seguem o dono. Ver, listar e baixar os documentos de um cliente, processo, atividade ou contrato exigem `CLIENTE_VISUALIZAR`, `PROCESSO_VISUALIZAR`, `ATIVIDADE_VISUALIZAR` ou `FINANCEIRO_VISUALIZAR`; anexar e excluir, o `*_EDITAR` correspondente (no contrato, `FINANCEIRO_EDITAR`).
- Exemplos de exceções individuais (desejável no MVP): Maria (Gerente) sem `PROCESSO_EXCLUIR`; João (Usuário) com `ATIVIDADE_DELEGAR` e `FINANCEIRO_VISUALIZAR` adicionais.
