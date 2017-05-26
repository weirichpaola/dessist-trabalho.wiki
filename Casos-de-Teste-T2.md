**UC01 (RF001) - Criar Segurado**

**TC01**

Dado que o segurado X não está registrado no sistema    
Quando o corretor de seguros clica em "Criar segurado"
E preenche os dados do segurado corretamente
Então o corretor receber uma mensagem de sucesso

**TC02**

Dado que o segurado X já está cadastrado no sistema    
Quando o corretor de seguros clica em "Criar segurado"  
E preenche os dados do segurado repetindo o CPF de algum já cadastrado
Então o corretor deve ver a mensagem de erro "Segurado já cadastrado".  

**UC02 (RF002) - Visualizar Segurado**	

**TC01**	

Dado que o segurado X já está registrado  
Quando o corretor seleciona o segurado X e clica em "Editar" 
Então os dados do segurado X devem ser mostrados ao corretor 

**UC06 (RF006) - Criar Seguro**

**TC01**

Dado que o segurado X já está cadastrado no sistema  
Quando o corretor pesquisa pelo CPF do segurado X  
Então uma lista com o segurado X presente deve ser mostrada

**TC002**

Dado que existem 2 segurados com o mesmo nome  
Quando o corretor pesquisa pelo nome do segurado  
Então uma lista contento os 2 segurados deve ser exibida  

**UC011.1 (RF011) - Autenticação corretor**

**TC01**

Dado que o corretor possui login no sistema  
Quando o corretor informa o login e a senha e clicar "Entrar"
Então ele é redirecionado para a área do corretor  

**TC02**

Dado que o corretor não possui login no sistema  
Quando ele informa login ou senha inválidos e clicar "Entrar"
Então uma mensagem de erro é informada  

**UC011.2 (RF012) - Autenticação do segurado**

**TC01**

Dado que o segurado possui login no sistema  
Quando o segurado informa o login e senha  e clicar "Entrar"
Então o ele é redirecionado para a área do segurado

**TC02**

Dado que o um usuário possui login no sistema  
Quando ele informa o login ou a senha incorreta e clicar "Entrar"
Então uma mensagem de erro é informada  