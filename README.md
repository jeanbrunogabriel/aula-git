1. Introdução e Conceitos

1 - 1. Por que o Git é considerado um sistema de controle de versão
distribuído?

 - Porque cada desenvolvedor tem uma cópia completa do repositório, permitindo trabalhar offline e facilitando a colaboração.

2. Qual a diferença entre working directory, staging area e repository?
  
  - Working Directory: É o diretório onde os arquivos do projeto estão localizados e onde as alterações são feitas. 
  - Staging Area: É uma área intermediária onde as alterações são preparadas antes de serem confirmadas (committed) no repositório.
  - Repository: É o local onde todas as versões do projeto são armazenadas, incluindo o histórico de alterações.

3. Para que serve o comando git clone ?

 - O comando git clone é usado para criar uma cópia local de um repositório remoto.

4. Onde estão implementados fisicamente working directory, staging area
e repository ?

 - Working Directory: No sistema de arquivos local do desenvolvedor.
 - Staging Area: Em um arquivo oculto chamado .git/index dentro do diretório do repositório.
 - Repository: No diretório .git dentro do repositório local.

5. Quais os estados de um arquivo no repositório do git ?
  - Untracked: Arquivo não rastreado pelo Git.
  - Modified: Arquivo modificado, mas não preparado para commit.
  - Staged: Arquivo preparado para commit.
  - Committed: Arquivo que foi salvo no repositório.

6. Explique as possíveis transições de estado de um arquivo no
repositório do git ?
  - Untracked para Modified: Quando um novo arquivo é criado ou adicionado ao diretório de trabalho.
  - Modified para Staged: Quando o comando git add é usado para preparar o arquivo para commit.
  - Staged para Committed: Quando o comando git commit é usado para salvar as alterações no repositório.
  - Committed para Modified: Quando o arquivo é alterado novamente após o commit.


2. Prática com Git Local

Pergunta: Qual foi a mensagem exibida após o comando git init e o que
ela significa na prática?
  - A mensagem exibida foi "Initialized empty Git repository in $PWD/aula-git". Isso significa que um novo repositório Git vazio foi criado no diretório especificado, permitindo o rastreamento de versões dos arquivos nesse local.

Perguntas:
1. Qual o estado do arquivo antes e depois do git add ?
  - Antes o arquivo estava no estado untracked e depois do git add ele passou para o estado staged.
2. O que significa o estado untracked e tracked ?
  - Untracked significa que o arquivo não está sendo rastreado pelo Git, ou seja, ele não faz parte do controle de versão. Tracked significa que o arquivo está sendo monitorado pelo Git e suas alterações podem ser registradas no repositório.
3. Qual o objetivo do git commit ?
  - O objetivo do git commit é salvar as alterações preparadas (staged) no repositório, criando um ponto de verificação no histórico do projeto que pode ser referenciado posteriormente.
4. Qual o estado do arquivo após o git commit ?
  - Após o git commit, o estado do arquivo é committed, indicando que as alterações foram salvas no repositório.

Perguntas:
1. O que o comando git diff mostra?
  - O comando git diff mostra as diferenças entre os arquivos no working directory e o staging area, ou entre diferentes commits, dependendo dos parâmetros fornecidos. Ele exibe as linhas que foram adicionadas, removidas ou modificadas. Nesse caso, o comando exibe a nova linha no arquivo arquivo.txt 'Nova linha'.
2. Qual commit está atualmente apontado por HEAD?
  - HEAD está atualmente apontando para o commit com a mensagem "Primeiro commit" 
 
Perguntas:
1. Como verificar em qual branch você está?
  - Você pode verificar em qual branch você está usando o comando git branch ou git status.
2. O que acontece se você rodar git merge nova-feature estando na
branch principal?
  - Se você rodar git merge nova-feature estando na branch principal, as alterações feitas na branch nova-feature serão incorporadas à branch principal. Se houver conflitos entre as alterações, o Git solicitará que você resolva esses conflitos antes de concluir o merge.
