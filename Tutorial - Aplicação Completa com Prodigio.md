Implementando a listagem no endereço

**Funcionario.zul**
```xml
<vbox>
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
</vbox>
```