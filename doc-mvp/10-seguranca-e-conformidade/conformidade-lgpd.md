# Conformidade: LGPD e Sigilo Profissional

> **Escopo:** MVP (TCC) · **Status:** Rascunho v0.1 · **Atualizado em:** 17/12/2026

> ⚠️ Este documento é um levantamento técnico inicial e **não substitui análise jurídica**. Antes de uso comercial, deve ser revisado por profissional especializado em proteção de dados.

## 1. Legislação aplicável

| Norma | Relevância |
|---|---|
| Lei 13.709/2018 – **LGPD** | Tratamento de dados pessoais de clientes, partes, usuários |
| Lei 8.906/1994 – **Estatuto da Advocacia e da OAB** | Sigilo profissional e inviolabilidade dos arquivos e dados do advogado |
| Marco Civil da Internet (Lei 12.965/2014) | Guarda de registros e proteção de dados em aplicações de internet |

## 2. Papéis no tratamento

| Papel | Quem | Responsabilidade |
|---|---|---|
| **Controlador** | Cada escritório (tenant) | Decide quais dados de clientes e partes são tratados e para quê |
| **Operador** | A plataforma SaaS | Trata os dados em nome do escritório, conforme suas instruções |
| **Controlador** (dados próprios) | A plataforma SaaS | Dados de cadastro dos usuários e do escritório, para prestar o serviço |

## 3. Inventário de dados pessoais

| Categoria | Exemplos | Titulares | Sensível? |
|---|---|---|---|
| Identificação | Nome, CPF, RG, CNPJ, e-mail, telefone, endereço | Clientes, partes, usuários | Não |
| Processuais | Número CNJ, partes, movimentações, assunto | Clientes, partes | Pode conter dados sensíveis (ex.: saúde em ações trabalhistas/previdenciárias) |
| Financeiros | Honorários, pagamentos, contas | Clientes | Não, mas confidenciais |
| Acesso | E-mail, hash de senha, logs, auditoria | Usuários | Não |
| Documentos | Petições, contratos, provas (HU33: anexados a cliente, processo, atividade ou contrato) | Clientes, partes | Podem conter dados sensíveis |

## 4. Bases legais (referência)

| Tratamento | Base legal provável |
|---|---|
| Dados de clientes e partes em processos | Exercício regular de direitos em processo judicial, administrativo ou arbitral (art. 7º, VI; art. 11, II, "d" para sensíveis) e execução de contrato com o cliente (art. 7º, V) |
| Cadastro de usuários e escritório | Execução de contrato (art. 7º, V) |
| Logs e auditoria | Cumprimento de obrigação legal/regulatória e legítimo interesse (art. 7º, II e IX) |

A definição final da base legal é responsabilidade de cada escritório (controlador).

## 5. Medidas técnicas (como o sistema apoia a conformidade)

| Princípio / direito LGPD | Medida no sistema |
|---|---|
| Segurança (art. 46) | Isolamento em duas camadas, controle de acesso, HTTPS, hash de senhas ([Política de Segurança](politica-de-seguranca.md)) |
| Prevenção | Testes de isolamento e autorização obrigatórios |
| Necessidade / minimização | Poucos campos obrigatórios; sem coleta de dados não usados |
| Responsabilização e prestação de contas | Auditoria imutável |
| Acesso e portabilidade (art. 18) | Exportação dos dados do escritório (`portabilidade`) |
| Eliminação (art. 18) | Exclusão de registros (clientes, processos etc., que levam os documentos junto). A exclusão do escritório inteiro ainda não está implementada: hoje é feita pela operação ([Runbook](../08-implantacao-e-operacao/runbook-de-operacao.md#5-atendimento-de-solicitações-de-dados)) |
| Retenção limitada | Tokens revogados apagados ao expirar, notificações lidas apagadas após 90 dias, pacotes de backup/exportação apagados após 7 dias; a auditoria não é apagada |
| Confidencialidade (sigilo profissional) | Dados de um escritório inacessíveis a outros e à equipe da plataforma sem necessidade |

## 6. Incidentes de segurança

1. Conter o incidente e preservar evidências (logs, `registro_auditoria`).
2. Avaliar dados e escritórios afetados.
3. Comunicar os escritórios afetados (controladores).
4. Apoiar a comunicação à **ANPD** e aos titulares quando houver risco ou dano relevante (art. 48), no prazo regulamentado.
5. Registrar o incidente e as ações corretivas.

## 7. Regras para o TCC

- **Somente dados fictícios** em desenvolvimento, testes, demonstração e no documento acadêmico.
- CPFs/CNPJs de teste gerados por ferramentas de dados fictícios.
- Testes de usabilidade com advogados sem inserir dados reais de clientes.

## 8. Fora do escopo do MVP (necessário antes de uso com dados reais)

- [ ] Termos de Uso e Política de Privacidade.
- [ ] Contrato de operador (DPA) com os escritórios.
- [ ] Nomeação do encarregado (DPO).
- [ ] Política de retenção e descarte de dados após cancelamento.
- [ ] Localização dos dados e subprocessadores (hospedagem, storage S3, se usado; o MVP não envia e-mail).
- [ ] Registro das operações de tratamento (art. 37).
