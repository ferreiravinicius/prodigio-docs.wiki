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

Uma Entidade é a representação de uma classe do domínio. Normalmente é a classe que representa um objeto que sera persistido.  
Nesta etapa iremos criar uma entidade para "Tarefas".

**Importante**  
> Conforme as regras de nomenclatura do Prodigio, as entidades devem iniciar com **letra maiúscula** e ter o sufixo **VO**. 
> Por exemplo, uma entidade para um caso de uso de um "funcionáio" deve ser ser nomeada `FuncionarioVO`.  
> As entidades devem ser **obrigatoriamente** criadas no domínio da aplicação, sendo assim, no diretório `nomedaaplicacao-domain`.

Para criar uma entidade, clique com o botão direito sobre o diretório `tutorial-domain` e pressione `New > Class`.  
Certifique-se de que os campos estão preenchidos conforme imagem abaixo e pressione `Finish`.

![Nova Classe Entidade](./imagens/tutorial-rapido/5-nova-entidade.png)

<sup>O package deve conter como sufixo o nome do domínio `br.gov.prodemge.prodigio.tutorial.entidades.tarefa` </sup>

Uma vez com a classe gerada, herde de `ProVO` e crie os atributos conforme o código abaixo.

```java
package br.gov.prodemge.prodigio.tutorial.entidades.tarefa;

import java.util.Date;

import javax.persistence.Entity;
import javax.persistence.GeneratedValue;
import javax.persistence.GenerationType;
import javax.persistence.Id;
import javax.persistence.Table;

import br.gov.prodigio.entidades.ProVO;

@Entity
@Table(name="tarefa")
public class TarefaVO extends ProVO {

	private static final long serialVersionUID = -4314992947793025006L;

	private Long id;
	private String descricao;
	private Date dataInicial;
	private Date dataFinal;
	
	@Id
	@GeneratedValue(strategy=GenerationType.SEQUENCE)
	public Long getId() {
		return id;
	}
	
	public void setId(Long id) {
		this.id = id;
	}
	
	public String getDescricao() {
		return descricao;
	}
	
	public void setDescricao(String descricao) {
		this.descricao = descricao;
	}
	
	public Date getDataInicial() {
		return dataInicial;
	}
	
	public void setDataInicial(Date dataInicial) {
		this.dataInicial = dataInicial;
	}
	
	public Date getDataFinal() {
		return dataFinal;
	}
	
	public void setDataFinal(Date dataFinal) {
		this.dataFinal = dataFinal;
	}	
}
```

### Criando o Controller

Um Controller...

**Importante**  
> Conforme as regras de nomenclatura do Prodigio, os controllers devem iniciar com **letra maiúscula** e ter o sufixo **Ctr**. 
> Por exemplo, um controller para um caso de uso de um "funcionáio" deve ser ser nomeada `FuncionarioCtr`.  
> Os controllers devem ser **obrigatoriamente** criadas no **frontend** da aplicação, sendo assim, no diretório `nomedaaplicacao-frontend`.

Para criar um *controller*, clique com o botão direito sobre o diretório `tutorial-frontend` e pressione `New > Class`.  
Em seguida preencha os campos conforme imagem abaixo.

![Novo Controller](./imagens/tutorial-rapido/6-novo-controller.png)

<sup>^1O campo package deve ser preenchido como `br.gov.prodemge.prodigio.tutorial.controle.tarefa`</sup>

Uma vez com a classe gerada, herde de `ProCtr<TarefaVO>` e sobescreva o método `doAfterCompose()` conforme o código abaixo. 

```java
package br.gov.prodemge.prodigio.tutorial.controle.tarefa;

import org.zkoss.zk.ui.Component;

import br.gov.prodemge.prodigio.tutorial.entidades.tarefa.TarefaVO;
import br.gov.prodigio.controle.ProCtr;

public class TarefaCtr extends ProCtr<TarefaVO> {

	@Override
	public void doAfterCompose(Component componente) throws Exception {
		super.doAfterCompose(componente);
		pesquisar();
	}
	
}
```





