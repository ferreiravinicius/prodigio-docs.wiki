Teste

1. [BandboxBind](#componente-bandboxbind)
    + [Utilização](#utilização)
2. [Sumário](#sumário)
    + [Atributos Principais](#atributos-principais)

## Componente BandboxBind

![BandBoxBind](./imagens/componentes/bandboxbind-enum.png)

![BandBoxBnd](./imagens/componentes/teste.gif)

Este componente é uma caixa de texto especial que incorpora uma janela de popup customizada (conhecida também como *dropdown window*). A janela de popup é aberta automaticamente com o atalho `Alt + ↓` ou ao pressionar o ícone de lupa. Normalmente utilizado para listar objetos.

## Utilização

Existem exemplos detalhados da utilização deste componente nos **tutoriais e snippets**, como [[Bandboxbind Aninhado com Dependência]].

---

O código a seguir exemplifica o uso típico do componente. Em XML na página ZUL:

```xml
<bandboxbind nomeDoObjeto="classecontrole.objetoAtual.minhaPropriedade" />
```

## Sumário

#### Atributos Principais

| Nome	    | Tipo      | Descrição     |
| :-------  | :-------: | :------------ | 
| `nomeDoObjeto` | String | Especifica o objeto que será vinculado ao componente. Normalmente uma propriedade da classe entidade acessado pela expressão`classecontrole.objetoAtual.propriedade`.  |
| `colecaoModelo` | String | Especifica o objeto, do tipo [`Collection`](https://docs.oracle.com/javase/8/docs/api/java/util/Collection.html "java.util.Collection"), que servirá de modelo para preencher o componente com os itens selecionáveis. |
| `multiplo` | Boolean | Especifica se o componente irá possuir seleção múltipla. Padrão `false`. |
| `id` | String  | Define um identificador único na *Zul* e funciona como alias para `nomeDoObjeto`, especificando apenas o nome da propriedade da classe entidade que será vinculada ao componente. **Não sobrescreve** o `nomeDoObjeto` se o mesmo tiver sido setado explicitamente. |
