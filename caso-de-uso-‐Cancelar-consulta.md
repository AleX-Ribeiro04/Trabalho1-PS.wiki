**Nome do Sistema:** Plataforma de Consultoria Online

### Caso de Uso – Cancelar Consulta
**Identificador:** UC002

**Nome:** Cancelar Consulta

**Atores:** Cliente, Consultor, Sistema de Notificação

**Sumário:** O cliente cancela uma consulta previamente agendada com um consultor através da plataforma, respeitando as regras de cancelamento e, caso esteja fora do prazo permitido, é cobrada uma taxa de cancelamento.

**Complexidade:** Média

#### Regras de Negócio:
- **RN1:** O cliente só pode cancelar consultas que ele mesmo agendou.
- **RN2:** O sistema permite o cancelamento gratuito até 24 horas antes do horário da consulta.
- **RN3:** Caso a consulta seja cancelada com menos de 24 horas de antecedência, uma taxa de cancelamento será aplicada.
- **RN4:** O sistema deve enviar uma notificação de confirmação para o cliente e o consultor após o cancelamento.

#### Pré-condições:
- O cliente deve estar autenticado no sistema.
- O cliente deve ter uma consulta agendada com o consultor selecionado.

#### Pós-condição:
- A transação de cancelamento é registrada no sistema.
- O horário da consulta é atualizado na agenda do consultor como "disponível".

#### Pontos de Inclusão:
- Visualização de consultas agendadas.
- Exibição das políticas de cancelamento e taxas.

#### Pontos de Extensão:
- Reagendamento de consulta.
- Confirmação de consulta.

### Fluxo Principal:

| Ações do Ator                                      | Ações do Sistema                                                                                                                                               |
|----------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| O cliente faz login no sistema.                    | 1. O sistema autentica o cliente.                                                                                                                              |
| O cliente acessa a seção de consultas agendadas.   | 2. O sistema exibe a lista de consultas agendadas pelo cliente.                                                                                                |
| O cliente seleciona a consulta a ser cancelada.    | 3. O sistema verifica a elegibilidade para cancelamento (se está dentro do prazo e se o cliente é o responsável).                                             |
| O cliente confirma o cancelamento.                 | 4.1 O sistema atualiza o status da consulta para "cancelada".<br>4.2 O sistema atualiza o horário na agenda do consultor para "disponível".<br>4.3 Caso o cancelamento esteja fora do prazo gratuito, o sistema calcula e registra a taxa de cancelamento. |
|                                                    | 5. O sistema envia uma notificação de cancelamento ao cliente e ao consultor.                                                                                  |

### Fluxos Alternativos:

**Fluxo Alternativo – Passo 3 (Consulta não elegível para cancelamento):**
- O cliente tenta cancelar uma consulta fora do prazo permitido de 24 horas.
- O sistema notifica o cliente que o cancelamento gerará uma taxa e solicita confirmação para continuar com o cancelamento.

### Fluxo de Exceção:

**Fluxo de Exceção – Passo 1 (Falha de autenticação):**
- O cliente tenta fazer login, mas as credenciais estão incorretas.
- O sistema exibe uma mensagem de erro e solicita que o cliente tente novamente.

### Regras de Negócio Casos de Uso:

| Número | Regra de Negócio                                               |
|--------|-----------------------------------------------------------------|
| RN1    | O cliente só pode cancelar consultas que ele mesmo agendou.     |
| RN2    | O sistema permite cancelamento gratuito até 24 horas antes da consulta. |
| RN3    | Cancelamentos fora do prazo geram uma taxa de cancelamento.     |
| RN4    | Notificações de confirmação de cancelamento são enviadas para cliente e consultor. |
