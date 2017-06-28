# Casos de Uso

### UC01-1: Criar segurado - [RF001](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf001---criar-cliente-entregue)
Como um corretor de seguros  
Eu desejo ter a possiblidade de adicionar um novo usuário não existete no sistema  

#### Cenários
Dado que o segurado X não está registrado no sistema    
Quando o corretor de seguros clica em "Criar segurado"
E preenche os dados do segurado corretamente
Então o corretor receber uma mensagem de sucesso    

Dado que o segurado X já está cadastrado no sistema    
Quando o corretor de seguros clica em "Criar segurado"  
E preenche os dados do segurado repetindo o CPF de algum já cadastrado
Então o corretor deve ver a mensagem de erro "Segurado já cadastrado".  

***

### UC02-1: Visualizar segurado - [RF002](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf002---visualizar-cliente-entregue)
Como corretor de seguros  
Eu desejo ter a possibilidade de visualizar os dados de um segurado cadastrado  

#### Cenários
Dado que o segurado X já está registrado  
Quando o corretor seleciona o segurado X e clica em "Visualizar" 
Então os dados do segurado X devem ser mostrados ao corretor  

***

### UC03-1: Buscar Segurados - [RF003](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf003---buscar-cliente)
Como corretor de seguros  
Eu desejo ter a possibilidade de buscar os segurados registrados por CPF, RG, nome e sobrenome  

#### Cenários
Dado que o segurado X já está cadastrado no sistema  
Quando o corretor pesquisa pelo CPF do segurado X  
Então uma lista com o segurado X presente deve ser mostrada  

Dado que existem 2 segurados com o mesmo nome  
Quando o corretor pesquisa pelo nome do segurado  
Então uma lista contento os 2 segurados deve ser exibida  

***

### UC04-1: Remover segurado - [RF004](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf004---remover-cliente)
Como um corretor  
Eu desejo ter a possibilidade de deletar um segurado após buscar por ele

#### Cenários
Dado que o segurado X já está cadastrado no sistema  
E o corretor está visualizando os dados do segurado  X
Quando o corretor clica no botão deletar  
Então o segurado X não pode mais ser encontrado em pesquisas  
E o segurado X pode ser encontrado na área de ex-segurados

***

### UC05-1: Atualizar segurado - [RF005](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf005---atualizar-cliente)
Como um corretor de seguros
Eu desejo ter a possibilidade de editar os dados cadastrais de um segurado

#### Cenários
Dado que o segurado X já está cadastrado no sistema
E o corretor está na lista de segurados
Quando o corretor clica em "Editar"
Então é possível editar os dados cadastrais do cliente

***

### UC06-1: Criar seguro - [RF006](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf006---criar-seguro-entregue)
Como um corretor de seguros  
Eu desejo cadastrar um seguro para um segurado toda vez que um novo seguro foi efetivado.

#### Cenários
Dado que o segurado X já está cadastrado  
Quando o corretor cria um novo seguro Y  
E seleciona o segurado X  
Então o sistema mostra uma mensagem de sucesso  
E o seguro Y deve estar associado ao segurado X

Quando o corretor cria um novo seguro Y  
E nãos seleciona um segurado  
Então um mensagem de erro infamando que um segurado deve ser associado é mostrada

***

*** 
### UC07: Visualizar seguros de um segurado - [RF007](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf006---criar-seguro-entregue)
Como um corretor de seguros  
Eu desejo visualizar a lista de seguros de um segurado e os dados referentes ao seguro

#### Cenários
Dado que o segurado X já está cadastrado  
E com seguros contratados  
Quando o corretor visualiza a lista de seguros  
Então uma lista com todos os seguros  
E ao clicar em um seguro os dados serão visualizados

***

### UC07-1: Visualizar seguros de um segurado - [RF007](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf006---criar-seguro-entregue)
Como um segurado  
Eu dejeso visualizar a lista de seguros ativos e os dados referentes ao seguro

