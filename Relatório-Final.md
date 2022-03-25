# Relatório Final

## Introdução

* ### O que o sistema faz?
O sistema E-mail ESOF é um sistema simples de envio de e-mails. Capaz de enviar correios eletrônicos para qualquer e-mail válido através do servidor SMTP do GMail, fornecido pelo Google. É bem simples de usar e possui um gerenciamento interno de usuários. Interface simplificada para os usuários que o utilizarão. Um sistema muito rápido e eficaz para o que se propõe fazer.

* ### Motivação
A principal motivação para a escolha desse sistema foi a interação com os conhecimentos da disciplina de Engenharia de Software com a de Redes de Computadores, onde pude conhecer mais a fundo os serviços de entrega e recebimento de e-mails utilizando servers SMTP. Além disso, pude implementar uma biblioteca que nunca havia trabalhado anteriormente no PHP, a PHP Mailer, que fornece suporte para essa interação com esse tipo de serviço.

* ### Logo da aplicação
![mail](https://user-images.githubusercontent.com/61365013/160071559-28058aee-7039-44ed-95ed-01e261b7205d.png)

* ### Capturas de tela da aplicação
![print-login](https://user-images.githubusercontent.com/61365013/160071375-b60318f4-16e6-4e21-b8a6-c19a3a00d6ee.PNG)
![print-home](https://user-images.githubusercontent.com/61365013/160071411-6d71fe15-c236-44b0-9278-8996ef1a7602.PNG)
![print-enviar](https://user-images.githubusercontent.com/61365013/160071427-d4b87ab3-f416-413c-adc1-d2d9cdd0df6f.PNG)

## Requisitos
### Histórias do projeto
* Como usuário comum, gostaria de logar no sistema;
* Como usuário comum, gostaria de poder criar, ler, atualizar e deletar minhas credenciais de login;
* Como usuário comum, gostaria de ter acesso a uma caixa de entrada;
* Como usuário comum, gostaria de enviar e-mails;
* Como usuário comum, gostaria de ler os e-mails;
* Como usuário comum, gostaria de editar e-mails;
* Como usuário comum, gostaria de anexar arquivos nos e-mails;
* Como usuário comum, gostaria de remover e-mails;
* Como usuário comum, gostaria de ter acesso a uma caixa de saída;
* Como usuário comum, gostaria de marcar os e-mails mais importantes;

### Requisitos não-funcionais
* O sistema deve ser desenvolvido em PHP(backend), e ter interfaces desenvolvidas com HTML5, CSS e JavaScript.

### Validação
* Como usuário comum, gostaria de logar no sistema - **Validada no kick-off**
* Como usuário comum, gostaria de poder criar, ler, atualizar e deletar minhas credenciais de login - **Validada no kick-off**
* Como usuário comum, gostaria de ter acesso a uma caixa de entrada - **Validada no kick-off**
* Como usuário comum, gostaria de enviar e-mails - **Validada no kick-off**
* Como usuário comum, gostaria de ler os e-mails - **Validada no kick-off**
* Como usuário comum, gostaria de editar e-mails - **Validada no kick-off**
* Como usuário comum, gostaria de anexar arquivos nos e-mails - **Validada no kick-off**
* Como usuário comum, gostaria de remover e-mails - **Validada no kick-off**
* Como usuário comum, gostaria de ter acesso a uma caixa de saída - **_Não foi validada_**
* Como usuário comum, gostaria de marcar os e-mails mais importantes - **_Não foi validada_**

## Gestão do Projeto

A metodologia empregada no desenvolvimento do trabalho foi a metodologia de desenvolvimento ágil Scrum, método o qual se baseia em um processo iterativo e incremental. É uma metodologia rápida e flexível, muito eficaz para aderir ofertar valor ao cliente durante todo o processo de desenvolvimento do software.

* ### Papeis e seus atuantes
1. Product Owner: Professora Fabíola
2. Scrum Master: Higor
3. Time de Desenvolvimento: Higor 

* ### Detalhes quantitativos do projeto
1. Data de kick-off: 05/02/2022

2. Números de sprints: 3, sendo: 
* sprint1 = 05/02/2022 até 15/02/2022
* sprint2 = 19/02/2022 até 01/03/2022
* sprint3 = 08/03/2022 até 15/03/2022

3. Gráficos de burndown
* Gráfico do sprint 1:
![grafico-sprint1](https://user-images.githubusercontent.com/61365013/160076755-97fddb63-bc26-43ee-985d-d25d9704d581.png)

* Gráfico do sprint 2:
![grafico-sprint2](https://user-images.githubusercontent.com/61365013/160076833-667606ac-9ea2-41d2-9855-c8341bb599fe.png)

* Gráfico do sprint 3:
![grafico-sprint3](https://user-images.githubusercontent.com/61365013/160076857-47136356-33a1-45b8-8567-f0d4a64574d2.png)

4. Backlog
No backlog incial do projeto, constava as seguintes histórias:
* Ajustes iniciais do projeto
* Como usuário comum, gostaria de logar no sistema;
* Como usuário comum, gostaria de poder criar, ler, atualizar e deletar minhas credenciais de login;
* Como usuário comum, gostaria de ter acesso a uma caixa de entrada;
* Como usuário comum, gostaria de enviar e-mails;
* Como usuário comum, gostaria de ler os e-mails;
* Como usuário comum, gostaria de editar e-mails;
* Como usuário comum, gostaria de anexar arquivos nos e-mails;
* Como usuário comum, gostaria de remover e-mails;
* Como usuário comum, gostaria de ter acesso a uma caixa de saída;
* Como usuário comum, gostaria de marcar os e-mails mais importantes;

No backlog final do projeto, constam as seguintes histórias:
* Como usuário comum, gostaria de anexar arquivos nos e-mails;
* Como usuário comum, gostaria de ter acesso a uma caixa de saída;
* Como usuário comum, gostaria de remover e-mails;
* Como usuário comum, gostaria de ler os e-mails;
* Como usuário comum, gostaria de editar e-mails;
* Como usuário comum, gostaria de remover e-mails;
* Como usuário comum, gostaria de ter acesso a uma caixa de saída;
* Como usuário comum, gostaria de marcar os e-mails mais importantes;

Nem todas as histórias puderam sem implementadas, principalmente pelo fato de que o recebimento de e-mails necessita de um servidor SMTP exclusivo para isso, enquanto o envio de e-mails é mais fácil de ser implementado. Quanto ao gerenciamento de usuários, todas as funcionalidades de CRUD foram implementadas.

## Conclusões
Os pontos de maior aprendizagem para mim se encontram nas ferramentas e metodologias que utilizei para o desenvolvimento do software. Utilizar o Jira e ver a quantidade de informações úteis que dali podem ser retiradas é sumariamente importante. Os resultados ficam esclarecidos e, no decorrer do desenvolvimento, há uma motivação maior, uma vez que a ferramenta facilita a implementação da metodologia e do próprio desenvolvimento em si. Utilizar o Github para upar as alterações no código também foi altamente proveitoso, uma vez que qualquer problema encontrado no avanço de inserções de novas features ficavam esclarecidas pela ferramenta.
As maiores dificuldades que encontrei foram na implementação das features que foram propostas, já que elas eram bem mais complicadas de lidar do que eu esperava, vide o recebimento de e-mails que não foi implementado. Entretanto, toda essa experiência foi de grande valia para minha jornada universitária e agregou muita experiência nas ferramentas que eu já usava anteriormente.