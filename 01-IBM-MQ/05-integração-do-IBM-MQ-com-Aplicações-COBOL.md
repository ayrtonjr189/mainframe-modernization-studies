# IBM MQ — Módulo 1

## Aula 5 — Integração do IBM MQ com Aplicações COBOL

### 1. Introdução

O IBM MQ disponibiliza uma interface de programação chamada MQI (Message Queue Interface).

Por meio dela, uma aplicação COBOL pode utilizar os serviços do IBM MQ e executar operações de mensageria.

A aplicação continua sendo desenvolvida em COBOL, mas passa a utilizar chamadas específicas para se comunicar com o middleware.

### 2. Principais comandos MQ utilizados pelo COBOL

| Comando | Finalidade |
|---|---|
| MQCONN | Estabelece conexão com o Queue Manager. |
| MQOPEN | Abre uma fila para utilização. |
| MQPUT | Envia uma mensagem para uma fila. |
| MQGET | Obtém uma mensagem de uma fila. |
| MQCLOSE | Fecha uma fila que foi aberta. |
| MQDISC | Encerra a conexão com o Queue Manager. |

### 3. Aplicação COBOL enviando uma mensagem

Imagine uma aplicação COBOL responsável por receber uma solicitação de transferência bancária.

Essa aplicação precisa enviar os dados para outra aplicação que realizará o processamento.

O fluxo de envio funciona assim:

1. MQCONN: estabelece conexão com o Queue Manager.
2. MQOPEN: abre a fila de destino.
3. MQPUT: envia a mensagem contendo os dados da transferência.
4. MQCLOSE: fecha a fila.
5. MQDISC: encerra a conexão com o Queue Manager.

Sequência:

MQCONN → MQOPEN → MQPUT → MQCLOSE → MQDISC

### 4. Aplicação COBOL recebendo uma mensagem

Quando uma aplicação COBOL precisa receber uma mensagem armazenada em uma fila, utiliza o comando MQGET.

O fluxo básico funciona assim:

1. MQCONN: conecta ao Queue Manager.
2. MQOPEN: abre a fila de origem.
3. MQGET: obtém uma mensagem da fila.
4. A aplicação COBOL interpreta os dados recebidos.
5. A aplicação executa o processamento necessário.
6. MQCLOSE: fecha a fila.
7. MQDISC: encerra a conexão.

O MQGET pode ser configurado para aguardar uma mensagem durante determinado período ou retornar imediatamente caso não encontre nenhuma, dependendo das opções utilizadas.

### 5. Responsabilidades do IBM MQ e da aplicação COBOL

A integração entre IBM MQ e COBOL envolve responsabilidades diferentes.

**Responsabilidades do IBM MQ:**

- Gerenciar as filas.
- Armazenar as mensagens.
- Disponibilizar as mensagens para as aplicações.
- Gerenciar as operações de mensageria.

**Responsabilidades da aplicação COBOL:**

- Obter as mensagens.
- Interpretar os dados recebidos.
- Executar as regras de negócio.
- Realizar o processamento necessário.

O IBM MQ não conhece as regras de negócio da aplicação. Ele gerencia e disponibiliza as mensagens, enquanto a aplicação COBOL interpreta os dados e executa as operações correspondentes.

### 6. Conclusão

A integração do IBM MQ com aplicações COBOL é realizada por meio da MQI (Message Queue Interface).

As chamadas MQCONN, MQOPEN, MQPUT, MQGET, MQCLOSE e MQDISC permitem estabelecer conexões, abrir filas, enviar e receber mensagens e encerrar os recursos utilizados.

Compreender essas chamadas permite relacionar os conceitos de mensageria com a programação COBOL e entender como aplicações Mainframe podem trocar informações com outros sistemas.

## Exercícios de compreensão

1. Qual é a finalidade da interface MQI e como ela permite que uma aplicação COBOL utilize os serviços do IBM MQ?
2. Qual é a diferença entre MQOPEN e MQCONN?
3. Imagine que uma aplicação COBOL precisa enviar uma mensagem para uma fila do IBM MQ. Quais comandos ela deverá utilizar e em qual sequência?
4. Qual é a diferença entre MQPUT e MQGET?
5. Imagine que uma aplicação COBOL recebeu uma mensagem utilizando MQGET. 
Depois de obter a mensagem, ela precisa interpretar os dados e realizar um processamento. Qual é a responsabilidade do IBM MQ e qual passa a ser a responsabilidade da aplicação COBOL?
