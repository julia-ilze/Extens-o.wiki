# Bem-vindo ao Extensão wiki!

Este projeto faz parte de uma avaliação na disciplina Análise de Sistemas 2. O objetivo é permitir o cadastro de projetos de extensão do Centro Universitário Municipal de São José.

##Instalação

A instalação do Extensão possui algumas dependências:
1. Java Virtual Machine : https://www.java.com/pt_BR/download/
2. MySQL. Para usuários Windows:https://dev.mysql.com/downloads/installer/
3. Servidor Tomcat: http://tomcat.apache.org/

Para a correta instalação desses itens, sugerimos a visualização completa das seguintes páginas:
1.Java Virtual Machine: https://www.java.com/pt_BR/download/help/windows_manual_download.xml
2.MySQL: https://dicasdeprogramacao.com.br/como-instalar-o-mysql-no-windows/
3. Tomcat:https://share.linx.com.br/pages/viewpage.action?pageId=47198976

Após as instalações, baixe os arquivos "Extensão.war" e "ProjetoExtensao.sql". Através do MySQL, crie o banco de dados necessário à aplicação. Faça o deploy do arquivo war no Tomcat e pronto! É só experimentar.


###Login

Para ter acesso ao sistema, é necessário realizar login (admin) e colocar a senha (admin).

O menu principal é composto pelos ícones de **Projetos** e **Consultas**, onde os cursos podem ser cadastrados e consultados respectivamente.

### Projetos

Para realizar o cadastro dos cursos, clique no botão "+". Em seguida, abrirá um formulário com os seguintes campos:Nome do Projeto, Professor, Curso, Objetivo Geral do Projeto, Objetivo Específico do Projeto.Todos os campos precisam ser preenchidos e só então, o projeto será salvo.

### Consultas

Ao clicar em consultas, o usuário poderá visualizar o nome de cada projeto cadastrado fazendo a seleção por curso. Após selecionar o curso, o usuário poderá ver detalhadamente e assim, criar os ** relatórios **.

#### Relatórios

