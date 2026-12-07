# Scrum — Aula 2
## Product Backlog, Sprint Backlog, User Stories e Critérios de Aceitação

## 1. Objetivo da aula

Compreender como as necessidades do negócio são registradas, organizadas, priorizadas e transformadas em atividades para a equipe de desenvolvimento dentro do Scrum.

O estudo utiliza exemplos de manutenção e evolução de sistemas Mainframe, relacionando os conceitos às atividades de desenvolvimento COBOL, DB2, CICS e processamento Batch.

---

## 2. Product Backlog — Lista de necessidades do produto

O Product Backlog é uma lista ordenada de tudo aquilo que pode ser necessário para melhorar um produto.

Pode reunir:

- Necessidades do negócio.
- Novas funcionalidades.
- Correções de erros.
- Melhorias.
- Alterações identificadas durante o desenvolvimento.

O Product Owner é responsável pela gestão eficaz do Product Backlog, incluindo a organização e priorização dos itens.

### Exemplo — Sistema bancário Mainframe

| Item | Descrição | Prioridade |
|---|---|---|
| PB-001 | Corrigir cálculo de juros da conta | Alta |
| PB-002 | Criar consulta de extrato dos últimos 90 dias | Média |
| PB-003 | Melhorar tempo de processamento do Batch | Média |
| PB-004 | Integrar sistema com serviço externo por IBM MQ | Baixa |
| PB-005 | Corrigir divergência no saldo apresentado | Alta |

O Product Backlog não é uma lista definitiva. Pode ser atualizado, reorganizado e refinado conforme surgem novas necessidades e informações.

A prioridade não significa necessariamente que o item será desenvolvido imediatamente. Também devem ser consideradas capacidade da equipe, dependências, complexidade e objetivo da Sprint.

---

## 3. Sprint Backlog — Trabalho selecionado para a Sprint

O Sprint Backlog reúne três elementos:

1. Sprint Goal: objetivo da Sprint.
2. Itens do Product Backlog selecionados para a Sprint.
3. Plano de execução do trabalho necessário para entregar o resultado.

Durante a Sprint Planning, a equipe discute o que pode ser realizado e como pretende executar o trabalho.

### Exemplo — Correção do cálculo de juros

**Sprint Goal:**

Corrigir o cálculo de juros aplicado às contas correntes, garantindo que o saldo apresentado ao cliente esteja correto.

**Sprint Backlog:**

| Atividade | Responsabilidade |
|---|---|
| Analisar a regra atual de cálculo | Developer |
| Identificar os programas COBOL envolvidos | Developer |
| Verificar os dados utilizados no DB2 | Developer |
| Implementar a correção | Developer |
| Executar testes unitários | Developer |
| Validar o resultado com a regra de negócio | Developers |

O Sprint Backlog não é apenas uma lista de tarefas. Ele representa o objetivo da Sprint, o trabalho selecionado e o planejamento de como esse trabalho será realizado.

É atualizado durante a Sprint conforme a equipe aprende mais sobre o trabalho.

---

## 4. User Stories — Histórias de usuário

Uma User Story é uma forma de descrever uma necessidade do ponto de vista de quem utiliza ou se beneficia do sistema.

Um formato bastante utilizado é:

**Como [tipo de usuário], quero [necessidade], para [benefício esperado].**

### Exemplo — Consulta de saldo

Como cliente do banco, quero consultar o saldo atualizado da minha conta pelo aplicativo, para acompanhar minhas movimentações financeiras.

Interpretação:

- Quem? Cliente do banco.
- O que deseja? Consultar o saldo atualizado.
- Por quê? Acompanhar suas movimentações financeiras.

A User Story descreve a necessidade, mas não determina como o programador deverá implementar a solução.

Para atender à necessidade, pode ser necessário:

- Analisar um programa COBOL responsável pela consulta.
- Verificar a leitura dos dados no DB2.
- Avaliar a comunicação entre aplicações.
- Ajustar a lógica de processamento.
- Executar testes.

A User Story representa a necessidade do negócio, não a especificação técnica completa da implementação.

---

## 5. Critérios de aceitação — Acceptance Criteria

Os critérios de aceitação definem as condições que precisam ser atendidas para que uma funcionalidade ou alteração seja considerada correta do ponto de vista da necessidade apresentada.

Eles ajudam a equipe a compreender o resultado esperado e orientam a validação.

### Exemplo — Consulta de saldo

**User Story:**

Como cliente do banco, quero consultar o saldo atualizado da minha conta pelo aplicativo, para acompanhar minhas movimentações financeiras.

**Critérios de aceitação:**

1. O sistema deve apresentar o saldo atualizado da conta.
2. O sistema deve identificar corretamente a conta consultada.
3. O sistema não deve apresentar informações de outra conta.
4. Caso a conta não seja encontrada, o sistema deve apresentar uma mensagem adequada.
5. Caso ocorra uma falha na consulta, o sistema deve tratar a situação sem apresentar um saldo incorreto.

