# Conhecendo o Caso de Uso

TODO

# Colocando em Prática

### Criando Novo Projeto

No Eclipse Luna pressione `Ctrl + N` para criar um novo projeto e selecione `Proddígio Wizards > Novo Projeto`.

![Criando Novo Projeto](./imagens/tutorial-rapido/1-novo-projeto.png) 

Em `Project name` escolha um nome para sua aplicação e clique em `Finish`.  
Neste tutorial iremos nomear o projeto como `tutorial`.

![Configurando Novo Projeto](./imagens/tutorial-rapido/2-novo-projeto-config.png)

### Verificando Dependências

Verifique se o projeto esta configurado com a versão mais recente do Prodigio acessando no diretório principal do projeto o arquivo `tutorial > pom.xml`. 

```xml
...
<version.prodigio>8.1.001-SNAPSHOT</version.prodigio>
...
```

Em seguida, para atualizar as dependências selecione os arquivos do projeto e pressione com o botão direito `Maven > Update Project` (atalho `ALT + F5`), marque a opção `Force Update of Snapshots/Releases`, selecione todas as pastas do projeto e pressione `OK`.

![Atualizando Dependências](./imagens/tutorial-rapido/3-atualiza-dependencias.png)

Agora basta aguardar o processo de atualização.

### Criando uma Entidade

Uma Entidade é a representação de uma classe do domínio. 

> **Importante**  
> Conforme as regras de nomenclatura do Prodigio, as entidades devem iniciar com *letra maiúscula* e ter o sufixo *VO*. 
> Por exemplo, uma entidade para um caso de uso de um "funcionáio" deve ser ser nomeada `FuncionarioVO`.  
> As entidades devem ser *obrigatoriamente* criadas no domínio da aplicação, sendo assim, no diretório `tutorial-domain`.

Para criar uma entidade, clique com o botão direito sobre o diretório `tutorial-domain` e pressione `New > Class`.  
Certifique-se de que os campos estão preenchidos conforme imagem abaixo e pressione `Finish`.

![Nova Classe Entidade](./imagens/tutorial-rapido/5-nova-entidade.png)

<small>O package deve conter como sufixo o nome do domínio `br.gov.prodemge.prodigio.tutorial.entidades.tarefa` </small>



