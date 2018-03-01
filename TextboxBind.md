1. [TextboxBind](#componente-textboxbind)
    + [Utilização](#utilizaçao)
    + [Atributos](#atributos-xml)
2. [Componentes Estendidos com Máscara](#componentes-estendidos-com-mascara)
    + [CpfboxBind](#componente-cpfboxbind)
    + [CepboxBind](#componente-cepboxbind)
    + [MoneyboxBind](#componente-moneyboxbind)
    + [TelefoneboxBind](#componente-telefoneboxbind)

## Componente TextBoxBind

![Textboxbind](./imagens/componentes/textboxbind.png)

Este componente é uma *caixa de texto* utilizada para a manipulação de texto pelo usuário. Possuí *bind* com a propriedade da classe entidade que for setada no atributo `nomeDoObjeto`.

## Utilização

O código a seguir exemplifica o uso típico do componente. Em XML na página ZUL:

```xml
<textboxbind 
	nomeDoObjeto="classecontrole.objetoAtual.minhaPropriedade">
</textboxbind>
```

ou

```xml
<textboxbind 
	id="minhaPropriedade">
</textboxbind>
```

Onde na classe entidade definimos uma propriedade do tipo `String`:

```java
public class MinhaEntidadeVO extends TutorialBaseVO {
	...
	private String minhaPropriedade;

	public String getMinhaPropriedade() {
		return minhaPropriedade;
	}

	public void setMinhaPropriedade(String minhaPropriedade) {
		this.minhaPropriedade= minhaPropriedade;
	}

	...
	//Demais propriedades ocultadas para brevidade do exemplo
}
```

## Sumário 

#### Atributos XML

| Nome	    | Tipo      | Descrição     |
| :-------  | :-------: | :------------ | 
| nomeDoObjeto | String | Especifica o objeto, do tipo [`String`](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html "java.lang.String"), que será vinculado ao componente. Normalmente uma propriedade da classe entidade acessado pela expressão `classecontrole.objetoAtual.propriedade`.  |
| id | String  | Define um identificador único na *Zul* e funciona como alias para `nomeDoObjeto`, especificando apenas o nome da propriedade da classe entidade que será vinculada ao componente. **Não sobrescreve** o `nomeDoObjeto` se o mesmo tiver sido setado explicitamente. |
| multiplo | Boolean  | Especifica se o componente irá possuir seleção múltipla. Padrão `false`. |

## Componentes Estendidos com Máscara

Existem diversos componentes devidamente configurados com máscaras nos campos referente a dados utilizados constantemente nos sistemas, e que herdam de TextboxBind.

| Tag | Descrição | Imagem |
| :--- | --------- | :------ |
| `<cpfboxbind />` | Máscara de CPF | ![Cpfboxbind](./imagens/componentes/cpfboxbind.png) |
 