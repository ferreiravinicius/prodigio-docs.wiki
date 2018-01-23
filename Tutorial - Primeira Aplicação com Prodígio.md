
- [Introdução](#introdução)
- [Criando o Projeto](#criando-novo-projeto)
- [Verificando Dependências](#verificando-dependencias)
- [Criando Entidade](#criando-uma-entidade)
- [Criando Controller](#criando-o-controller)
- [Criando Interface (zul)](#criando-a-zul)

### Introdução

Este tutorial tem como objetivo introduzir os conceitos iniciais e essenciais para o desenvolvimento de uma aplicação utilizando o Metaframework Prodigio.  
Abordaremos como criar Entidades, Controllers, Interfaces e Regras de Negócio.
Utilizaremos um caso de uso simples, que consiste apenas em uma entidade que registra tarefas, com descrição e datas.

### Criando Novo Projeto

No Eclipse Luna pressione `Ctrl + N` para criar um novo projeto e selecione `Proddígio Wizards > Novo Projeto`.

![Criando Novo Projeto](./imagens/tutorial-rapido/1-novo-projeto.png) 

No campo `Project name` digite um nome para sua aplicação e clique em `Finish`.  
Neste tutorial iremos nomear o projeto como `tutorial` e partiremos do princípio de que você esteja fazendo o mesmo.

![Configurando Novo Projeto](./imagens/tutorial-rapido/2-novo-projeto-config.png)

### Verificando Dependências

Verifique se o projeto está configurado com a versão mais recente do Prodigio, para isso abra o arquivo de configuração do Maven na pasta principal, em `tutorial > pom.xml`. 

```xml
...
<version.prodigio>8.1.001-SNAPSHOT</version.prodigio>
...
```

Em seguida, para atualizar as dependências selecione os diretórios do projeto, no `Project Explorer` do Eclipse, clique com o botão direito sobre eles e selecione `Maven > Update Project` (atalho `ALT + F5`). Marque a opção `Force Update of Snapshots/Releases`, selecione todas as pastas do projeto e pressione `OK`.

![Atualizando Dependências](./imagens/tutorial-rapido/3-atualiza-dependencias.png)

Agora basta aguardar o processo de atualização das dependências.

### Criando uma Entidade

Uma Entidade é a representação de uma classe do domínio. Normalmente é a classe que representa um objeto que sera persistido.  
Nesta etapa iremos criar uma entidade para "Tarefas".

**Regras de Nomenclatura**  
> As entidades devem iniciar com **letra maiúscula** e ter o sufixo **VO**. 
> Por exemplo, uma entidade que representa um "funcionáio" deve ser ser nomeada `FuncionarioVO`.  

**Importante**
> As entidades devem ser **obrigatoriamente** criadas no domínio da aplicação, sendo assim, no diretório `nomeaplicacao-domain`.

Para criar uma entidade, clique com o botão direito sobre o diretório `tutorial-domain` e pressione `New > Class`.  
Certifique-se de que os campos estão preenchidos conforme imagem abaixo e pressione `Finish`.

![Nova Classe Entidade](./imagens/tutorial-rapido/5-nova-entidade.png)

<sup><sup>1</sup>O campo package deve ser preenchido como `br.gov.prodemge.prodigio.tutorial.entidades.tarefa` </sup>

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

Um Controller [TODO]

**Regras de Nomenclatura**  
> Os *Controllers* devem iniciar com **letra maiúscula** e ter o sufixo **Ctr**. 
> Por exemplo, um *controller* para a entidade "funcionáio" deve ser ser nomeada `FuncionarioCtr`.  

**Importante**
> Os *controllers* devem ser **obrigatoriamente** criados no **frontend** da aplicação, sendo assim, no diretório `nomeaplicacao-frontend`.

Para criar um *controller*, clique com o botão direito sobre o diretório `tutorial-frontend` e pressione `New > Class`.  
Em seguida preencha os campos conforme imagem abaixo.

![Novo Controller](./imagens/tutorial-rapido/6-novo-controller.png)

<sup><sup>1</sup>O campo package deve ser preenchido como `br.gov.prodemge.prodigio.tutorial.controle.tarefa`</sup>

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

<sup><sup>1</sup>O método sobrescrito `doAfterCompose()` executa algum código após renderizar os componentes na página.</sup>

### Criando a Zul

Os arquivos com extensão `.zul` são as telas da aplicação, que utilizam as tecnologias do [ZK](https://www.zkoss.org), que é um framework para criação de interfaces gráficas baseadas em componentes.  

**Regras de Nomenclatura**
> Os nomes das interfaces devem ser em **minúsculas** e sem prefixo ou sufixo.
> Por exemplo, uma *zul* para "funcionário" devera ser nomeada `funcionario.zul`.

**Importante**
> As *zuls* devem ser criadas no **frontend** da aplicação.

Para criar uma *zul*, clique com o botão direito sobre o diretório `/tutorial-frontend/src/main/webapp/br/gov/prodemge/prodigio/tutorial/visao` e selecione `New > Folder` e então crie uma subpasta com o nome de `tarefa`.

![Criando a pasta da Zul](./imagens/tutorial-rapido/7-new-folder.png)

Uma vez com o diretório criado, clique com o botão direito sobre ele, selecione `New > File`, nomeie o novo arquivo como `tarefa.zul` e clique em `Finish`.

![Criando a Zul](./imagens/tutorial-rapido/8-nova-zul.png)

Um arquivo `.zul` em branco será gerado, nele insira o código a seguir.

```xml
<window id="tarefa_window"
	apply="br.gov.prodemge.prodigio.tutorial.controle.tarefa.TarefaCtr"
	sizable="true" title="Tarefa">
	<div id="barradebotoes" align="right" />

	<selecaobox>
		<sylistbox id="listaSelecao">
			<auxhead class="cabecalhoPesquisa">
				<auxheader>
					<label value="ID:" />
					<intboxarg id="idArg"></intboxarg>
				</auxheader>
			</auxhead>

			<listhead id="cabecalho">
				<listheadersort label="ID" value="id" />
				<listheadersort label="Descricao" value="descricao" />
				<listheadersort label="Data Inicial" value="dataInicial" />
				<listheadersort label="Data Final" value="dataFinal" />
			</listhead>

			<listitem height="25px">
				<listcellbind label="id"></listcellbind>
				<listcellbind label="descricao"></listcellbind>
				<listcellbind label="dataInicial"></listcellbind>
				<listcellbind label="dataFinal"></listcellbind>
			</listitem>

		</sylistbox>
	</selecaobox>

	<manutencaobox>
		<tablelayout>
			<tablechildren>
				<vbox>
					<label value="Id" />
					<label value="@{classecontrole.objetoAtual.id}" />

					<label value="Descrição " />
					<textboxbind
						nomeDoObjeto="classecontrole.objetoAtual.descricao">
					</textboxbind>

					<label value="Data Inical " />
					<dateboxbind
						nomeDoObjeto="classecontrole.objetoAtual.dataInicial">
					</dateboxbind>

					<label value="Data Final " />
					<dateboxbind
						nomeDoObjeto="classecontrole.objetoAtual.dataFinal">
					</dateboxbind>
				</vbox>
			</tablechildren>
		</tablelayout>
	</manutencaobox>

</window>
```

Neste artigo não entraremos em detalhes sobre a criação de interfaces. Acesse a [documentação dos componentes](componentes) para aprofundar no assunto.


### Criando Regras de Negócio

As Regras de Negócio...

**Regras de Nomenclatura**  
> As regras de negócio devem iniciar com **letra maiúscula** e ter o sufixo **RN**. 
> Por exemplo, uma classe com regras de negócio para uma entidade que representa um "funcionáio" deve ser ser nomeada `FuncionarioRN`.
  
**Importante**
> As regras de negócio devem ser **obrigatoriamente** criadas no **backend** da aplicação, sendo assim, no diretório `nomeaplicacao-backend`.

Para criar uma classe para regras de negócio, clique com o botão direito sobre o diretório `/tutorial-backend`, selecione `New > Class` e preecha os campos conforme imagem abaixo.

![Regra de Negocio](./imagens/tutorial-rapido/10-nova-rn.png)

No exemplo a seguir definimos duas regras de negócio para o domínio "Tarefas".  
No primeiro método `regraDescricao` definimos que o campo descrição não pode ser nulo e nem ter menos de 3 caracteres.  
No segundo método `regraDatas` definimos que a `Data Inicial` não pode ser posterior a `Data Final`.

```java
public class TarefaRN extends TutorialBaseRN {
	@RegraDeNegocio(autor = "Autor", codigo = "SEUCODIGO01", ordem = 1, fluxo = Constantes.FLUXO.GRAVAR, momentoDeExecucao = MomentoDeExecucao.ANTES)
	public void regraDescricao(TarefaVO tarefa) {

		Map<String, String> erros = new LinkedHashMap<String, String>();

		if (tarefa.getDescricao().length() < 3)
			erros.put("descricao",
					"A descrição deve conter no minímo 3 caracteres!");

		if (!erros.isEmpty())
			throw new ViolacaoDeRegraEx(erros);

	}

	@RegraDeNegocio(autor = "Autor", codigo = "SEUCODIGO02", ordem = 1, fluxo = Constantes.FLUXO.GRAVAR, momentoDeExecucao = MomentoDeExecucao.ANTES)
	public void regraDatas(TarefaVO tarefa) {

		Map<String, String> erros = new LinkedHashMap<String, String>();

		if (tarefa.getDataInicial() == null || tarefa.getDataInicial() == null)
			throw new ViolacaoDeRegraEx("Os campos não podem ser nulos!");
		
		else if (tarefa.getDataInicial().compareTo(tarefa.getDataFinal()) > 0) {
			erros.put("dataInicial",
					"A data inicial não pode ser maior que a data final!");
			erros.put("dataFinal", "A data final não pode ser menor que a data inicial!");
		}

		if (!erros.isEmpty())
			throw new ViolacaoDeRegraEx(erros);

	}
}
```
 
Utilizamos a [anotação `@RegraDeNegocio`](regra-de-negocios] para definir que o método seguinte é uma regra e para setar algumas configurações de como e quando a regra vai ser aplicada.


