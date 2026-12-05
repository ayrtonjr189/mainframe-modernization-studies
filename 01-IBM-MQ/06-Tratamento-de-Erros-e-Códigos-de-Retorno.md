# IBM MQ — Módulo 1

## Aula 6 — Tratamento de Erros e Códigos de Retorno

### 1. Introdução

Durante a execução de operações no IBM MQ, podem ocorrer situações em que uma chamada não seja executada com sucesso.

Por isso, o IBM MQ disponibiliza códigos de retorno que permitem à aplicação identificar o resultado da operação e o motivo de uma eventual falha.

### 2. MQCC — Completion Code

O MQCC informa o resultado geral da operação executada.

Existem três possibilidades principais:

| Código | Significado |
|---|---|
| MQCC_OK (0) | Operação executada com sucesso. |
| MQCC_WARNING (1) | Operação executada, mas existe uma condição de atenção. |
| MQCC_FAILED (2) | Operação não foi executada com sucesso. |

### 3. MQRC — Reason Code

O MQRC informa o motivo específico do resultado apresentado pelo MQCC.

Exemplos:

| Código | Significado |
|---|---|
| MQRC_NONE (0) | Nenhum erro. |
| MQRC_NO_MSG_AVAILABLE (2033) | Nenhuma mensagem disponível. |
| MQRC_Q_MGR_NOT_AVAILABLE (2059) | Queue Manager indisponível. |
| MQRC_UNKNOWN_OBJECT_NAME (2085) | Nome do objeto desconhecido, como uma fila inexistente. |

Exemplo:

Uma aplicação COBOL executa MQGET, mas não existe nenhuma mensagem disponível na fila.

O IBM MQ pode retornar:

- MQCC: MQCC_FAILED.
- MQRC: MQRC_NO_MSG_AVAILABLE.

Isso significa que não foi possível obter uma mensagem porque nenhuma estava disponível.

Essa condição não representa necessariamente um defeito na aplicação.

### 4. Utilização dos códigos de retorno no COBOL

Após executar uma chamada MQI, a aplicação verifica os códigos retornados.

De maneira simplificada, a lógica seria:

1. Executar MQGET.
2. Verificar o MQCC.
3. Se o resultado for MQCC_OK, processar a mensagem.
4. Se houver outra condição, verificar o MQRC.
5. Identificar o motivo e executar o tratamento adequado.

A aplicação não deve simplesmente encerrar o processamento sempre que receber um código diferente de sucesso. É necessário analisar o motivo e decidir como agir.

### 5. MQMD — Message Descriptor

MQMD significa Message Descriptor.

É uma estrutura que contém informações sobre a mensagem que está sendo enviada ou recebida.

Entre suas informações estão:

- MessageId: identificador da mensagem.
- CorrelationId: identificador utilizado para relacionar mensagens.
- Format: informação sobre o formato dos dados.
- Persistence: indica se a mensagem é persistente ou não persistente.
- ReplyToQueue: identifica a fila onde a resposta deverá ser enviada.

A MQMD não contém necessariamente os dados da transferência bancária, mas informações que descrevem e identificam a mensagem.

### 6. MQGMO — Get Message Options

É uma estrutura que contém opções utilizadas durante a execução do MQGET.

Entre suas finalidades estão:

- Definir como a mensagem será obtida.
- Configurar se a aplicação deverá aguardar uma mensagem.
- Definir opções relacionadas à obtenção da mensagem e à unidade de trabalho.

### 7. MQPMO — Put Message Options

É uma estrutura que contém opções utilizadas durante a execução do MQPUT.

Entre suas finalidades estão:

- Definir opções de envio da mensagem.
- Configurar como a operação participará de uma unidade de trabalho.
- Definir opções relacionadas à colocação da mensagem na fila.

### 8. Comparação dos conceitos

| Elemento | Finalidade |
|---|---|
| MQCC | Informa o resultado geral da operação. |
| MQRC | Informa o motivo específico do resultado. |
| MQMD | Contém informações descritivas da mensagem. |
| MQGMO | Define opções para obtenção de mensagens. |
| MQPMO | Define opções para envio de mensagens. |

### Conclusão

O tratamento de erros no IBM MQ permite que uma aplicação identifique se uma operação foi executada corretamente ou se ocorreu alguma condição que exige atenção.

O MQCC informa o resultado geral, enquanto o MQRC apresenta o motivo específico.

As estruturas MQMD, MQGMO e MQPMO complementam as operações de mensageria, fornecendo informações sobre as mensagens e opções de envio e recebimento.

Compreender esses elementos é importante para desenvolver e manter aplicações COBOL integradas ao IBM MQ.

## Exercícios de compreensão
Agora quero cinco respostas suas, utilizando seu próprio raciocínio.

1. Qual é a diferença entre MQCC e MQRC? Por que precisamos dos dois?
2. Imagine que uma aplicação COBOL execute MQGET, mas não exista nenhuma mensagem disponível na fila. Qual código de retorno poderá ser apresentado e o que ele significa?
3. Qual é a finalidade da MQMD? Ela armazena os dados da transferência bancária ou contém informações sobre a mensagem?
4. Qual é a diferença entre MQGMO e MQPMO?
5. Imagine que uma aplicação execute MQPUT e receba um código indicando que a operação falhou. Por que é importante analisar o MQRC antes de decidir o que fazer?
