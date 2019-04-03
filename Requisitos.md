## 1. Introdução

Este documento apresenta os requisitos de usuário do sistema LJF e está organizado da seguinte forma: a seção 2 contém uma descrição do propósito do sistema; a seção 3 apresenta uma descrição do minimundo apresentando o problema; e a seção 4 apresenta a lista de requisitos de usuário levantados junto ao cliente.

## 2. Descrição e Propósito do Sistema

O dono do lava-jato necessita de um sistema de informação para apoiar a realização de suas atividades principais, a saber: controle dos clientes, controle dos serviços prestados e controle do caixa. Para que essas atividades sejam apoiadas, é necessário controlar as informações acerca de clientes, serviços dentre outros.

## 3. Minimundo
Guilherme Kunsch recentemente comprou um lava-jato chamado Fórmula e esse lava-jato fornece vários serviços e tem muitos clientes. Guilherme Künsch todos os dias tem que imprimir uma folha criada em um arquivo de Excel onde a cada lavagem ele preenche o carro que foi lavado, a placa desse carro, o serviço prestado nesse carro e o valor desse serviço, segundo ele as vezes ele se confunde em saber se o cliente pagou ou não o serviço.

Ao final do dia Guilherme pega essa folha e soma todos serviços que está no papel e confere com o dinheiro que está no caixa. As vezes ele tem que fazer essa soma 3 ou 4 vezes para o valor bater, já que faz tudo na mão. Com esse preenchimento manual tudo fica trabalhoso, como por exemplo, saber quanto faturou no dia, na semana e no mês, além de ter muito papel.

Sabendo disso tudo foi pensado em criar o LJF Application que tem como objetivo auxiliar Guilherme ter controle de seus clientes, serviços prestados e finanças, fazendo relatórios e índices dos serviços executados.

Com isso, espera-se que o cliente tenha menos esforço e mais precisão.

## 4. Requisitos

Tomando por base o contexto do sistema, foram identificados os seguintes requisitos de usuário:

### 4.1 Requisitos Funcionais (Histórias de usuário)
| ID | Descrição | Prioridade | Pontos |
| --- | --- | --- | --- |
| RF01 | CRUD de clientes | Must | 1 |
| RF02 | CRUD de serviços | Must | 13 |
| RF03 | CRUD de veículos | Must | 13 |
| RF04 | CRUD de marcas dos veículos | Must | 13 |
| RF05 | CRUD de modelos dos veículos | Must | 13 |
| RF06 | Incluir uma venda | Must | 13 | 
| RF07 | Incluir um adicional na venda | Must | 8 |
| RF08 | Incluir um desconto na venda | Must | 8 |
| RF09 | Cancelar uma venda | Must | 8 |
| RF10 | Deseja-se uma fila de lavagem no aplicativo | Must | 8 |
| RF11 | Deseja-se que o veiculo na fila de lavagem tenha um status | Must | 8 |
| RF12 | Deseja-se que possa alterar a ordem de lavagem dos veiculos | Must | 8 |
| RF13 | Deseja-se saber o faturamento do dia | Must | 8 |

### 4.2 Requisitos Não Funcionais
| ID | Descrição | Prioridade | Categoria | Escopo |
| --- | --- | --- | --- | --- |
| RNF01 | Deve ser possível utilizar o sistema mesmo sem conexão com a internet | Must |  Acessibilidade | Funcionalidade |
| RNF02 |A entrada de dados para efetuar o cadastro de um cliente deverá ser realizada em no máximo 30 segundos | Should | Facilidade de Operação | Funcionalidade |
| RNF03 |O tempo de resposta de cadastro deve ser de no máximo de 3 segundos | Should | Eficiência de Tempo | Funcionalidade |
| RNF04 | O sistema deve apresentar o valor total do serviço em no máximo 3 segundos | Should | Eficiência de Tempo | Funcionalidade |
| RNF05 |O sistema deve ser capaz de operar em múltiplas plataformas  | Should | Adaptabilidade | Funcionalidade |
| RNF06 | O sistema deve conter o logo da empresa, além de suas cores no seu layout | Could | Designer | Sistema |
| RNF07 | O sistema deve evitar SQL injection . |Must| Segurança de Banco | Segurança |
| RNF08 | O site deve assegurar a troca informações entre o sistema e os personas não esteja acessivel para terceiros. |Must| Segurança de dados | Segurança |
| RNF09 | O sistema deverá ser fácil de corrigir possíveis erros e aplicar novas customizações. |Must| Segurança de dados | Manutenção |

### 4.3 Regras de Negócio
| ID | Descrição |
| --- | --- |
| RN01 | Quando criado uma venda o veículo tem que aparecer na fila da lavagem |





