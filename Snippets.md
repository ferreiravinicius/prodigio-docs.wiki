## Bandboxbind Aninhado com Dependência

No exemplo a seguir criaremos três `bandboxbind` aninhados com dependência.  
Num caso de uso de cadastro de endereço para funcionários, teremos uma *entidade* nomeada `FuncionarioEnderecoVO` que irá servir de envolcro para os dados relacionados ao logradouro da pessoa.  
A listagem de cidades vai depender do estado selecionado e, que consequentemente, depende do país selecionado.

### Entidades

Criando os atributos nas entidades envolvidas.

<sup>**FuncionarioEnderecoVO.class**</sup>
```java
@Entity
public class FuncionarioEnderecoVO extends TutorialBaseVO {
	
	private String rua;
	private String numero;
	private String bairro;
	private CidadeVO cidade;
	private FuncionarioVO funcionario;
	
	@OneToOne(fetch=FetchType.EAGER)
	public FuncionarioVO getFuncionario() {
		return funcionario;
	}

	public void setFuncionario(FuncionarioVO funcionario) {
		this.funcionario = funcionario;
	}

	//Demais atributos, getters e setters omitidos para brevidade do exemplo
}
```

<sup>**FuncionarioVO.class**</sup>
```java
@Entity
public class FuncionarioVO extends TutorialBaseVO {

	private String nome;
	private FuncionarioEnderecoVO endereco;
	
	@OneToOne(mappedBy="funcionario", cascade=CascadeType.ALL, fetch=FetchType.EAGER, orphanRemoval=true)
	public FuncionarioEnderecoVO getEndereco() {
		return endereco;
	}

	public void setEndereco(FuncionarioEnderecoVO endereco) {
		this.endereco = endereco;
	}
	
	//Demais atributos, getters e setters omitidos para brevidade do exemplo
}
```

<sup>**PaisVO.class**</sup>
```java
@Entity
@Lookup
public class PaisVO extends TutorialBaseVO {

	private static final long serialVersionUID = -6691964077120534991L;

	private String nome;
	private String abreviacao;
	private Set<EstadoVO> estados = new LinkedHashSet<EstadoVO>(); 

	@OneToMany(mappedBy="pais", cascade=CascadeType.ALL, fetch = FetchType.EAGER)
	public Set<EstadoVO> getEstados() {
		return estados;
	}

	public void setEstados(Set<EstadoVO> estados) {
		this.estados = estados;
	}

	//Demais atributos, getters e setters omitidos para brevidade do exemplo
}
```
<sup>**EstadoVO.class**</sup>
```java
@Entity
@Lookup
public class EstadoVO extends TutorialBaseVO {

	private String nome;
	private String abreviacao;
	private PaisVO pais;
	private Set<CidadeVO> cidades = new LinkedHashSet<CidadeVO>();

	@OneToMany(mappedBy="estado", cascade=CascadeType.ALL, fetch = FetchType.EAGER)
	@OrderBy("nome")
	public Set<CidadeVO> getCidades() {
		return cidades;
	}

	public void setCidades(Set<CidadeVO> cidades) {
		this.cidades = cidades;
	}

	@ManyToOne(fetch=FetchType.EAGER)
	public PaisVO getPais() {
		return pais;
	}

	public void setPais(PaisVO pais) {
		this.pais = pais;
	}
	
	//Demais atributos, getters e setters omitidos para brevidade do exemplo
}
```

<sup>**CidadeVO.class**</sup>
```java
@Entity
@Lookup
public class CidadeVO extends TutorialBaseVO {

	private static final long serialVersionUID = 5137715580432889802L;

	private String nome;
	private String abreviacao;
	private EstadoVO estado;

	@ManyToOne(fetch = FetchType.EAGER)
	public EstadoVO getEstado() {
		return estado;
	}

	public void setEstado(EstadoVO estado) {
		this.estado = estado;
	}

	//Demais atributos, getters e setters omitidos para brevidade do exemplo
}
```
--- 

### Controller

No *Controller* iremos criar os objetos e métodos que nos auxiliarão no preenchimento dos componentes.  
Criando os métodos responsáveis por filtrar os resultados no nosso `banboxbind` na classe *controller*.

