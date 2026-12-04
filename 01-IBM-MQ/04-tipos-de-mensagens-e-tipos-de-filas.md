# IBM MQ — Módulo 1

## Aula 4 — Tipos de Mensagens e Tipos de Filas

### 1. Introdução

O IBM MQ trabalha com diferentes tipos de mensagens e filas, cada uma com características e finalidades específicas.

As mensagens podem ser classificadas de acordo com sua persistência, enquanto as filas são utilizadas para armazenar e encaminhar mensagens entre aplicações e Queue Managers.

### 2. Mensagens Persistentes e Não Persistentes

No IBM MQ, existem dois tipos principais de mensagens quanto à persistência.

**Mensagem persistente (Persistent Message)**

É uma mensagem que deve sobreviver à reinicialização do Queue Manager, desde que o armazenamento e as condições operacionais estejam adequadamente configurados.

Exemplo:

Uma aplicação bancária envia uma mensagem solicitando uma transferência de R$ 1.000.

Como essa informação é importante, podemos utilizar uma mensagem persistente para reduzir o risco de perda da solicitação em caso de reinicialização do Queue Manager.

**Mensagem não persistente (Non-persistent Message)**

É uma mensagem que não possui a mesma garantia de sobrevivência a uma reinicialização do Queue Manager.

Geralmente é utilizada quando a perda eventual da mensagem é aceitável.

Exemplo:

Uma aplicação envia informações para atualizar um painel de acompanhamento em tempo real. Se uma atualização for perdida, outra poderá ser enviada posteriormente.

**Comparação:**

| Característica | Persistente | Não persistente |
|---|---|---|
| Sobrevive à reinicialização do Queue Manager? | Sim, conforme as condições de armazenamento | Não há essa garantia |
| Segurança de armazenamento | Maior | Menor |
| Utilização | Informações importantes | Informações temporárias |
| Desempenho | Pode ter maior custo de processamento | Geralmente mais rápida |

A persistência não significa que a mensagem será processada com sucesso. Significa que o IBM MQ oferece proteção adicional para sua existência e armazenamento.

### 3. Tipos de Filas no IBM MQ

Existem diferentes tipos de filas no IBM MQ. Entre elas, estudamos três tipos importantes.

**Fila local (Local Queue)**

É uma fila efetivamente armazenada e administrada por determinado Queue Manager.

As mensagens ficam armazenadas nela até que uma aplicação autorizada as obtenha ou sejam removidas por outro mecanismo.

Exemplo:

A aplicação A envia uma mensagem para uma fila local chamada FILA.TRANSFERENCIA.

O Queue Manager responsável por essa fila armazena a mensagem.

**Fila remota (Remote Queue)**

É uma definição que permite que uma aplicação envie mensagens destinadas a uma fila que pertence a outro Queue Manager.

A fila remota não armazena fisicamente as mensagens. Ela funciona como uma referência para indicar ao IBM MQ o destino da mensagem.

**Fila de transmissão (Transmission Queue)**

É uma fila utilizada para armazenar temporariamente mensagens que serão encaminhadas para outro Queue Manager.

Ela participa da comunicação entre diferentes Queue Managers.

### 4. Comunicação entre dois Queue Managers

Imagine uma empresa que possui dois ambientes:

- Queue Manager QM1.
- Queue Manager QM2.

A aplicação A está conectada ao QM1 e precisa enviar uma mensagem para uma aplicação B que está conectada ao QM2.

O fluxo simplificado funciona assim:

1. A aplicação A envia uma mensagem.
2. O QM1 identifica que o destino pertence ao QM2.
3. A mensagem é colocada na Transmission Queue do QM1.
4. Um mecanismo de transmissão encaminha a mensagem ao QM2.
5. O QM2 recebe a mensagem e a coloca na fila local de destino.
6. A aplicação B obtém e processa a mensagem.

A Transmission Queue funciona como uma área de armazenamento intermediária para o encaminhamento da mensagem entre Queue Managers.

### 5. Conclusão

O IBM MQ trabalha com mensagens persistentes e não persistentes, que possuem diferentes características de armazenamento e proteção.

Também utiliza diferentes tipos de filas para organizar a comunicação entre aplicações e Queue Managers.

A fila local armazena fisicamente as mensagens, enquanto a fila remota identifica o destino de mensagens que serão encaminhadas para outro Queue Manager.

A Transmission Queue participa desse processo, armazenando temporariamente as mensagens que precisam ser transmitidas para outro ambiente MQ.

Compreender esses conceitos é importante para entender como o IBM MQ organiza, armazena e encaminha mensagens em ambientes corporativos.

## Exercícios de compreensão

Agora vamos verificar seu entendimento. Quero cinco respostas com suas próprias palavras.

1. Qual é a principal diferença entre uma mensagem persistente e uma não persistente?
2. Imagine que um banco envia uma mensagem solicitando uma transferência bancária. Por que seria mais adequado utilizar uma mensagem persistente nesse caso?
3. Qual é a diferença entre uma fila local e uma fila remota? A fila remota armazena fisicamente as mensagens?
4. Qual é a finalidade da Transmission Queue quando temos dois Queue Managers se comunicando?
5. Imagine que a aplicação A está conectada ao QM1 e precisa enviar uma mensagem para uma aplicação B conectada ao QM2. Explique, com suas palavras, o caminho que essa mensagem percorre até chegar à aplicação B.
