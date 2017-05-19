**UC01 - Criar Segurado**



**TC01**

Cadastrar Segurado Inexistente	

O cadastro deve ser concluído com sUCesso


**TC02**

Cadastro de Usuário Inexiste com dados incorretos	

O sistema deve apresentar erro para o dado incorreto


**TC03**	

Cadastro de Usuário já existente pelo CPF	

O sistema deve exibir mensagem avisando que o segurado já está cadastrado
		
		


**UC02 - Visualizar Segurado**		



**TC01**	

Visualizar um segurado cadastrado	

O sistema deve mostrar os dados do segurado selecionado

		
		

**UC03 - Consultar Segurado**		



**TC01**	

Consultar segurado por nome/sobrenome existente com apenas um segurado	

Exibir o segurado correspondente

**TC02**	

Consultar segurado por nome/sobrenome existente mais de um segurado	

Exibir a lista correspondente


**TC03**	

Consultar segurado por nome/sobrenome inexistente	

Sistema não retorna resultados


**TC04**	

Consultar segurado por CPF existente	

Exibir o segurado correspondente ao CPF


**TC05**	

Consultar segurado por CPF inexistente	

Sistema não retorna resultados


**TC06**	

Consultar segurado por CPF inválido	

Sistema alerta que o CPF digitado não é válido
		


**UC04 - Remover Segurado**		



**TC01**	

Remover um segurado	

O segurado não deve mais ser encontrado nas telas de buscas


**TC02**	

Remover um segurado	

O segurado deve constar na tela de ex-segurados e deve ser possível ver seus seguros antigos

		
		
**UC05 - Atualizar Segurado**		



**TC01**	

Atualizar um segurado	

Verificar se o dado atualizado foi finalizado com sUCesso

**TC02**	

Atualizar um segurado com dados inválidos	

Verificar a mensagem de erro e confirmar que o dado não foi atualizado

**TC03**	

Atualizar o CPF de um segurado para outro CPF existente	

O sistema deve avisar de que o CPF já está em uso por outro segurado
		
		
		
**UC06 - Adicionar Seguros ao Segurado**		



**TC01**	

Adicionar um seguro ao segurado	

Adicionar um seguro, recebendo a mensagem de sUCesso

**TC02**	

Adicionar um seguro ao segurado, com erro	

O sistema avisa quando um ou mais campos do seguro com erro

**TC03**	

Adicionar um seguro duplicado	

O sistema deve alertar que o seguro já está cadastrado para o segurado
		
	
	
**UC07 - Visualizar Seguros do Segurado**	



**TC01**

Selecionar um segurado com um seguro cadastrado	

O sistema deve mostrar somente um seguro

**TC02**

Selecionar um segurado com mais de um seguro cadastrado	

O sistema deve mostrar todos os seguros do segurado selecionado

**TC03**

Selecionar um segurado sem seguros cadastrados	

O sistema não deve mostrar nenhum seguro para o segurado
		
		

**UC08 - Consultar Seguros**		

**TC01**

Consultar por status onde existam seguros	

Listar todos os seguros no status selecionado

**TC02**

Consultar por status onde não existam seguros	

Nenhum seguro deverá ser listado

**TC03**

Consultar por código existente

Listar o seguro em questão


**TC04**

Consultar por código inexistente	

Nenhum seguro deverá ser listado


**TC05**

Consultar por data de efetivação existente	

Listar todos os seguros na data selecionada

**TC06**

Consultar por data de efetivação inexistente	

Nenhum seguro deverá ser listado

**TC07**	

Consultar por data de vencimento existente	

Listar todos os seguros na data selecionada

**TC08**	

Consultar por data de vencimento inexistente	

Nenhum seguro deverá ser listado

**UC09 Autenticar Segurado e Corretor**

**TC01**

Acessar com senha incorreta

Acessar com login incorreto

Acessar com login e senha incorretos

O usuário receberá mensagens de erro adequadas e não poderá acessar o sistema

**TC02**

Acessar com login e senha corretos

O usuário é redirecionado a sua página principal com sucesso.