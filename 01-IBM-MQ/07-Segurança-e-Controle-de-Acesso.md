# IBM MQ — Módulo 1

## Aula 7 — Segurança e Controle de Acesso

### 1. Introdução

O IBM MQ permite que diferentes aplicações troquem mensagens por meio de filas.

Em ambientes corporativos, especialmente bancários, é importante garantir que somente usuários e aplicações autorizados tenham acesso aos recursos do MQ.

Para isso, existem mecanismos de autenticação e autorização.

### 2. Autenticação e Autorização

**Autenticação (Authentication)**

É o processo de verificar a identidade de quem está tentando acessar determinado recurso.

Exemplo:

Uma aplicação tenta estabelecer conexão com o Queue Manager. O ambiente pode exigir credenciais para identificar quem está tentando se conectar.

A autenticação responde à pergunta:

Quem está tentando acessar?

**Autorização (Authorization)**

É o processo de verificar quais operações determinado usuário ou aplicação está autorizado a executar.

Uma aplicação pode conseguir se conectar ao Queue Manager, mas não necessariamente terá permissão para acessar todas as filas.

A autorização responde à pergunta:

O que esse usuário ou aplicação pode fazer?

### 3. Controle de Acesso às Filas

O IBM MQ permite definir permissões específicas para os recursos administrados pelo Queue Manager.

| Permissão | Finalidade |
|---|---|
| Connect | Permite conectar ao Queue Manager. |
| Browse | Permite consultar mensagens sem removê-las da fila. |
| Get | Permite obter mensagens da fila. |
| Put | Permite colocar mensagens na fila. |
| Inquire | Permite consultar informações do objeto. |
| Set | Permite alterar determinados atributos do objeto. |

Uma aplicação pode ter autorização para colocar mensagens em uma fila, mas não para obter mensagens dela.

Isso permite separar as responsabilidades das aplicações.

### 4. Relacionando com MQPUT e MQGET

Imagine duas aplicações:

**Aplicação A — Emissora**

Precisa enviar mensagens para uma fila chamada FILA.TRANSFERENCIA.

Ela precisa ter autorização para executar operações de colocação de mensagens, como MQPUT.

**Aplicação B — Receptora**

Precisa obter mensagens dessa fila.

Ela precisa ter autorização para executar operações de obtenção de mensagens, como MQGET.

Dessa maneira, cada aplicação recebe somente as permissões necessárias para realizar suas atividades.

Esse conceito está relacionado ao princípio do menor privilégio (Least Privilege).

### 5. O Papel do Administrador do Queue Manager

O administrador do IBM MQ é responsável por configurar e manter diversos aspectos do ambiente.

Entre suas atividades estão:

- Criar e administrar filas.
- Configurar Queue Managers.
- Definir permissões de acesso.
- Controlar usuários e grupos autorizados.
- Monitorar o funcionamento do ambiente.
- Investigar problemas de segurança e acesso.

### 6. Mecanismos de Controle de Acesso

**OAM (Object Authority Manager)**

É um mecanismo utilizado em determinadas plataformas, como IBM MQ para Linux e UNIX, para controlar permissões sobre os objetos do MQ.

Em ambientes z/OS, os mecanismos de segurança e autorização podem envolver recursos como RACF.

### 7. Conclusão

O controle de acesso no IBM MQ permite proteger filas e outros recursos, garantindo que usuários e aplicações executem somente as operações para as quais possuem autorização.

A autenticação identifica quem está tentando acessar o ambiente, enquanto a autorização determina o que esse usuário ou aplicação pode fazer.

A separação de permissões entre aplicações emissoras e receptoras contribui para a segurança e organização dos ambientes corporativos.

## Exercícios de compreensão

Agora quero cinco respostas suas, utilizando seu próprio raciocínio.

1. Qual é a diferença entre autenticação e autorização no IBM MQ?
2. Imagine que uma aplicação conseguiu se conectar ao Queue Manager, mas não possui autorização para acessar determinada fila. O que pode acontecer quando ela tentar executar MQOPEN?
3. Qual é a diferença entre as permissões Put e Get?
4. Imagine que uma aplicação A envia mensagens para uma fila e uma aplicação B obtém essas mensagens. Por que seria interessante conceder permissões diferentes para cada aplicação?
5. Qual é a responsabilidade do administrador do Queue Manager em relação à segurança do ambiente?
