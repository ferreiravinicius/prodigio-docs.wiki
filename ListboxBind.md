###### public class ListboxBind <br> extends org.zkoss.zul.Listbox implements org.zkoss.zk.ui.ext.AfterCompose

![ListboxBind](./imagens/componentes/listboxbind.png "Componente ListboxBind")

Componente utilizado para listagem e seleção múltipla de uma coleção de objetos. Representa uma relação [`@ManyToMany`](https://docs.oracle.com/javaee/7/api/javax/persistence/ManyToMany.html "javax.persistence.ManyToMany").

## Utilização

O código a seguir exemplifica o uso típico do componente, em XML na página ZUL:

```xml
<listboxbind
	multiplo="true"
	nomeDoObjeto="classecontrole.objetoAtual.colecaoPersistida"
	colecaoModelo="classecontrole.colecaoModelo"
	label="Título Cabeçalho" />
```

Na classe entidade temos uma coleção que representa os dados persistidos e que foi setado no atributo `nomeDoObjeto` do XML:

```java
public class MinhaEntidadeVO extends TutorialBaseVO {
	...
	
	private Set<OutraEntidadeVO> colecaoPersistida = new LinkedHashSet<OutraEntidadeVO>();
	
	@ManyToMany(fetch = FetchType.EAGER)
	public Set<OutraEntidadeVO> getColecaoPersistida() {
		return colecaoPersistida;
	}

	public void setColecaoPersistida(Set<OutraEntidadeVO> colecaoPersistida) {
		this.colecaoPersistida = colecaoPersistida;
	}
	
	...
	
	//Demais propriedades ocultadas para brevidade do exemplo
}
```

Na classe controle respectiva à entidade fornecemos uma lista modelo contendo todos os itens que poderão ser selecionados:

```java
public class MinhaEntidadeCtr extends TutorialBaseCtr<MinhaEntidadeVO> {

	...
	
	public Set<OutraEntidadeVO> getColecaoModelo() {
		try {
			return repositorio().listar(new OutraEntidadeVO());
		} catch (Exception e) {
			e.printStackTrace();
		}
		
		return null;
	}
	
	...
	
	//Demais propriedades ocultadas para brevidade do exemplo
}	
```

Talvez você queira filtrar os itens que irão pertencer o modelo para limitar quais objetos podem ser selecionados pelo usuário.

## Sumário

#### Atributos XML

| Nome		| Tipo		| Padrão		| Descrição		|
| :-------: | :-------: | :------------ | :------------ | 
| nomeDoObjeto | String | N/A | Especifica o objeto (coleção) que será vinculado ao componente e será persistido com os itens selecionados. Normalmente uma propriedade da entidade acessado pela expressão `classecontrole.objetoAtual.propriedade`.  |
| colecaoModelo | String | N/A | Especifica a coleção que servirá de modelo ao listar todos os objetos que poderão ser selecionados. |
| multiplo | Boolean | false | Especifica se o componente irá possuir seleção múltipla. |


