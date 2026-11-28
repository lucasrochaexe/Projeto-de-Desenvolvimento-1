# Jornada do Usuário

Este documento organiza os principais passos apresentados para o Dexter. A
jornada descreve o fluxo funcional do produto; detalhes de telas e critérios
de aceite estão complementados em [requisitos e backlog](requisitos_e_backlog.md)
e em [casos de uso](casos_de_uso.md).

## Fluxo principal

| Etapa | Ação do usuário | Resposta esperada do sistema |
|---|---|---|
| 1. Acessar ou criar conta | Entrar com uma conta existente ou iniciar o cadastro. | Apresentar a tela inicial de acesso e orientar o cadastro. |
| 2. Confirmar conta | Abrir a mensagem de confirmação recebida por e-mail. | Confirmar a ativação da conta e permitir o acesso. |
| 3. Recuperar acesso, se necessário | Solicitar a redefinição de senha e cadastrar uma nova senha pelo fluxo recebido. | Enviar a orientação de recuperação, validar o fluxo e confirmar a alteração. |
| 4. Conhecer e navegar | Consultar a apresentação inicial e abrir o menu principal. | Apresentar o propósito do app e os caminhos para as funções disponíveis. |
| 5. Registrar uma atividade | Enviar uma solicitação por voz ou texto; também pode preencher a tarefa manualmente. | Capturar a solicitação e, quando aplicável, transcrever o áudio e interpretar a intenção com apoio da IA. |
| 6. Aguardar o processamento | Esperar a resposta da IA após o envio. | Mostrar que há processamento em andamento e evitar novos envios de áudio até a resposta, prevenindo solicitações duplicadas. |
| 7. Consultar e ajustar a tarefa | Abrir a agenda, ver detalhes e editar as informações necessárias. | Exibir os dados da tarefa, incluindo descrição, prazo, prioridade e status disponíveis. |
| 8. Acompanhar prazos | Consultar avisos de prazo e abrir uma notificação recebida. | Exibir notificações e direcionar o usuário à agenda ou à tarefa relacionada, conforme o fluxo implementado. |
| 9. Arquivar ou excluir | Escolher o destino de uma atividade que não deve permanecer na agenda principal. | Disponibilizar as áreas de arquivados e excluídos para consulta, conforme as regras do produto. |

## Fluxos alternativos e situações de atenção

- **Entrada por texto:** o usuário registra a solicitação sem gravar áudio.
- **Entrada manual:** o usuário pode criar ou editar uma tarefa usando os campos
  disponíveis, sem solicitar a interpretação da IA.
- **Falha ou demora no processamento:** apresentar feedback ao usuário e manter
  o envio de áudio bloqueado enquanto a solicitação estiver pendente; liberar
  uma nova tentativa após a resposta ou após o tratamento explícito da falha.
- **Permissão de notificações negada:** o usuário pode continuar usando as
  demais funções, mas não recebe alertas push no dispositivo.
- **Recuperação de senha:** o fluxo de retorno pode levar à tela de login já
  apresentada, sem exigir uma captura duplicada da mesma tela.

## Escopo e referências

A jornada considera o Dexter como aplicativo de organização pessoal. A
entrevista inicial levantou a possibilidade de enviar mensagens a terceiros
por WhatsApp, mas esse envio não faz parte do fluxo atual descrito no projeto.

As telas e etapas foram organizadas a partir da apresentação do aplicativo,
dos [casos de uso](casos_de_uso.md), dos
[requisitos e critérios de aceite](requisitos_e_backlog.md), do
[registro de validação do protótipo](atas/validacao_prototipo.md) e do
[registro de bugs e soluções](registro_de_bugs_e_resolucoes.md).