#### Cenários
Dado que segurado X possui seguros  
Quando o seguros acessa sua lista de seguros  
Então uma lista com todos os seus seguros ativos é mostrada  
E ao clicar em um seguros os dados são visualizados  

***

### UC07-2: Buscar seguros - [RF007](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf006---criar-seguro-entregue)
Como um corretor de seguros  
Eu desejo buscar os seguros de um segurado por status, código, data de efetivação e data de vencimento  

#### Cenários
Dado que o segurado X já está cadastrado  
E possui seguros contratados  
Quando o corretor filtra os seguros ativos  
Então uma lista com somente os seguros ativos é visualizada  

***

### UC08-1: Remover seguros de um segurado - [RF008](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf008---desativar-seguro)
Como corretor de seguros  
Eu desejo deletar o seguro de segurado caso ele tenha sido adicionado por engano

#### Cenários
Dado que o segurado X possui um seguro adicionado incorretamente  
Quando o corretor clica em deletar seguro  
Então o seguro não pode mais ser visualizado no sistema  

***

### UC09-1: Atualizar seguro - [RF009](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf009---atualizar-seguros)
Como corretor de seguros  
Eu desejo atualizar o seguro de um segurado

#### Cenários
Dado que o segurado X possui um seguro  
E o corretor está visualizando os dados do seguro  
Quando o corretor clica em editar  
Então é possivel editar os dados do seguro

***

### UC10-1 Alerta de vecimento - [RF010]
Como corretor de seguros
Eu desejo que o sistema me avise quando um seguro ou CNH estiver vencendo

#### Cenários
Dado que existe um seguro com data de vencimento dentro de 10 dias  
Então eu recebo um email diário informando os segurados com seguro com vencendo em 10 dias
  
Dado que existem um segurado cuja CNH vence dentro de 10 dias  
Então eu recebo um email diário informando os segurados com CNH vencendo em 10 dias

Dodo que não existe nenhum seguro vencendo dentro de 10 dias  
Então não deve receber nenhum email informando vencimentos

***

### UC11: Realizar login - [RF011](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf011---autentica%C3%A7%C3%A3o-do-corretor-entregue)
Como um corretor de seguros  
Eu desejo que o sistema apresente as funcionalidades de corretor quando eu informar meu login e senha

#### Cenários
Dado que o corretor possui login no sistema  
Quando o corretor informa o login e a senha e clicar "Entrar"
Então ele é redirecionado para a área do corretor  

Dado que o corretor não possui login no sistema  
Quando ele informa login ou senha inválidos e clicar "Entrar"
Então uma mensagem de erro é informada  

***

### UC12-1: Realizar login - [RF012](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf012---autentica%C3%A7%C3%A3o-do-segurado-entregue)
Como um segurado  
Eu desejo que o sistema apresente as funcionalidade de segurado quando eu informar meu login e senha

#### Cenários
Dado que o segurado possui login no sistema  
Quando o segurado informa o login e senha  e clicar "Entrar"
Então o ele é redirecionado para a área do segurado  

Dado que o um usuário possui login no sistema  
Quando ele informa o login ou a senha incorreta e clicar "Entrar"
Então uma mensagem de erro é informada  

***

### UC13-1: Pedido de Cotação - [RF013](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf013---envio-de-cota%C3%A7%C3%A3o)
Como segurado ou possível cliente  
Eu desejo enviar um email de solicitando uma cotação através do site/sistema sem estar autenticado

#### Cenários
Quando eu envio uma pedido de cotação pelo site  
Então o corretor recebe esta mensagem 

*** 
### UC14-1: Analise de cotação - [RF014])
Como um corretor de seguros  
Eu desejo visualizar as cotações enviadas pelos meus segurados

#### Cenários
Dado que recebi uma coação no sistema
Quando eu visualizar os dados
Então o segurado saberá que a cotação já está em análise

Dado que recebi uma coação no sistema
Quando eu informar as propostas de seguro
Então o segurado poderá optar entre uma delas no sistema