<sup>**FuncionarioCtr.class**</sup>
```java
public List<EstadoVO> filtrarEstado(Bandboxbind box) {

	List<EstadoVO> retorno = new ArrayList<EstadoVO>();

	Bandboxbind componenteDependido = (Bandboxbind) ProHelperView
			.recuperaBandboxParaAninhar(getWindowAtual(),
					box.getDependeDoComponente());
	PaisVO pais = (PaisVO) componenteDependido.getObject();

	if (pais != null)
		retorno.addAll(pais.getEstados());

	return retorno;
}


public List<CidadeVO> filtrarCidade(Bandboxbind box) {

	List<CidadeVO> retorno = new ArrayList<CidadeVO>();

	Bandboxbind componenteDependido = (Bandboxbind) ProHelperView
			.recuperaBandboxParaAninhar(getWindowAtual(),
					box.getDependeDoComponente());
	EstadoVO estado = (EstadoVO) componenteDependido.getObject();

	if (estado != null)
		retorno.addAll(estado.getCidades());

	return retorno;
}
	
//Demais métodos omitidos para brevidade
```

Em seguida, sobrescrevemos o método `antesAtualizaObjetoAtual` para que, quando selecinarmos algum objeto já persistido para visualização,  os campos auxiliares correspondentes ao **país** e **estado** sejam preenchidos com os dados existentes.  

*Importante!*
> Este passo é necessário uma vez que `PaisVO` e `EstadoVO` são entidades relacionadas à `CidadeVO`, ou seja, elas não são persistidas diretamente na entidade `FuncionarioEnderecoVO` e, sendo assim, não podem ser acessadas da mesma forma que acessamos `CidadeVO`.  
> Como utilizamos um objeto auxiliar do tipo `EstadoVO`, criado no **controller** para a exibição dos dados, devemos preencher ele com o dado retornado do banco que esta relacionado à `CidadeVO` já persistido. 


<sup>**FuncionarioCtr.class**</sup>
```java
@Override
protected void antesAtualizaObjetoAtual(Object objetoAtual) {
	super.antesAtualizaObjetoAtual(objetoAtual);
	
	EstadoVO estado = getObjetoAtual().getEndereco().getCidade().getEstado();
	setEstado(estado);
}
```

Sobrescrevemos o método `configuraValoresPadroesParaObjeto` para criar a relação entre as entidades `FuncionarioVO` e `FuncionarioEnderecoVO`.
Como existe a relação bidirecional *um-para-um* 

```java
@Override
protected void configuraValoresPadroesParaObjeto() {
	super.configuraValoresPadroesParaObjeto();
	FuncionarioEnderecoVO endereco = getObjetoAtual().getEndereco();

	if (endereco == null) {
		endereco = new FuncionarioEnderecoVO();
		endereco.setFuncionario(getObjetoAtual());
		getObjetoAtual().setEndereco(endereco);
	} else {
		endereco.setFuncionario(getObjetoAtual());
		getObjetoAtual().setEndereco(endereco);
	}
} 
```

---

### View 

Criamos os componentes com seus respectivos `identificadores`, setamos as dependências necessárias com o `dependeDoComponente` e no `metodoFiltro` definimos os métodos do *controller* que irão filtrar a listagem de resultados no respectivo componente.


<sup>**Funcionario.zul**</sup>
```xml
<label value="Pais" />
<bandboxbind
	nomeDoObjeto="classecontrole.estado.pais"
	labelValorList="Nome:nome; UF:abreviacao"
	atributoQueSeraVisualizado="nome" identificador="pais">
</bandboxbind>

<label value="Estado" />
<bandboxbind
	nomeDoObjeto="classecontrole.estado"
	labelValorList="Nome:nome; UF:abreviacao"
	atributoQueSeraVisualizado="nome" identificador="estado"
	dependeDoComponente="pais" metodoFiltro="filtrarEstado">
</bandboxbind>

<label value="Cidade" />
<bandboxbind nomeDoObjeto="classecontrole.objetoAtual.endereco.cidade"
	labelValorList="Nome:nome; UF:abreviacao"
	atributoQueSeraVisualizado="nome" dependeDoComponente="estado"
	metodoFiltro="filtrarCidade">
</bandboxbind>
	
<!-- Demais componentes ocultados para brevidade -->
```
