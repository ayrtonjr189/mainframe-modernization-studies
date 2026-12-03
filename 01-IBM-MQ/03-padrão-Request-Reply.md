# IBM MQ — Módulo 1

## Aula 3 — Padrão Request/Reply (Solicitação e Resposta)

### 1. Introdução

Request/Reply é um padrão de comunicação utilizado quando uma aplicação precisa enviar uma solicitação para outra aplicação e receber uma resposta referente a essa solicitação.

No IBM MQ, esse processo pode ser realizado utilizando filas de mensagens.

### 2. Como funciona o Request/Reply?

Imagine um sistema bancário que precisa consultar o saldo de uma conta.

Temos duas aplicações:

- Aplicação A: solicita a consulta do saldo.
- Aplicação B: recebe a solicitação, consulta o DB2 e prepara a resposta.

O funcionamento acontece em duas etapas.

**Primeira etapa — Solicitação (Request)**

1. A aplicação A prepara uma mensagem solicitando o saldo.
2. A aplicação A envia a mensagem para uma fila do IBM MQ.
3. A aplicação B obtém a mensagem e realiza a consulta no DB2.

**Segunda etapa — Resposta (Reply)**

4. A aplicação B prepara uma mensagem com o resultado da consulta.
5. A aplicação B envia a resposta para uma fila do IBM MQ.
6. A aplicação A obtém a resposta e apresenta o resultado.

### 3. Request Queue e Reply Queue

Normalmente, nesse padrão, utilizamos duas filas:

| Fila | Finalidade |
|---|---|
| Request Queue | Recebe as solicitações da aplicação emissora. |
| Reply Queue | Recebe as respostas da aplicação destinatária. |

A utilização dessas duas filas permite separar as solicitações das respostas.

### 4. Como a aplicação identifica a fila de resposta?

Quando a aplicação A envia uma solicitação, ela pode informar algumas propriedades da mensagem:

- **ReplyToQueue:** informa o nome da fila onde espera receber a resposta.
- **ReplyToQueueManager:** informa o Queue Manager responsável por essa fila.

A aplicação B utiliza essas informações para identificar onde deverá enviar a resposta.

### 5. MessageId e CorrelationId

Quando existem várias solicitações e respostas acontecendo simultaneamente, é necessário identificar qual resposta pertence a qual solicitação.

O IBM MQ oferece identificadores para auxiliar nesse controle.

**MessageId**

É o identificador de uma mensagem específica.

**CorrelationId**

É utilizado para relacionar mensagens, especialmente uma resposta à solicitação correspondente.

Exemplo:

1. A aplicação A envia uma solicitação.
2. O IBM MQ atribui um MessageId à mensagem.
3. A aplicação B recebe a solicitação.
4. A aplicação B utiliza o MessageId da solicitação como CorrelationId na mensagem de resposta.
5. A aplicação A recebe a resposta e utiliza o CorrelationId para identificar a solicitação original.

### 6. Request/Reply e Comunicação Assíncrona

O padrão Request/Reply pode ser utilizado tanto em implementações síncronas quanto assíncronas.

Na implementação assíncrona:

- A aplicação A envia a solicitação.
- A mensagem fica armazenada na Request Queue.
- A aplicação A continua seu processamento sem precisar aguardar imediatamente.
- A aplicação B processa a solicitação quando estiver disponível.
- A resposta é enviada para a Reply Queue.
- A aplicação A obtém a resposta posteriormente.

Portanto, Request/Reply é um padrão de troca de mensagens e não significa necessariamente que a comunicação seja síncrona.

### Conclusão

O padrão Request/Reply permite que aplicações troquem solicitações e respostas utilizando o IBM MQ.

As filas Request Queue e Reply Queue separam os fluxos de solicitações e respostas.

As propriedades ReplyToQueue e ReplyToQueueManager permitem identificar o destino da resposta.

Os identificadores MessageId e CorrelationId ajudam a relacionar cada resposta à sua solicitação original.

Esse padrão é especialmente útil em ambientes nos quais diferentes aplicações precisam trocar informações, como sistemas bancários e sistemas corporativos.

## Exercícios de compreensão

Agora quero verificar se você assimilou o funcionamento desse padrão.

Responda com suas próprias palavras, como fizemos nas aulas anteriores.

1.Qual é a finalidade do padrão Request/Reply no IBM MQ?
2. Por que normalmente utilizamos duas filas nesse modelo, uma Request Queue e outra Reply Queue?
3. Imagine que a aplicação A enviou uma solicitação de consulta de saldo para a aplicação B. Como a aplicação B sabe para qual fila deverá enviar a resposta?
4. Se a aplicação A enviar dez solicitações e receber dez respostas em momentos diferentes, como poderá identificar qual resposta corresponde a cada solicitação?
5. O padrão Request/Reply pode ser utilizado em uma comunicação assíncrona? Explique.
