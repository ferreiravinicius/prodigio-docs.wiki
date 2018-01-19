1. Componentes
	- [TextBoxBind](#componente-textboxbind)
	- [DateBoxBind](#componente-dateboxbind)
	- [CpfBoxBind](#componente-cpfdateboxbind)
	- [MoneyBoxBind](#componente-moneyboxbind)
	- [TelefoneBoxBind](#componente-telefoneboxbind)

### Componente TextBoxBind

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


### Componente DateBoxBind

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
  
### Componente CpfBoxBind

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

### Componente MoneyBoxBind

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

### Componente TelefoneBoxBind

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
  
  