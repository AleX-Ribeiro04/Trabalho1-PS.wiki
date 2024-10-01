**Nome do Sistema:** Plataforma de Consultoria Online



### Caso de Uso – Cancelar Consulta
**Identificador:** UC002

**Nome:** Cancelar Consulta

**Atores:** Cliente, Consultor, Sistema de Notificação

**Sumário:** O cliente cancela uma consulta previamente agendada com um consultor através da plataforma, desde que respeite as regras de cancelamento.

**Complexidade:** Média

#### Regras de Negócio:
- **RN1:** O cliente só pode cancelar consultas que ele mesmo agendou.
- **RN2:** O sistema deve permitir o cancelamento somente se a consulta for cancelada com pelo menos 24 horas de antecedência.
- **RN3:** O sistema deve enviar uma notificação de confirmação tanto para o cliente quanto para o consultor após o cancelamento.

#### Pré-condições:
- O cliente deve estar autenticado no sistema.
- O cliente deve ter consultas agendadas.

#### Pós-condição:
- A consulta está cancelada, e notificações de cancelamento são enviadas para ambas as partes.

#### Pontos de Inclusão:
- Busca de consultores
- Visualização de consultas agendadas

#### Pontos de Extensão:
- Reagendamento de consulta
- Confirmação de consulta

### Fluxo Principal:

| Ações do Ator                                            | Ações do Sistema                                         |
|---------------------------------------------------------|---------------------------------------------------------|
| O cliente faz login no sistema.                         | 1. O sistema autentica o cliente.                      |
| O cliente navega até a seção de consultas agendadas.   | 2. O sistema exibe a lista de consultas agendadas.     |
| O cliente seleciona a consulta que deseja cancelar.     | 3. O sistema verifica a elegibilidade para cancelamento.|
| O cliente confirma o cancelamento.                      | 4. O sistema atualiza o status da consulta para cancelada. |
|                                                         | 5. O sistema envia uma notificação de cancelamento para o cliente e consultor. |

### Fluxos Alternativos:

**Fluxo Alternativo – Passo 3 (Consulta não elegível para cancelamento):**
- O cliente tenta cancelar uma consulta, mas não está dentro do prazo permitido.
- O sistema notifica o cliente que o cancelamento não pode ser realizado.

### Fluxo de Exceção:

**Fluxo de Exceção – Passo 1 (Falha de autenticação):**
- O cliente tenta fazer login, mas as credenciais estão incorretas.
- O sistema exibe uma mensagem de erro e pede para o cliente tentar novamente.

### Regras de Negócio Casos de Uso:

| Número | Regra de Negócio                                       |
|--------|--------------------------------------------------------|
| RN1    | O cliente só pode cancelar consultas que agendou.     |
| RN2    | O sistema deve permitir cancelamento com antecedência mínima. |
| RN3    | O sistema deve enviar notificações de cancelamento.    |
