# IBM MQ — Mensageria e Integração entre Aplicações

## Objetivo do módulo

Estudar os fundamentos do IBM MQ e compreender como aplicações podem se comunicar por meio de mensagens e filas, permitindo a integração entre sistemas mesmo quando não estão disponíveis simultaneamente.

O estudo tem como foco compreender os conceitos, os mecanismos de comunicação e a utilização do IBM MQ em ambientes Mainframe, especialmente na integração com aplicações COBOL.

## Conteúdo estudado

### Aula 1 — Fundamentos do IBM MQ
- Conceito de middleware e mensageria.
- Queue Manager.
- Filas e mensagens.
- Emissor e receptor.
- Mensagens persistentes e não persistentes.
- Syncpoint, MQCMIT e MQBACK.
- Principais chamadas MQI.

### Aula 2 — Comunicação síncrona e assíncrona
- Diferenças entre comunicação síncrona e assíncrona.
- Funcionamento da comunicação por mensagens.
- Independência entre emissor e receptor.
- Disponibilidade das aplicações.

### Aula 3 — Request/Reply
- Request Queue e Reply Queue.
- ReplyToQueue e ReplyToQueueManager.
- MessageId e CorrelationId.
- Associação entre solicitação e resposta.

### Aula 4 — Mensagens e tipos de filas
- Mensagens persistentes e não persistentes.
- Local Queue.
- Remote Queue.
- Transmission Queue.
- Comunicação entre diferentes Queue Managers.

### Aula 5 — IBM MQ e COBOL
- Integração de aplicações COBOL com IBM MQ.
- MQI (Message Queue Interface).
- MQCONN, MQOPEN, MQPUT, MQGET, MQCLOSE e MQDISC.
- Fluxo de envio e recebimento de mensagens.

### Aula 6 — Tratamento de erros e códigos de retorno
- MQCC: códigos de conclusão.
- MQRC: códigos de razão.
- MQMD: estrutura de identificação e propriedades da mensagem.
- MQGMO: opções de recebimento.
- MQPMO: opções de envio.
- Tratamento de situações de erro.

### Aula 7 — Segurança no IBM MQ
- Autenticação e autorização.
- Permissões de acesso às filas.
- Connect, Browse, Get, Put, Inquire e Set.
- Princípio do menor privilégio.
- OAM e RACF.
- MQRC_NOT_AUTHORIZED (2035).

### Aula 8 — Monitoramento e diagnóstico
- Estado do Queue Manager.
- Queue Depth.
- Backlog de mensagens.
- MAXDEPTH.
- MQRC_Q_FULL (2053).
- Análise de filas e identificação de problemas de comunicação.

## Conhecimentos consolidados

Ao concluir o módulo, o objetivo é conseguir:

- Explicar o funcionamento do IBM MQ.
- Diferenciar comunicação síncrona e assíncrona.
- Compreender o fluxo Request/Reply.
- Identificar os principais tipos de filas.
- Interpretar as principais chamadas MQI utilizadas por aplicações COBOL.
- Diferenciar códigos MQCC e MQRC.
- Compreender conceitos de segurança e permissões.
- Interpretar situações de acúmulo de mensagens e problemas de comunicação.

## Aplicação em ambientes Mainframe

O IBM MQ permite integrar aplicações Mainframe com outros sistemas, possibilitando a troca de informações sem exigir que as aplicações estejam disponíveis simultaneamente.

Em aplicações COBOL, a interface MQI permite enviar e receber mensagens, enquanto o programa continua responsável pelo processamento dos dados e pelas regras de negócio.

## Observação

Este módulo representa uma atualização conceitual e técnica sobre IBM MQ. O estudo não deve ser confundido com experiência profissional recente de administração ou implementação de ambientes IBM MQ.
