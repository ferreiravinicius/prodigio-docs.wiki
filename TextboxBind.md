1. [TextboxBind](#componente-textboxbind)
    + [Utilização](#utilização)
2. [Componentes Estendidos com Máscara](#componentes-estendidos-com-máscara)
    + [CpfboxBind](#componentes-estendidos-com-máscara)
    + [CepboxBind](#componentes-estendidos-com-máscara)
    + [MoneyboxBind](#componentes-estendidos-com-máscara)
    + [TelefoneboxBind](#componentes-estendidos-com-máscara)
3. [Sumário](#sumário)
    + [Atributos Essenciais](#atributos-essenciais)
    + [Atributos de Configuração](#atributos-de-configuração)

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

---

## Componentes Estendidos com Máscara

Existem diversos componentes previamente configurados com máscaras de entrada e prontos para uso. Herdam as funcionalidades e funcionamento do `TextboxBind`.

| Tag | Máscara | Tipo do Objeto | Imagem |
| :--- | :--------- | :------: | :------ |
| `<cpfboxbind />` | CPF | `String` | ![Cpfboxbind](./imagens/componentes/cpfboxbind.png) |
| `<cepboxbind />` | CEP | `String` | ![Cepboxbind](./imagens/componentes/cepboxbind.png) |
| `<moneyboxbind />` | Moeda | **`BigDecimal`** | ![MoneyboxBind](./imagens/componentes/moneyboxbind.png) |
| `<telefoneboxbind />` | Telefone | `String` | ![TelefoneBoxBind](./imagens/componentes/telefoneboxbind.png) |

---

## Sumário 

#### Atributos Essenciais

| Nome	    | Tipo      | Descrição     |
| :-------  | :-------: | :------------ | 
| `nomeDoObjeto` | `String` | Especifica o objeto, do tipo [`String`](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html "java.lang.String"), que será vinculado ao componente. Normalmente uma propriedade da classe entidade acessado pela expressão `classecontrole.objetoAtual.propriedade`.  |
| `id` | `String`  | Define um identificador único na *Zul* e funciona como alias para `nomeDoObjeto`, especificando apenas o nome da propriedade da classe entidade que será vinculada ao componente. **Não sobrescreve** o `nomeDoObjeto` se o mesmo tiver sido setado explicitamente. |

#### Atributos de Configuração

| Nome	    | Tipo      | Descrição     |
| :-------  | :-------: | :------------ | 
| `upper` | `Boolean` | Define se o texto sera convertido para caixa alta. Padrão `true`. |
| `validarCampo` | `Boolean` | Define se o campo será validado pelas regras de negócio. Padrão `true`. | 
| `type` | `String` | Se setado como *password* os caracteres não podem ser vistos e são substituídos por asteriscos. |
