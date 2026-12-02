# IBM MQ — Módulo 1

## Comunicação Síncrona e Assíncrona

### 1. Introdução

Na comunicação entre aplicações, existem diferentes maneiras de realizar a troca de informações. Duas formas bastante utilizadas são a comunicação síncrona e a comunicação assíncrona.

A diferença fundamental entre elas está na maneira como uma aplicação aguarda ou não a resposta de outra aplicação.

### 2. Comunicação Síncrona

Na comunicação síncrona, uma aplicação faz uma solicitação a outra aplicação e aguarda uma resposta para continuar o processamento daquela operação.

Exemplo:

Imagine um sistema bancário que precisa consultar o saldo de uma conta.

1. A aplicação A solicita o saldo.
2. A aplicação B recebe a solicitação.
3. A aplicação B consulta as informações no DB2.
4. A aplicação B devolve o resultado.
5. A aplicação A recebe a resposta e continua o processamento.

**Característica principal:** existe uma dependência entre as aplicações durante a comunicação, pois a aplicação solicitante precisa aguardar a resposta.

Se a aplicação destinatária estiver indisponível, a aplicação solicitante poderá ficar aguardando ou receber uma mensagem de erro, dependendo da implementação.

### 3. Comunicação Assíncrona

Na comunicação assíncrona, uma aplicação envia uma mensagem para outra aplicação sem precisar aguardar que ela processe imediatamente a solicitação.

O IBM MQ permite esse tipo de comunicação por meio de filas de mensagens.

Exemplo:

Imagine um sistema bancário que recebe solicitações de transferência.

1. A aplicação A recebe uma solicitação de transferência.
2. A aplicação A envia uma mensagem para uma fila do IBM MQ.
3. O IBM MQ armazena e gerencia a mensagem.
4. A aplicação B obtém a mensagem quando estiver disponível.
5. A aplicação B processa a transferência.

**Característica principal:** a aplicação emissora não precisa aguardar o processamento da aplicação destinatária para continuar seu próprio fluxo de execução.

Isso permite que as aplicações trabalhem de maneira independente.

### 4. Diferenças entre Comunicação Síncrona e Assíncrona

| Característica | Síncrona | Assíncrona |
|---|---|---|
| Aguarda resposta imediata? | Sim | Não necessariamente |
| Dependência entre aplicações | Maior | Menor |
| Destino temporariamente indisponível | Pode interromper a comunicação | A mensagem pode aguardar na fila |
| Utilização de filas MQ | Não é obrigatória | Muito comum |
| Processamento | Geralmente ocorre em sequência | Pode ocorrer posteriormente |

### 5. Vantagens da Comunicação Assíncrona com IBM MQ

A utilização do IBM MQ permite que aplicações troquem informações sem precisar estar disponíveis simultaneamente.

Entre as principais vantagens estão:

- Desacoplamento entre aplicações.
- Independência entre os processos de envio e recebimento.
- Armazenamento temporário das mensagens nas filas.
- Possibilidade de processamento posterior.
- Capacidade de enviar novas mensagens sem aguardar o processamento das anteriores pela aplicação destinatária.

É importante lembrar que a comunicação assíncrona também depende da disponibilidade do IBM MQ e de suas condições operacionais.

### 6. Exemplo em um Ambiente Bancário

Imagine duas aplicações:

- Aplicação A: recebe solicitações de transferência bancária.
- Aplicação B: processa as transferências.

Utilizando IBM MQ, a aplicação A envia as solicitações para uma fila e continua seu processamento.

A aplicação B obtém as mensagens da fila e realiza as operações conforme sua disponibilidade.

Dessa maneira, as duas aplicações não precisam executar suas atividades simultaneamente, reduzindo a dependência direta entre elas.

### Conclusão

A comunicação síncrona exige que a aplicação solicitante aguarde a resposta da aplicação destinatária.

Na comunicação assíncrona, essa espera não é necessária para que a aplicação emissora continue seu processamento.

O IBM MQ utiliza filas de mensagens para permitir essa comunicação assíncrona, oferecendo maior independência entre aplicações e permitindo que mensagens sejam armazenadas e processadas posteriormente.

## Exercícios de compreensão

Agora quero verificar se você realmente assimilou a diferença. Responda com suas próprias palavras, sem se preocupar em utilizar termos técnicos perfeitos.

- 1) Em uma comunicação síncrona, por que a aplicação que fez a solicitação precisa aguardar a outra aplicação?

- 2) Imagine que um sistema bancário envia uma solicitação de consulta de saldo para outro sistema, mas esse segundo sistema está temporariamente indisponível. O que pode acontecer em uma comunicação síncrona?

- 3) Na comunicação assíncrona utilizando IBM MQ, o que acontece com a mensagem quando a aplicação destinatária está indisponível?

- 4) Qual é a principal vantagem da comunicação assíncrona em relação à síncrona quando estamos trabalhando com sistemas bancários?

- 5) Imagine que você tem duas aplicações:
     - Aplicação A: recebe solicitações de transferência.
     - Aplicação B: processa as transferências.

Por que seria interessante utilizar IBM MQ entre essas duas aplicações em vez de fazer uma comunicação direta e síncrona?