***

### UC15-1: Visualizar meus seguros - [RF015]
Como um segurado  
Eu desejo visualizar todos o seguros contratados com a corretora

#### Cenários
Dado que o segurado X já está cadastrado  
E com seguros contratados  
Quando o segurado visualiza a lista de seguros  
Então uma lista com todos os seus seguros  

*** 

### UC16-1: Enviar email de contato pelo site - [RF016](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf013---envio-de-cota%C3%A7%C3%A3o)
Como segurado ou possível cliente  
Eu desejo enviar um email de contato para o corretor de seguros através do site/sistema sem estar autenticado

#### Cenários
Quando eu envio uma mensagem de contato pelo site  
Então o corretor recebe esta mensagem  

***

### UC17-1: Enviar email sobre aviso de vencimentos - [RF017](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf017---email-de-automatico)
Como corretor de seguros
Eu desejo que todo o dia seja enviado um email para os clientes os quais o seguro ou a CNH vence em 10 dias

#### Cenários
Dado que o segurado X possui um seguro prestes a vencer
Quando faltam 10 dias para o seguro vencer
Então o cliente recebe um email informando sobre o vencimento

***

### UC17-2: Verificar vencimento da CNH - [RF017](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf017---email-de-automatico)
Como corretor de seguros  
Eu desejo ser informando por meio de alertas no sistema que há cliente com CNH para vencer  
E também desejo ter acesso a uma lista de segurado com CNH para vencer em 10 dias  

#### Cenários
Dado que há pelo menos um segurado com CNH para vencer em 10 dias  
Quando eu entro no sistema  
Então devo visualizar um alerta avisando que há clientes com CNH para vencer em breve


### UC17-3: Verificar vencimento de seguros - [RF017](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf017---email-de-automatico)
Como corretor de seguros  
Eu desejo ser informando por meio de alertas no sistema que há cliente seguro para vencer em 10

#### Cenários
Dado que há pelo menos um segurado com seguro vencendo em 10 dias  
Quando eu entro no sistema  
Então devo visualizar um alerta avisando que há clientes com seguros vencendo em breve

***

### UC18-1: Chat para contato - [RF018]
Como segurado
Eu desejo ter a possibilidade de entrar em contato através de um chat online

#### Cenários
Dado que sou um possível segurado não cadastrado
Quando eu acesso a página inicial
Então devo ver no canto inferior direito um chat para conato
E quando clico nele, posso me comunicar rapidamente com a corretora

Dado que sou um segurado cadastrado
Quando eu acesso a página inicial
Então devo ver no canto inferior direito um chat para conato
E quando clico nele, posso me comunicar rapidamente com a corretora

***


### UC19-1: Realizar backup do banco de dados - [RF019](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf019---backup-e-restaura%C3%A7%C3%A3o-do-banco-de-dados)
Como corretor de seguros  
Eu desejo ter a possibilidade de realizar backup dos dados do sistema  

#### Cenários
Dado que o corretor de seguros está autenticado no sistema  
Quando o corretor clica na aba "Segurança"  
E clica no botão "Realizar backup"  
Então um backup do banco de dados é criado, persistido e enviado por email ao corretor

***

### UC19-2: Restaurar backup do banco de dados - [RF019](Especifica%C3%A7%C3%A3o-dos-Requisitos-do-Sistema---Elabora%C3%A7%C3%A3o-2#rf019---backup-e-restaura%C3%A7%C3%A3o-do-banco-de-dados)
Como corretor de seguros  
Eu desejo ter a possibilidade de restaurar o backup dos dados do sistema caso necessário  

#### Cenários
Dado que o corretor de seguros está autenticado no sistema  
Quando o corretor clica na aba "Segurança"  
E clica no botão "Restaurar backup"  
E realiza upload do arquivo de backup    
Então o  backup dos dados é restaurado  
E o sistema apresenta os dados do último backup  

