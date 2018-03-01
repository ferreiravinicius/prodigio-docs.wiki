1. [DateboxBind](#componente-dateboxBind)
    + [Utilização](#utilização)
3. [Sumário](#sumário)
    + [Atributos Essenciais](#atributos-xml)

## Componente DateboxBind

![Dateboxbind](./imagens/componentes/dateboxbind.png)

Este componente é uma **caixa de edição** que armazena uma data. Após clicar no ícone, um calendário irá surgir para que uma data possa ser selecionada pelo usuário.

## Utilização

O código a seguir exemplifica o uso típico do componente. Em XML na página ZUL:

```xml
<dateboxbind nomeDoObjeto="classecontrole.objetoAtual.minhaPropriedade" />
```

Onde na classe entidade definimos uma propriedade do tipo [`Date`](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html "java.util.Date"):
