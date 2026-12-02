# IBM MQ — Módulo 1
## Introdução e conceitos fundamentais

### 1. O que é IBM MQ?

IBM MQ é uma tecnologia de mensageria desenvolvida pela IBM que permite a comunicação e a troca de informações entre diferentes aplicações por meio de mensagens.

Ele funciona como intermediário entre aplicações, permitindo que uma aplicação envie informações para outra sem que necessariamente precisem estar executando ao mesmo tempo.

É utilizado em ambientes corporativos, financeiros e bancários, onde a integração entre sistemas e a confiabilidade na comunicação são importantes.

### 2. Como funciona a mensageria?

A mensageria permite que aplicações diferentes troquem informações por meio de mensagens.

Em uma comunicação utilizando IBM MQ, temos três elementos principais:

- Aplicação emissora: produz e envia a mensagem.
- IBM MQ: recebe e gerencia as mensagens.
- Aplicação receptora: obtém a mensagem e realiza o processamento.

Dessa maneira, as aplicações não precisam manter uma comunicação direta e simultânea.

Esse modelo permite o desacoplamento entre aplicações.

### 3. O que são mensagens?

Uma mensagem é uma unidade de informação transmitida de uma aplicação para outra.

Por exemplo, em um sistema bancário, uma aplicação pode enviar uma mensagem contendo os dados de uma transferência:

- Conta de origem.
- Conta de destino.
- Valor da transferência.
- Tipo de operação.

A aplicação receptora recebe essas informações, interpreta os dados e executa o processamento correspondente.

As mensagens podem utilizar diferentes formatos de dados. JSON é uma possibilidade, mas não é obrigatório.

### 4. O que são filas (Queues)?

As filas são estruturas gerenciadas pelo IBM MQ nas quais as mensagens ficam armazenadas até serem recebidas pelas aplicações destinatárias.

Imagine uma aplicação que envia 100 mensagens para uma fila, enquanto a aplicação receptora consegue processar apenas uma mensagem por vez.

Nesse cenário, as mensagens aguardam na fila até chegar sua vez de serem processadas.

O IBM MQ também permite que diferentes aplicações consumidoras trabalhem simultaneamente, aumentando a capacidade de processamento.

As filas permitem que a aplicação emissora continue enviando mensagens sem precisar aguardar o processamento imediato de cada uma delas.

### 5. Aplicação emissora e aplicação receptora

A aplicação emissora é responsável por preparar e enviar as informações para uma fila do IBM MQ.

A aplicação receptora obtém essas informações e executa o processamento necessário.

Caso precise devolver uma resposta, a aplicação receptora pode enviar outra mensagem para uma fila específica de resposta, chamada Reply Queue.

Portanto, a resposta não precisa necessariamente retornar pela mesma fila utilizada no envio da solicitação.

### 6. Comunicação assíncrona e desacoplamento

Uma das características importantes do IBM MQ é permitir a comunicação assíncrona.

Isso significa que a aplicação emissora pode enviar uma mensagem e continuar sua execução sem precisar aguardar que a aplicação receptora processe imediatamente aquela informação.

Se a aplicação de destino estiver temporariamente indisponível, as mensagens podem permanecer armazenadas na fila, aguardando que o processamento seja retomado.

Esse funcionamento permite que as aplicações tenham maior independência entre si.

### 7. Persistência das mensagens

O IBM MQ permite trabalhar com mensagens persistentes e não persistentes.

Uma mensagem configurada como persistente pode sobreviver à reinicialização do Queue Manager, conforme as condições de configuração e armazenamento.

Esse recurso é importante em ambientes críticos, pois ajuda a preservar mensagens que não podem ser simplesmente perdidas em caso de interrupção do serviço.

### 8. Controle de processamento: MQCMIT e MQBACK

O IBM MQ possui mecanismos para controlar operações realizadas dentro de uma unidade de trabalho.

Um desses mecanismos é o Syncpoint, que permite agrupar operações para que sejam confirmadas ou desfeitas.

Dois comandos importantes são:

**MQCMIT**

Confirma a unidade de trabalho, efetivando as operações realizadas dentro dela.

**MQBACK**

Desfaz as operações ainda não confirmadas naquela unidade de trabalho.

Por exemplo, uma aplicação pode retirar uma mensagem da fila e iniciar seu processamento. Se tudo terminar corretamente, confirma a unidade de trabalho utilizando MQCMIT.

Se ocorrer uma falha antes da confirmação, pode utilizar MQBACK para desfazer a retirada da mensagem, permitindo que ela volte a ficar disponível para processamento.

Esse mecanismo contribui para a integridade das informações.

Entretanto, o controle de transações não significa que o MQ sozinho garante que uma operação bancária seja executada exatamente uma vez. A aplicação também precisa tratar possíveis duplicidades e preservar a consistência dos dados.

### 9. Integração do IBM MQ com COBOL/Mainframe

Programas COBOL executados em ambiente Mainframe podem utilizar o IBM MQ para trocar informações com outras aplicações.

Para isso, existem chamadas específicas que permitem estabelecer conexões, enviar mensagens, receber mensagens e encerrar conexões.

Algumas chamadas importantes:

| Comando | Finalidade |
|---|---|
| MQCONN | Estabelecer conexão com o Queue Manager. |
| MQPUT | Enviar uma mensagem para uma fila. |
| MQGET | Obter uma mensagem de uma fila. |
| MQDISC | Encerrar a conexão com o Queue Manager. |

Essas chamadas serão estudadas com mais profundidade nas próximas etapas.

### 10. Exemplo de integração entre aplicações

Imagine uma aplicação bancária desenvolvida em COBOL que precisa enviar informações sobre uma transferência para outro sistema.

O funcionamento pode ser representado da seguinte maneira:

1. A aplicação COBOL prepara os dados da transferência.
2. Utiliza o IBM MQ para enviar uma mensagem.
3. O IBM MQ recebe e disponibiliza a mensagem em uma fila.
4. A aplicação responsável pelo processamento obtém a mensagem.
5. Executa a operação solicitada.
6. Caso seja necessário devolver uma resposta, envia outra mensagem para uma fila de resposta.

Dessa maneira, o IBM MQ permite a comunicação entre aplicações diferentes, mesmo quando elas não estão disponíveis simultaneamente.

---

## Conclusão

O IBM MQ é uma tecnologia que permite a comunicação entre aplicações por meio de mensagens e filas.

Sua utilização possibilita o desacoplamento entre sistemas, a comunicação assíncrona e o controle do processamento das mensagens.

Em ambientes Mainframe, programas COBOL podem utilizar essa tecnologia para integrar aplicações legadas a outros sistemas, contribuindo para a comunicação entre diferentes plataformas e ambientes tecnológicos.

---
## Exercícios para consolidar seu aprendizado

Agora tente responder estas perguntas sem consultar o material:

1. O que é IBM MQ e qual problema ele resolve?
2. Qual é a diferença entre uma aplicação emissora e uma receptora?
3. Por que uma aplicação pode continuar trabalhando mesmo quando a aplicação de destino está indisponível?
4. O que acontece com as mensagens que aguardam processamento em uma fila?
5. Qual é a diferença entre uma mensagem persistente e uma não persistente?
6. Qual é a finalidade dos comandos MQCMIT e MQBACK?
7. Como um programa COBOL pode utilizar o IBM MQ para se comunicar com outro sistema?

