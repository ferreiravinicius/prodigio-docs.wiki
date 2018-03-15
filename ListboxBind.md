1. [ListboxBind](#componente-listboxbind)
    + [Utilização com Seleção Múltipla](#utilização-com-seleção-múltipla)
    + [Utilização com Detalhe (Detbox)](#utilização-com-detalhe)
2. [Sumário](#sumário)
    + [Atributos Principais](#atributos-principais)

## Componente Listboxbind

![ListboxBind](./imagens/componentes/listboxbind.png "Componente ListboxBind")

Componente utilizado para listagem e/ou seleção múltipla de uma coleção de objetos.

## Utilização com Seleção Múltipla

Normalmente utilizada para representar uma relação [`@ManyToMany`](https://docs.oracle.com/javaee/7/api/javax/persistence/ManyToMany.html "javax.persistence.ManyToMany").


O código a seguir exemplifica o uso típico do componente. Em XML na página ZUL:

```xml
<listboxbind
	isMultiplo="true"
	nomeDoObjeto="classecontrole.objetoAtual.colecaoPersistida"
	colecaoModelo="classecontrole.colecaoModelo"
	propriedadeVisualizada="nomePropriedade"
	titulo="Título Cabeçalho" />
```

Na classe **entidade** temos uma coleção que representa os dados persistidos e que foi setado no atributo xml `nomeDoObjeto` do componente:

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

Na classe **controle** respectiva à entidade fornecemos uma lista modelo contendo todos os itens que poderão ser selecionados pelo usuário:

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

## Utilização com Detalhe

TODO

## Sumário

#### Atributos Principais

| Nome	    | Tipo      | Descrição     |
| :-------  | :-------: | :------------ | 
| `isMultiplo` | Boolean | Especifica se o componente irá possuir seleção múltipla. Padrão `false`. |
| `nomeDoObjeto` | String | Especifica o objeto, do tipo [`Collection`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html "java.util.Collection"), que será vinculado ao componente e será persistido com os itens selecionados. Normalmente uma propriedade da classe entidade acessado pela expressão `classecontrole.objetoAtual.propriedade`.  |
| `colecaoModelo` | String | Especifica o objeto, do tipo [`Collection`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html "java.util.Collection"), que servirá de modelo para preencher o componente com os itens selecionáveis. |
| `propriedadeVisualizada` | String | Especifica o nome da propriedade no objeto que será exibida em cada item listado no componente. Se não especificado invoca o método `toString()` do objeto. |
| `titulo` | String | Define o título do cabeçalho do componente. Se não especificado o cabeçalho é omitido. |
| `isDetalhe` | Boolean | Especifica se o componente esta sendo usado em detalhe (sendo filho de um Detbox). Inferido como `true` ao renderizar o componente se o mesmo estiver aninhado com um Detbox. |


