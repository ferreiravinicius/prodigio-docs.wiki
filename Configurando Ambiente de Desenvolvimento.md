1. [Maven](#maven)
    - [Configurando a Instalação](#configurando-a-instalação)
    - [Setando o Arquivo de Configuração (XML)](#setando-o-arquivo-de-configuração)
2. [JBoss (Servidor de Aplicação)](#jboss)
	- [Criando o Servidor](#criando-o-servidor)
	- [Configurando o Servidor e Conexões (standalone)](#configurando-o-servidor-e-conexões)
	- [Adicionando o Projeto ao Servidor](#adicionando-o-projeto-ao-servidor)
3. [PostgreSQL (Banco de Dados)](#postgresql)
	- [Iniciando o Servidor](#iniciando-o-servidor)
	- [Configurando Conexão ao Servidor e Banco de Dados](#configurando-conexão-ao-servidor-e-banco-de-dados)
4. [Projeto Prodigio](#projeto-prodigio)
	- [Instalando Plugins e Wizards](#instalando-plugins-e-wizards)
	- [Criando o Projeto](#criando-o-projeto)
	- [Atualizando Dependências](#atualizando-dependencias)
	- [Configurando o Arquivo de Persistência (datasource)](#configurando-o-arquivo-de-persistencia)


# Maven

### Configurando a Instalação

Na barra de menu superior do Eclipse Luna selecione `Window > Preferences`.  
No submenu `Maven > Installations` clique em `Add`.

![Instalação do Maven](./imagens/configurando-ambiente/maven/1-preferences-maven-installations-add.png)

No modal aberto, em `Installation Home` procure pelo diretório do Maven na pasta do Prodígio.  
_Como padrão em `C:\Prodemge\maven\apache-maven-x.x`._

![Selecionar o diretório do Maven](./imagens/configurando-ambiente/maven/2-preferences-maven-new-runtime-directory.png)

Uma vez de volta no submenu `Installations` certifique-se de selecionar o runtime adicionado na etapa anterior.

![Marcar o runtime correto](./imagens/configurando-ambiente/maven/3-maven-seleciona-runtime-aplica.png)

### Setando o Arquivo de Configuração

Na janela `Window > Preferences` selecione o submenu `Maven > User Settings`.  
No campo `User Settings` selecione o arquivo `settings.xml` no diretório do Maven disponibilizado na pasta do Prodígio.  
_Como padrão em `C:\Prodemge\maven\apache-maven-x.x\conf\settings.xml`_

![Selecione o XML de configuração](./imagens/configurando-ambiente/maven/4-preferences-usettings-browser.png)

# JBoss

### Criando o Servidor

Na barra de ferramentas superior do Eclipse Luna seleciona `Server > New server`.

![Novo Servidor JBoss](./imagens/configurando-ambiente/jboss/1-toolbar-newserver.png)

Na janela aberta selecione `Red Hat JBoss Middleware > JBoss Enterprise Application Platform 6.1+` e clique em `Next`.

![Selecione JBoss Enterprise Application Platform 6.1+](./imagens/configurando-ambiente/jboss/2-redhat-jboss6-next.png)

Certifique-se de selecionar `Create new runtime (next page)` e clique em `Next`.

![Criar novo runtime](./imagens/configurando-ambiente/jboss/3-newruntime-next.png)

No campo `Home Directory` selecione o diretório do JBoss disponibilizado na pasta do Prodígio (_padrão `C:\Prodemge\servers\jboss-eap-6.4`_).  
Em `Runtime JRE` marque `Alternate JRE` e selecione o `jdk1.8.0_72` e clique em `Finish`. 

### Configurando o Servidor e Conexões

Na view `Servers` do Eclipse Luna abra o arquivo de configuração do servidor em `Filesets > Configuration File > standalone.xml`.  

![Editar Standalone.xml](./imagens/configurando-ambiente/jboss/8-standalone-view-servers.png)

Na tag `datasource`, nas propriedades `jndi-name` e `pool-name` troque "*NOMEAPLICACAO*" pelo nome da sua aplicação.  
Na tag `connection-url` troque "*NOMEBANCODEDADOS*" pelo nome que sera dado ao banco de dados.

O nome utilizado nas propriedades do `datasource` devem ser o **mesmo** configurado no arquivo de [configuração de persistência do projeto](#configurando-o-arquivo-de-persistencia).

```xml
...
<datasources>
	<datasource jta="false" jndi-name="java:/NOMEAPLICACAO-ds" pool-name="java:/NOMEAPLICACAO-ds" enabled="true" spy="false" use-ccm="false">
		<connection-url>jdbc:postgresql://localhost:5432/NOMEBANCODEDADOS</connection-url>
...
```

Salve o arquivo e o servidor estará devidamente configurado.

### Adicionando o Projeto ao Servidor

**Nota:** para este passo é necessário já ter [criado um projeto do Prodígio](#).
Caso queira prosseguir apenas com a configuração de ambiente, e retornar posteriormente para configurar a aplicação, pule para a [configuração do banco de dados](#postgreSQL).

Na view `Servers` clique com o botâo direito no servidor JBoss e selecione `Add and Remove`.

![Adicionando Projeto ao Servidor](./imagens/configurando-ambiente/jboss/6-add-projeto-servidor.png)

Selecione os dois jars do projeto disponiveis em `Available`<sup>1</sup>, clique em `Add >`<sup>2</sup> e `Finish`<sup>3</sup>.

![Adicionando Projeto](./imagens/configurando-ambiente/jboss/7-add-available-configured.png)

Agora em diante o projeto esta pronto para ser publicado. Selecione os jars na view `Servers` clique com o botão direito sobre eles e selecione `Full Publish`.  
Ao iniciar o servidor, sua aplicação podera ser acessada pela url `**http://localhost:8080/NOMEAPLICACAO-frontend**`

# PostgreSQL

### Iniciando o Servidor

Execute o Portable PostgreSQL disponibilizado na pasta do Prodígio (_como padrão em `C:\Prodemge\databases\postgre_portable\PortablePostgreSQL.exe`_).  

Na barra de tarefas do Windows clique com o botão direito no ícone do PostgreSQL e selecione `Progs > Start PostgreSQL`.

![Startando Banco de Dados](./imagens/configurando-ambiente/postgresql/1-start.png)

Um prompt irá abrir com a mensagem "server starting" confirmando a inicialização do servidor. O prompt deverá ser **mantido aberto** durante o desenvolvimento. 

### Configurando Conexão ao Servidor e Banco de Dados 

Inicie o `pgAdmin` clicando com o botâo direito no ícone do PostgreSQL, disponível na barra de tarefas e selecione `Progs > Start pgAdmin`.

![Iniciando o pgAdmin](./imagens/configurando-ambiente/postgresql/3-start-pgadmin.png)

Selecione `Adicionar conexão a um servidor` clicando no ícone da tomada.

![Nova conexão com banco de dados](./imagens/configurando-ambiente/postgresql/4-novaconexao.png)

Configure as propriedades do novo servidor conforme a imagem abaixo.
Em `Nome` escolha um nome para identificar a conexão, em `Máquina` insira o hostname ou IP do banco de dados e pressione `OK`.

![Configurando Propriedades do Servidor](./imagens/configurando-ambiente/postgresql/5-dados-servidor.png)

Uma vez com a conexão criada e configurada, dê um duplo clique sobre a label da conexão para inciar a conexão com banco.
Em seguida pressione com o botão direito sob o submenu `Bancos de Dados` e selecione `Novo Banco de Dados`.

![Criando um Banco de Dados](./imagens/configurando-ambiente/postgresql/4.5-novo-banco-de-dados.png)

Configure as propriedades da conexão conforme imagem abaixo.
Em `nome` escolha um nome para o banco de dados da sua aplicação, em `Dono` selecione `postgres` e pressione `OK`.

![Configurando Banco de Dados](./imagens/configurando-ambiente/postgresql/6-novo-banco-dados.png)

Após a configuração do banco de dados certifique-se de [configurar o servidor JBoss apropriadamente com as informações da conexâo](#configurando-o-servidor-e-conexões).

# Projeto Prodigio

### Instalando Plugins e Wizards

(?) TODO

### Criando o Projeto 

No Eclipse Luna pressione `Ctrl + N` para criar um novo projeto e selecione o wizard de criação de projeto em `Proddígio Wizards > Novo Projeto`.

![Criando Novo Projeto](./imagens/configurando-ambiente/prodigio/1-novo-projeto.png)

No campo `Project name` digite um nome para sua aplicação e clique em Finish.

![Escolhendo o Nome do Projeto](./imagens/configurando-ambiente/prodigio/2-novo-projeto-config.png)

Uma estrutura de arquivos similar a imagem abaixo ira ser criada na view `Project Explorer` do Eclipse.

![Estrutura de Arquivos](./imagens/configurando-ambiente/prodigio/4-estrutura-explorer.png)

### Atualizando Dependências

Verifique se o projeto está configurado com a versão mais recente do Prodigio, para isso abra o arquivo de configuração do Maven na pasta principal com o nome do projeto, em `nomeprojeto > pom.xml` e certifique-se de que esteja usando a versão mais recente. 

```xml
...
<version.prodigio>8.1.001-SNAPSHOT</version.prodigio>
...
```
<sup><sup>NOTA</sup> Até a publicação deste, a versão mais recente é a 8.1.001-SNAPSHOT.</sup>

Em seguida, selecione os diretórios do projeto na view `Project Explorer` do Eclipse, clique com o botão direito sobre eles e selecione `Maven > Update Project` (atalho `ALT + F5`). Marque a opção `Force Update of Snapshots/Releases`, selecione todas as pastas do projeto e pressione `OK`.

![Atualizando Dependências](./imagens/configurando-ambiente/prodigio/3-atualiza-dependencias.png)

Agora basta aguardar o processo de atualização das dependências e construção do workspace.  
Uma vez com o projeto criado e com as dependências atualizadas prossiga [adicionando o projeto ao servidor do Jboss](#adicionando-o-projeto-ao-servidor).

### Configurando o Arquivo de Persistência 

Para que ocorra o mapeamento objeto-relacional com o banco de dados é necessário configurar o Hibernate.  
Pressione `Ctrl + Shift + R` e abra o arquivo `persistence.xml`, como padrão localizado em `tutorial-backend/src/main/resources/META-INF`.

Na tag `non-jta-data-source` altere o "*NOMEAPLICACAO*" pelo nome da sua aplicação e certifique de que foi utilizado o mesmo *datasource* na [configuração do Jboss](#configurando-o-servidor-e-conexoes).

```xml 
...
<non-jta-data-source>java:/NOMEAPLICACAO-ds</non-jta-data-source>
...
```
