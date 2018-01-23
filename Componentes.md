1. Entrada de Dados
	- [TextBoxBind](#componente-textboxbind)
	- [DateBoxBind](#componente-dateboxbind)
	- [CpfBoxBind](#componente-cpfdateboxbind)
	- [MoneyBoxBind](#componente-moneyboxbind)
	- [TelefoneBoxBind](#componente-telefoneboxbind)
2. Containers
	- [F]

## Componente TextBoxBind

![Textboxbind](./imagens/componentes/textboxbind.png)

Este componente é uma **caixa de texto** pode ser utilizado quando é necessário adicionar um campo do tipo **String**.  
Por exemplo, um campo para digitar o "nome" em uma entidade "funcionário".

- Vinculando Objetos ao Componente
	- `nomeDoObjeto` vincula um objeto ao componente epecificando _classecontrole.objetoAtual.**nomeDoAtributo**_.
	- `id` vincula um objeto ao componente especificando o **nome do atributo**.

- Propriedades 
	- `type` se setado como **password** os caracteres serão substituídor por asteríscos.
	
**Exemplos**
```xml
<textboxbind 
	nomeDoObjeto="classecontrole.objetoAtual.atributo">
</textboxbind>
```

ou

```xml
<textboxbind 
	id="atributoDoObjetoNaClasseDominio">
</textboxbind>
```


## Componente DateBoxBind

![Dateboxbind](./imagens/componentes/dateboxbind.png)

Este componente é uma **caixa de edição** que armazena uma data. Após clicar no ícone, um calendário irá surgir para uma data ser selecionada pelo usuário.

- Vinculando Objetos ao Componente
	- `nomeDoObjeto` vincula um objeto ao componente epecificando _classecontrole.objetoAtual.**nomeDoAtributo**_.
	- `id` vincula um objeto ao componente especificando o **nome do atributo**.

**Exemplos**
```xml
<dateboxbind 
	nomeDoObjeto="classecontrole.objetoAtual.atributoData">
</dateboxbind>
```

ou

```xml
<dateboxbind 
	id="atributoData">
</dateboxbind>
```
  
## Componente CpfBoxBind

![Cpfboxbind](./imagens/componentes/cpfboxbind.png)

Este componente é uma **caixa de texto** com máscara de CPF, recebendo valores do tipo **String**.

- Vinculando Objetos ao Componente
	- `nomeDoObjeto` vincula um objeto ao componente epecificando _classecontrole.objetoAtual.**nomeDoAtributo**_.
	- `id` vincula um objeto ao componente especificando o **nome do atributo** especificado na classe domínio.

**Exemplos**
```xml
<cpfboxbind 
	nomeDoObjeto="classecontrole.objetoAtual.atributoCpf">
</cpfboxbind>
```

ou

```xml
<dateboxbind 
	id="atributoCpf">
</dateboxbind>
```

## Componente MoneyBoxBind

![MoneyBoxBind](./imagens/componentes/moneyboxbind.png)

Este componente é uma **caixa de texto** com máscara de moeda, recebe valores do tipo **BigDecimal**.

- Vinculando Objetos ao Componente
	- `nomeDoObjeto` vincula um objeto ao componente epecificando _classecontrole.objetoAtual.**nomeDoAtributo**_.
	- `id` vincula um objeto ao componente especificando o **nome do atributo** especificado na classe domínio.

**Exemplos**
```xml
<cpfboxbind 
	nomeDoObjeto="classecontrole.objetoAtual.atributoBigDecimal">
</cpfboxbind>
```

ou

```xml
<dateboxbind 
	id="atributoBigdDecimal">
</dateboxbind>
```

## Componente TelefoneBoxBind

**Importante**
> Componente em fase de desenvolvilmento, o bind deve ser feito através do *nomeDoObjeto*.

![TelefoneBoxBind](./imagens/componentes/telefoneboxbind.png)

Este componente é uma **caixa de texto** com máscara de telefone, recebe valores do tipo **String**.

- Vinculando Objetos ao Componente
	- `nomeDoObjeto` vincula um objeto ao componente epecificando _classecontrole.objetoAtual.**nomeDoAtributo**_.

**Exemplos**
```xml
<telefoneboxbind 
	nomeDoObjeto="classecontrole.objetoAtual.atributoTelefone">
</telefoneboxbind>
```
  
## Componente Tabbox

![Tabbox](./imagens/componentes/tabbox.png)

Este componente é um *container* usado para agrupar componentes em abas separadas.  
Apenas uma aba é exibida por vez e é útil quando uma interface possuí muitos componentes e precisa de organização.

**Exemplo**
```xml
<tabbox>
	<tabs>
		<tab label="Primeira Aba" />
		<tab label="Segunda Aba" />
	</tabs>
	<tabpanels>
		<tabpanel>
			//Conteúdo da primeira aba
		</tabpanel>
		<tabpanel>
			//Conteúdo da segunda aba
		</tabpanel>
	</tabpanels>
</tabbox>
```

## Componente BandBoxBind

![BandBoxBind](./imagens/componentes/bandboxbind-enum.png)

1. Listando Valores de um Enum

**Requisitos**
- Um tipo [Enum](#) criado no domínio da aplicação
- Um atributo na classe Entidade com o tipo do Enum

Para listar os valores de uma enumeração num Bandbox basta vincular o atributo do tipo `Enum`, na classe entidade, a propriedade `nomeDoObjeto` do componente. 

```xml
<bandboxbind nomeDoObjeto="classecontrole.objetoAtual.atributoEnum"></bandboxbind>
```

2. Listando Valores de um Objeto

```xml
<bandboxbind nomeDoObjeto="classecontrole.objetoAtual.atributoEntidade"></bandboxbind>
```

### Propriedades

| Nome    | Descrição | Valores |
| ------- | --------- | ------- |
| labelValorList | Define quais atributos do objeto serão exibidos no componente ao ser expandido. | Por padrão o `toString()` do objeto será exibido. [Exemplos](#). |
| atributoQueSeraVisualizado| Define qual atributo do objeto será exibido na caixa de texto depois de selecionado. | Por padrão o `toString()` do objeto será exibido. [Exemplos](#). |
| upperCase | Define se os valores serão exibidos em caixa alta.  | Recebe um **boolean**.  Defina `true` para forçar caixa alta. Padrão `?` |
| abrirPopUp | Define o popup a ser aberto ao clicar no ícone | Recebe uma "String" com o nome |

#### Exemplos

```xml
<bandboxbind
		nomeDoObjeto="classecontrole.objetoAtual.tarefa"
		labelValorList="Id:id; Tarefa:descricao;">
</bandboxbind>
```

