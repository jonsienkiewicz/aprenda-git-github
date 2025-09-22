# fundamentais

Esta pasta contém anotações, resumos e exemplos práticos sobre **fundamentais** no Git.

## Tópicos Abordados
*   Commits
*   Primeiros comandos

# Git e GitHub



## Uma introdução ao versionamento de código e trabalho colaborativo



### Agenda



1. Introdução ao Git e Controle de Versão

 	- Explicação sobre a necessidade de controle de versão;

 	- Visão geral do Git e seus benefícios;

 	- Instalação do Git no ambiuente Windows;



2. Setup

 	- Download;

 	- Instalação;

 	- Configuração Inicial;



3. Introdução ao terminal

 	- O que é

 	- Comandos básicos no terminal



4. Iniciando um repositório

 	- Criação do diretório (projeto)

 	- O que há no diretório .git?



5. Ciclo de mudanças



1. Trabalhando com Branches

 	- O que são Branches?

 	- Criando, listando e excluindo branches;



7. Trabalhando com Repositórios remotos (GitHub)

 	- Criando um repositório no GitHub.

 	- Gerenciando repositórios remotos

 	- Enviando e recebendo alterações do repositório remoto.

 	- Criando Pull Requests



8. O arquivo .gitignore e .gitkeep


	- Entendendo GitFlow



	- integração com Visual Studio Code

### 

### O problema



 	- Como lidar com diversas alterações em seu projeto?

 	- Como tomar decisões que possam ser reversíveis?

 	- Como trabalhar com muitos contribuidores?

 	- Como distribuir?



Git é um software para gerenciamento de versão para arquivos de texto no computador.



Criado por Linus Torvalds para melhorar o trabalho colaborativo em torno o Kernel do Linux.



É open-source e pode ser instalado em qualquer plataforma.





##### Sobre os commits



*Como em um jogo, são checkpoints nos quais podemos salvar na memória o avanço em determinada tarefa.*



*Podemos criar mais de um checkpoint/commit conforme avançamos na tarefa principal.* 


*Commits podem ser realizados tanto na ramificação principal do projeto quanto em ramificações secundárias.*


*Ramificações secundárias são criadas a partir de um commit na ramificação principal do seu projeto, como se fossem caminhos alternativos, cópias do caminho original. Esses caminhos alternativos, ao serem iniciados, copiam o ultimo checkpoint do caminho principal. Dessa forma, podemos realizar diversas alterações no trabalho inicial, sem comprometer o que já havia sido salvo. Posteriormente, uma pessoa responsável por todo o projeto, pode realizar um "merge", que é uma integração entre os caminhos secundários com o caminho principal. Essa integração pode acontecer com aproveitamento das alterações realizadas numa ramificação secundária ou não.*



##### Introdução ao terminal



###### Comandos bash



ls -> listar arquivos e pastas de onde eu estou

cd -> muda você do diretório da onde você está

pwd -> mostra o caminho absoluto da onde estou

ls -a -> mostra arquivos ocultos

cd .. -> vai para a pasta acima da qual você está

mkdir -> cria uma nova pasta

cat <nome\_arquivo> -> mostra o que tem dentro de um arquivo



Toda e qualquer pasta tem dois arquivos dentro "." e "..". Se digitarmos "ls -a" aparecem arquivos ocultos, que são os arquivos que começam com ".".



O ".." é a pasta mãe dessa pasta.



Se entrei em Desktop e quero voltar para a pasta de cima dela, basta usar o comando "cd ..".



O "." é a referência da pasta para ela mesma. O "." é a própria pasta.



Para criar uma pasta nova, usamos o comando "mkdir".



Qualquer pasta do seu computador é uma pasta normal na qual podemos criar arquivos de texto dentro dela.



Para ver o que tem dentro de um arquivo usamos "cat <nome\_arquivo>".



##### Iniciando um repositório



Começamos a tornar a pasta especial usando o git nela. Para deixarmos a pasta "especial", usamos o comando "git init ." Ser especial, significa uma pasta que pode ter um repositório git, ou seja, podemos versionar os arquivos dentro dela:



*Initialized empty Git repository in C:/Users/jonat/OneDrive/Área de Trabalho/workspace/cursos/git-github/curso-de-git-e-github-2025/.git/*



Para desfazer isso, basta excluir a nova pasta criada, a pasta ".git". Para isso, usamos o comando "rm -rf .git/"



git init . -> **inicia um repositório git no diretório em que você está.**

rm -rf -> **não pede confirmação e apaga todas as pastas de forma recursiva.**



git status -> **mostra como está seu diretório**



*On branch main*



*No commits yet* -> **sem checkpoints**



*Untracked files:* -> **arquivos que ainda não foram apresentados para versionamento ao git**

  *(use "git add <file>..." to include in what will be committed)*

        *README.md*

        *comandos\_bash.txt*



*nothing added to commit but untracked files present (use "git add" to track)*



git add <nome\_arquivo> -> **você escolhe o que você quer que seja adicionado para o commit**





*On branch main*



*No commits yet*



*Changes to be committed:* -> **arquivo sinalizado pelo comando "git add" como arquivo que será adicionado ao checkpoint**

  *(use "git rm --cached <file>..." to unstage)*

        *new file:   comandos\_bash.txt*



*Untracked files:*

  *(use "git add <file>..." to include in what will be committed)*

        *README.md*



git commit -m "mensagem" -> **é o commit. Estamos criando um checkpoint e criando uma descrição.**



na primeira vez, aparece um erro, pois,, todo commit deve ser assinado por alguém. para isso usamos:



git config --global user.email "jonathan.sienkiewicz@gmail.com"

git config --global user.name "Jonathan Sienkiewicz"



ao realizar o commit novamente, temos a mensagem: 



*$ git commit -m "primeiros comandos bash"*

*\[main (root-commit) 708a0c0] primeiros comandos bash* <b>-> na main, criamos um commit com esse hash/identificador "*708a0c0*"</b>

 *1 file changed, 3 insertions(+)* <b>-> um arquivo foi alterado, com 3 inserções (o arquivo tinha 3 linhas)</b>

 *create mode 100644 comandos\_bash.txt* <b>-> criado</b>



*$ git status*

*On branch main* -> **onde você está**

*nothing to commit, working tree clean* **-> significa que não há nenhum arquivo alterado para ser salvo**



Todos os checkpoints/commits ficam salvos dentro da pasta ".git". Não mexemos nessa pasta.



Para criar e editar um arquivo, usamos um editor de texto dentro do bash. O nome do editor que vamos usar no bash é o "nano".



nano <nome\_arquivo> -> cria arquivo e abre um editor de texto dentro do bash



*$ git status*

*On branch main*

*Changes not staged for commit:* -> **mostra que os arquivos foram modificados**

  *(use "git add <file>..." to update what will be committed)*

  *(use "git restore <file>..." to discard changes in working directory)*

        *modified:   README.md*

        *modified:   comandos\_bash.txt*



*Untracked files:*  <b>-> arquivo que nunca participou de nenhum commit/é novo.</b>

  *(use "git add <file>..." to include in what will be committed)*

        *comandos\_git.txt*



*no changes added to commit (use "git add" and/or "git commit -a")*



Para que os dois arquivos entrem no mesmo commit/checkpoint usamos o comando: "git add ."



Git log -> **para vermos o histórico de todos os saves/checkpoints/commits na tela do bash**
