
[Template de Caso de USo atualizado (2) (3).pdf](https://github.com/user-attachments/files/17962034/Template.de.Caso.de.USo.atualizado.2.3.pdf)

Sumário

1. OBJETIVO DO DOCUMENTO
2. DEFINIÇÕES, ACRÔNIMOS E ABREVIAÇÕES
3. CASO DE USO – NOME DO CASO DE USO
4. REGRAS DE NEGÓCIO CASOS DE USO

Objetivo do Documento

Este documento identifica e descreve os requisitos do projeto ConsultaFácil, uma plataforma de consultoria online destinada a facilitar a interação entre usuários e consultores, como médicos, terapeutas ou outros profissionais de diversas especialidades. O documento especifica os casos de uso, funcionalidades principais, regras de negócio e fluxos que compõem o sistema, abrangendo:

-Agendamento.
-Realização de consultorias via videoconferência.
-Comunicação entre consultor e paciente.
-Envio de mensagens.
-Notificação de consultorias e relatórios de histórico.
-O objetivo principal é garantir que todas as necessidades funcionais e não funcionais sejam claras para o desenvolvimento da solução.

<html>
<body>
<!--StartFragment--><p><strong>Definições, Acrônimos e Abreviações</strong></p>
Termo | Definição
-- | --
ConsultaFácil | Sistema de plataforma online para consultorias entre consultores e usuários.
UC | Caso de uso (Use Case).
Consultor | Médico que utiliza o sistema para realizar consultorias online e gerenciar sua agenda.
Usuário | Paciente que utiliza o sistema para agendar e realizar consultorias online.
Videoconferência | Tecnologia para consultorias em tempo real via vídeo e áudio.
Prontuário Eletrônico | Documento digital confidencial com histórico médico, diagnósticos, etc.
Agendamento | Funcionalidade para marcar consultorias.
RN | Regra de Negócio.
Notificação | Mensagem sobre eventos importantes.

<!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><p><strong>Caso de Uso – Realização da Consulta Online</strong></p>
Identificador | UC006
-- | --
Nome | Realização da consulta online
Atores | Médico, sistema
Sumário | O médico realiza uma consulta online com um paciente por videoconferência, fazendo anotações no prontuário.
Complexidade | Alta

<!--EndFragment-->
</body>
</html>

Pré-condições

-Médico e paciente logados no sistema.
-Consulta devidamente agendada.

Pós-condição

-Registro da consulta e das anotações no prontuário eletrônico.

<html>
<body>
<!--StartFragment--><p><strong>Fluxo Principal</strong></p>
Ações do Ator | Ações do Sistema
-- | --
1. O médico faz login. | 2. O sistema autentica o médico.
3. Médico acessa consultas agendadas. | 4. Sistema exibe as consultas agendadas.
5. Médico seleciona consulta. | 6. Sistema carrega informações e inicia vídeo.
7. Médico realiza consulta e anotações. | 8. Sistema salva anotações em tempo real.
9. Médico encerra consulta. | 10. Sistema registra término e salva atendimento.

<p><strong>Fluxos Alternativos</strong></p><ul><li><strong>Conexão interrompida:</strong> Sistema tenta reconectar ou avisa sobre o problema.</li><li><strong>Erro ao localizar consulta:</strong> Sistema informa e sugere contato com suporte.</li></ul><!--EndFragment-->
</body>
</html>

<html>
<body>
<!--StartFragment--><p><strong>Regras de Negócio</strong></p>
Número | Regra
-- | --
RN1 | A consulta deve estar agendada.
RN2 | O sistema registra todas as interações.
RN3 | A videoconferência deve respeitar normas de confidencialidade e proteção de dados.

<!--EndFragment-->
</body>
</html>
