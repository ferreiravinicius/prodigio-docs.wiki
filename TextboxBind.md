1. [TextboxBind](#componente-textboxbind)
    - [DateboxBind](#componente-dateboxbind)
    - [CpfboxBind](#componente-cpfboxbind)
    - [CepboxBind](#componente-cepboxbind)
    - [MoneyboxBind](#componente-moneyboxbind)
    - [TelefoneboxBind](#componente-telefoneboxbind)

## Componente TextBoxBind

![Textboxbind](./imagens/componentes/textboxbind.png)

Este componente é uma *caixa de texto* utilizada para a manipulação de texto pelo usuário. Possuí *bind* com a propriedade da classe entidade que for setada no atributo `nomeDoObjeto`.

## Sumário 

#### Atributos XML

| Nome	    | Tipo      | Descrição     |
| :-------  | :-------: | :------------ | 
| nomeDoObjeto | String | Especifica o objeto, do tipo [`String`](https://docs.oracle.com/javase/8/docs/api/java/lang/String.html "java.lang.String"), que será vinculado ao componente. Normalmente uma propriedade da classe entidade acessado pela expressão `classecontrole.objetoAtual.propriedade`.  |
| id | String  | Define um identificador único na *Zul* e funciona como alias para `nomeDoObjeto`, especificando apenas o nome da propriedade da classe entidade que será vinculada ao componente. **Não sobrescreve** o `nomeDoObjeto` se o mesmo tiver sido setado explicitamente. |
| multiplo | Boolean  | Especifica se o componente irá possuir seleção múltipla. Padrão `false`. |