Os critérios de aceitação permitem verificar se a necessidade foi atendida e ajudam os Developers e responsáveis pelos testes a definir cenários de validação.

---

## 6. Relação entre os conceitos

Exemplo: o banco identifica a necessidade de corrigir uma divergência no saldo apresentado ao cliente.

| Elemento | Aplicação |
|---|---|
| Product Backlog | Registrar a necessidade de corrigir a divergência. |
| User Story | Descrever a necessidade do cliente de consultar o saldo correto. |
| Critérios de aceitação | Definir as condições que comprovam que a correção atende à necessidade. |
| Sprint Planning | Discutir e selecionar o trabalho para a Sprint. |
| Sprint Backlog | Registrar o objetivo, os itens selecionados e o plano de execução. |
| Increment | Entregar uma versão funcional que atenda à Definition of Done. |

**Observação:** User Stories e critérios de aceitação são práticas bastante utilizadas em equipes Scrum para detalhar os itens do Product Backlog. Não são artefatos oficiais separados definidos pelo Scrum Guide.

---

## 7. Aplicação no trabalho de um profissional COBOL

Imagine receber uma demanda para corrigir um programa COBOL que apresenta divergência no cálculo de juros.

A participação de um Developer poderia envolver:

1. Compreender a necessidade descrita na User Story.
2. Analisar os critérios de aceitação.
3. Identificar os programas COBOL envolvidos.
4. Investigar as regras de negócio e os dados utilizados.
5. Discutir a solução com os demais integrantes da equipe.
6. Implementar a correção.
7. Executar os testes necessários.
8. Validar se os critérios de aceitação foram atendidos.

O Scrum organiza o trabalho, mas não substitui o conhecimento técnico necessário para investigar e corrigir o programa.

---

## 8. Conhecimentos consolidados

Ao concluir esta aula, os principais conceitos são:

- **Product Backlog:** reúne e organiza as necessidades do produto.
- **Product Owner:** responsável pela gestão eficaz do Product Backlog.
- **Sprint Backlog:** reúne o objetivo da Sprint, os itens selecionados e o plano de execução.
- **User Story:** descreve quem precisa de algo, o que precisa e por quê.
- **Critérios de aceitação:** definem as condições que precisam ser atendidas.
- **Sprint Planning:** momento em que a equipe planeja o trabalho da Sprint.
- **Increment:** resultado concreto e utilizável produzido durante o desenvolvimento, respeitando a Definition of Done.

### Diferença fundamental

- Product Backlog: o que o produto precisa.
- User Story: quem precisa de algo, o que precisa e por quê.
- Critérios de aceitação: quais condições precisam ser atendidas.
- Sprint Backlog: o que a equipe assumiu para a Sprint, com qual objetivo e como pretende executar.

---

## 9. Resultado da avaliação

| Questão | Assunto | Avaliação |
|---|---|---|
| 1 | Product Backlog | 🟢 Compreendido |
| 2 | Sprint Backlog | 🟢 Compreendido |
| 3 | User Story | 🟡 Pequeno ajuste na identificação do usuário beneficiado |
| 4 | Critérios de aceitação | 🟢 Compreendido |
| 5 | Aplicação prática | 🟢 Compreendido |

**Resultado:** 4 questões consolidadas e 1 com pequeno ajuste.

O principal ponto de atenção é identificar corretamente quem utiliza ou se beneficia da funcionalidade ao elaborar uma User Story.

---

## 10. Referência

Scrum Guide 2020 — conceitos de Product Backlog, Sprint Backlog, Sprint Planning, Increment e responsabilidades do Scrum Team.


## Exercícios — Teste seus conhecimentos
Agora vamos verificar sua compreensão. Responda com suas próprias palavras, sem preocupação em utilizar definições formais.

1. Product Backlog
Uma empresa possui um sistema Mainframe e identificou dez necessidades de melhoria. Essas necessidades foram registradas e organizadas por prioridade.
- Onde essas necessidades ficam registradas?
- Quem é responsável pela gestão eficaz dessa lista?

2. Sprint Backlog
Durante a Sprint Planning, a equipe selecionou três necessidades para trabalhar nas próximas duas semanas.
- O que deverá compor o Sprint Backlog?
- Ele é apenas uma lista de tarefas ou existe algo mais?

3. User Story
Um banco deseja permitir que seus clientes consultem o extrato bancário pelo aplicativo.

Escreva uma User Story utilizando o formato:

"Como..., quero..., para..."

4. Critérios de aceitação
Considerando a User Story que você escreveu na questão anterior, apresente três critérios que o sistema deverá atender para que a funcionalidade seja considerada correta.

5. Aplicação prática

Você recebe uma demanda para corrigir um programa COBOL que está calculando incorretamente os juros de uma conta corrente.

Explique a diferença entre:
- O que estaria registrado no Product Backlog.
- O que poderia estar na User Story.
- O que seriam os critérios de aceitação.
- O que entraria no Sprint Backlog.
