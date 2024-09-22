Nome do Sistema: Plataforma de Consultoria Online

Especificação de Requisitos de Software

Versão: 1.0

Caso de Uso – Agendar Consulta
Identificador: UC001

Nome: Agendar Consulta

Atores: Cliente, Consultor, Sistema de Notificação

Sumário: O cliente agenda uma consulta com um consultor disponível através da plataforma, selecionando uma data e horário adequados.

Complexidade: Média

Regras de Negócio:

RN1: O cliente só pode agendar consultas com consultores que tenham horários disponíveis.
RN2: O sistema deve enviar uma notificação de confirmação tanto para o cliente quanto para o consultor.
RN3: O cliente não pode agendar mais de uma consulta no mesmo horário.
Pré-condições:

O cliente deve estar autenticado no sistema.
O consultor deve ter horários disponíveis.
Pós-condição:

A consulta está agendada e confirmada, com notificações enviadas para ambas as partes.
Pontos de Inclusão:

Busca de consultores
Pagamento da consulta (dependendo do modelo de negócio)
Pontos de Extensão:

Cancelamento de consulta
Reagendamento de consulta


Fluxo Principal:
Ações do Ator	                                             Ações do Sistema


O cliente faz login no sistema.                   | 1. O sistema autentica o cliente.

O cliente navega até a seção de consultores.      | 2. O sistema exibe a lista de consultores disponíveis.

O cliente seleciona um consultor.                 | 3. O sistema exibe a agenda do consultor.

O cliente escolhe uma data e horário disponíveis. | 4. O sistema reserva o horário e registra o agendamento.

O cliente confirma o agendamento.                 | 5. O sistema envia uma notificação de confirmação para o cliente e consultor.


Fluxos Alternativos:
Fluxo Alternativo – Passo 4 (Horário não disponível):

O cliente tenta selecionar um horário, mas ele não está mais disponível.
O sistema notifica o cliente e sugere horários alternativos.


Fluxo de Exceção:
Fluxo de Exceção – Passo 1 (Falha de autenticação):

O cliente tenta fazer login, mas as credenciais estão incorretas.
O sistema exibe uma mensagem de erro e pede para o cliente tentar novamente.


Regras de Negócio Casos de Uso:

Número	Regra de Negócio
RN1	O cliente só pode agendar consultas com consultores disponíveis.
RN2	O sistema deve enviar notificações de confirmação.
RN3	Não é permitido o agendamento de mais de uma consulta no mesmo horário.


