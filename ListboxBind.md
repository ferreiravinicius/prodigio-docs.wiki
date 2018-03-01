1. [ListboxBind](#componente-listboxbind)
    + [Utilização](#utilização)
3. [Sumário](#sumário)
    + [Atributos Essenciais](#atributos-xml)

## Componente Listboxbind

###### public class ListboxBind <br> extends org.zkoss.zul.Listbox implements org.zkoss.zk.ui.ext.AfterCompose

![ListboxBind](./imagens/componentes/listboxbind.png "Componente ListboxBind")

Componente utilizado para listagem e seleção múltipla de uma coleção de objetos. Representa uma relação [`@ManyToMany`](https://docs.oracle.com/javaee/7/api/javax/persistence/ManyToMany.html "javax.persistence.ManyToMany").

## Utilização

O código a seguir exemplifica o uso típico do componente. Em XML na página ZUL:

```xml
<listboxbind
	multiplo="true"
	nomeDoObjeto="classecontrole.objetoAtual.colecaoPersistida"
	colecaoModelo="classecontrole.colecaoModelo"
	label="Título Cabeçalho" />
```

Na classe entidade temos uma coleção que representa os dados persistidos e que foi setado no atributo xml `nomeDoObjeto` do componente:

```java
public class MinhaEntidadeVO extends TutorialBaseVO {
	...
	private Set<OutraEntidadeVO> colecaoPersistida = 
                                     new LinkedHashSet<OutraEntidadeVO>();
	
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

Na classe controle respectiva à entidade fornecemos uma lista modelo contendo todos os itens que poderão ser selecionados pelo usuário:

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

| Nome	    | Tipo      | Descrição     |
| :-------  | :-------: | :------------ | 
| `nomeDoObjeto` | String | Especifica o objeto, do tipo [`Collection`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html "java.util.Collection"), que será vinculado ao componente e será persistido com os itens selecionados. Normalmente uma propriedade da classe entidade acessado pela expressão `classecontrole.objetoAtual.propriedade`.  |
| `colecaoModelo` | String | Especifica o objeto, do tipo [`Collection`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html "java.util.Collection"), que servirá de modelo para preencher o componente com os itens selecionáveis. |
| `multiplo` | Boolean | Especifica se o componente irá possuir seleção múltipla. Padrão `false`. |


