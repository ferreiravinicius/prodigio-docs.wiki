### Componente TextBoxBind

Caixa de texto.

Este componente pode ser utilizado quando é necessário adicionar um campo do tipo **String**.  
Por exemplo, um campo para digitar o "nome" ou "endereço" de um funcionário.

- Atributos
	- `nomeDoObjeto` vincula um objeto ao componente epecificando _classecontrole.objetoAtual.**nomeDoAtributo**_
	- `id` vincula um objeto ao componente especificando o **nome do atributo**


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
