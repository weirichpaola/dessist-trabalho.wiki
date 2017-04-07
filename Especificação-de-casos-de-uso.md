# Casos de Uso

### UC01: Criar segurado
Como um corretor de seguros  
Eu desejo ter a possiblidade de adicionar um novo usuário não existete no sistema  

#### Cenários
Dado que o segurado X não está registrado no sistema    
Quando o corretor de seguros adiciona o segurado X    
Então o corretor receber uma menssagem de sucesso    

Dado que o segurado X já está cadastrado no sistema    
Quando o corretor tenta adicionar o segurado X  
Então o corretor deve ver a menssagem de erro "Segurado já cadastrado".  

***

### UC02: Visualizar segurado
Como corretor de seguros  
Eu desejo ter a possibilidade de visualizar os dados de um segurado cadastrado  

#### Cenários
Dado que o segurado X já está registrado  
Quando o corretor seleciona o segurado X  
Então os dados do segurado X devem ser mostrados ao corretor  

***

### UC03: Buscar Segurados
Como corretor de seguros  
Eu desejo ter a possibilidade de buscar os segurados registardos por CPF, RG, nome e sobrenome  

#### Cenários
Dado que o segurado X já está cadastrado no sistema  
Quando o corretor pesquisa pelo CPF do segurado X  
Então uma lista com o segurado X presente deve ser mostrada  

Dado que existem 2 segurados com o mesmo nome  
Quando o corretor pesquisa pelo nome do segurado  
Então uma lista contentdo os 2 segurados deve ser exibida  

***

### UC04: Remover segurado
Como um corretor  
Eu desejo ter a possibilidade de deletar um segurado após buscar por ele

#### Cenários
Dado que o segurado X já está cadastrado no sistema  
E o corretor está visualizando os dados do segurado  X
Quando o corretor clica no botão deletar  
Então o segurado X não pode mais ser encontrado em pesquisas  
E o segurado X pode ser econtrado na área de ex-segurados

***

### UC05: Atualizar segurado
Como um corretor de seguros
Eu desejo ter a possibilidar de editar os dados cadastrais de um segurado

#### Cenários
Dado que o segurado X já está cadastrado no sistema
E o corretor está visualizando os dados do segurado X
Quando o corretor clica em editar
Então é possível editar os dados cadastrais do cliente

***

### UC06: Adicionar seguros a um segurado
Como um corretor de seguros  
Eu desejo cadastrar um seguro para um segurado toda vez que um novo seguro foi efetivado.

#### Cenários
Dado que o segurado X já está cadastrado  
Quando o corretor cria um novo seguro Y  
E seleciona o segurado X  
Então o sistema mostra uma menssagem de sucesso  
E o seguro Y deve estar associado ao segurado X

Quando o corretor cria um novo seguro Y  
E nãos seleciona um segurado  
Então um mensagem de erro infomando que um segurado deve ser associado é mostrada

### UC07: Visualizar seguros de um segurado
Como um corretor de seguros  
Eu desejo visualizar a lista de seguros de um segurado e os dados referentes ao seguro

Como um segurado  
Eu dejeso visualizar a lista de seguros ativos e os dados referentes ao seguro

#### Cenários
Dado que o segurado X já está cadatrado  
E com seguros contratados  
Quando o corretor visualiza a lista de seguros  
Então uma lista com todos os seguros  
E ao clicar em um seguro os dados serão visualizados  

Dado que segurado X possui seguros  
Quando o seguros acessa sua lista de seguros  
Então uma lista com todos os seus seguros ativos é mostrada  
E ao clicar em um seguros os dados são visualizados  

***

### UC08: Buscar seguros
Como um corretor de seguros  
Eu desejo buscar os seguros de um segurado por status, código, data de efetivação e data de vencimento  

#### Cenários
Dado que o segurado X já está cadastrado  
E possui seguros contratados  
Quando o corretor filtra os seguros ativos  
Então uma lista com somente os seguros ativos é visializada  

***

### UC09: Remover seguros de um segurado
Como corretor de seguros  
Eu desejo deletar o seguro de segurado caso ele tenha sido adicionado por engano

#### Cenários
Dado que o segurado X posssui um seguro adicionado incorretamente  
Quando o corretor clica em deletar seguro  
Então o seguro não pode mais ser visualizado no sistema  

***

### UC10: Atualizar seguro
Como corretor de seguros  
Eu desejo atualizar o seguro de um segurado

#### Cenários
Dado que o segurado X possui um seguro  
E o corretor está visualizando os dados do seguro  
Quando o corretor clica em editar  
Então é possivel editar os dados do seguro

***

### UC11: Realizar login
Como um corretor de seguros  
Eu desejo que o sistema apresente as funcionalidades de corretor quando eu informar meu login e senha

Como um segurado  
Eu desejo que o sistema apresente as funcionalidade de segrado quando eu informar meu login e senha

#### Cenários
Dado que o corretor possui login no sistema  
Quando o corretor informa o login e a senha  
Então ele é redirecionado para a área do corretor  

Dado que o segurado possui login no sistema  
Quando o segurado informa o login e senha  
Então o ele é redirecionado para a área do segurado  

Dado que o corretor não possui login no sistema  
Quanod ele informa login ou senha invalidos  
Então uma mensagem de erro é informada  

Dado que o um usuário possui login no sitema  
Quando ele informa o login ou a senha incorrta  
Então uma mensagem de erro é informada  

***

### UC12: Enviar email de contato pelo site
Como segurado ou possível cliente  
Eu desejo enviar um email de contato para o corretor de seguros através do site/sistema sem estar autenticado

#### Cenários
Quando eu envio uma mensagem de contato pelo site  
Então o corretor recebe esta mensagem  
