## UC01 (RF001) - Criar Segurado

#### TC001-01
Dado que o segurado X não está registrado no sistema    
Quando o corretor de seguros clica em "Criar segurado"
E preenche os dados do segurado corretamente
Então o corretor receber uma mensagem de sucesso

#### TC001-02
Dado que o segurado X já está cadastrado no sistema    
Quando o corretor de seguros clica em "Criar segurado"  
E preenche os dados do segurado repetindo o CPF de algum já cadastrado
Então o corretor deve ver a mensagem de erro "Segurado já cadastrado".  


***

## UC02 (RF002) - Visualizar Segurado

#### TC002-01
Dado que o segurado X já está registrado  
Quando o corretor seleciona o segurado X e clica em "Editar" 
Então os dados do segurado X devem ser mostrados ao corretor 

***

## UC03-1 (RF003) -  Buscar Segurados
#### TC003-01
Dado que o segurado "Pedro" já está cadastrado no sistema 
Quando o corretor pesquisa pelo CPF do segurado "Pedro" 
Então uma lista com o segurado "Pedro" presente deve ser mostrada 

Dado que existem 2 segurados com o nome "Pedro" 
Quando o corretor pesquisa pelo nome do segurado 
Então uma lista contento os 2 segurados deve ser exibida 

***

## UC04-1 (RF004) - Remover segurado

#### TC004-01
Dado que o segurado "João" já está cadastrado no sistema 
E o corretor está visualizando os dados do segurado "João" 
Quando o corretor clica no botão "deletar" 
Então o segurado "João" não pode mais ser encontrado em pesquisas 
E o segurado "João" pode ser encontrado na área de ex-segurados 

***

## UC05-1 (RF005) - Atualizar segurado
#### TC005-01
Dado que o segurado "João" já está cadastrado no sistema 
Quando o corretor clica em "Editar" no segurado "João" 
Então é possível editar os dados cadastrais do cliente 

***

## UC06 (RF006) - Criar Seguro

#### TC006-01
Dado que o segurado "Pedro" já está cadastrado no sistema  
Quando o corretor clica na aba "Seguros"
E o corretor cria "Adicionar Seguro"
E o corretor associa o seguro ao segurado "Pedro"
Então ao acessar o perfil do segurado "Pedro" seus seguros devem ser exibidos

#### TC006-02
Dado que não existe um segurado "Baliji" cadastrado  
Quando o corretor clica na aba "Seguros"
E o corretor cria "Adicionar Seguro"
E o corretor associa o seguro ao segurado "Balaji" 
Então a mensagem "Erro ao criar novo seguro" é exibida

***

## UC007 - Visualizar seguros de um segurado

#### TC007-01
Dado que segurado "Pedro" possui seguros    
Quando o segurado "Pedro" está na página de Seguros    
Então uma lista com todos os seus seguros ativos é mostrada  

#### TC007-02
Dado que segurado "Pedro" possui não seguros ativos  
Quando o segurado "Pedro" está na página de Seguros  
Então uma lista vazia com a mensagem "Nenhum seguro disponível" é exibida.  

***

## UC08-1 (RF008) - Remover seguros de um segurado

Dado que o segurado "Pedro" possui um seguro adicionado incorretamente  
Quando o corretor clica em deletar seguro  
Então o seguro de "Pedro" não aparece na lista de seguros  

***

## UC09-1 (RF009) - Atualizar seguro

#### TC009-01
Dado que o segurado "Pedro" possui um seguro
E o corretor está visualizando os seguros do "Pedro"
Quando o corretor clica em "editar"
Então é possivel editar os dados do seguro

***

## UC010 - Enviar email sobre aviso de vencimentos
#### TC010-01
Dado que existem segurados com a CNH vencendo em 10 dias  
Quando são 00:00  
Então o segurado recebe um email informando que sua CNH vence em 10 dias.  

#### TC010-02
Dado que existem segurados com o seguro vencendo em 10 dias  
Quando são 00:00  
Então o segurado recebe um email informando que seu seguro vence em 10 dias.  

#### TC010-03
Dado que nenhum segurado está com a CNH vencendo em 10 dias  
Quando são 00:00  
Então nenhum email é enviado pelo sistema  

#### TC010-04
Dado que nenhum segurado possui seguro vencendo em 10 dias  
Quando são 00:00  
Então nenhum email é enviado pelo sistema  

***

## UC011 (RF011) - Autenticação corretor

#### TC011-01
Dado que o corretor possui login no sistema  
Quando o corretor informa o login e a senha e clicar "Entrar"
Então ele é redirecionado para a área do corretor  

#### TC011-02
Dado que o corretor não possui login no sistema  
Quando ele informa login ou senha inválidos e clicar "Entrar"
Então uma mensagem de erro é informada

***

## UC012 (RF012) - Autenticação do segurado

#### TC012-01
Dado que o segurado possui login no sistema  
Quando o segurado informa o login e senha  e clicar "Entrar"
Então o ele é redirecionado para a área do segurado

#### TC012-02
Dado que o um usuário possui login no sistema  
Quando ele informa o login ou a senha incorreta e clicar "Entrar"
Então uma mensagem de erro é informada  

***

## UC13-1 (RF013) - Pedido de Cotação

## TC013-01
Dado que o futuro segurado "Balaji" está escrevendo uma cotação  
Quando "Balaji" clica em "Enviar"  
Então o corretor pode visualizar a cotação enviada na aba "cotações"  

***

## UC14-1 (RF014-1) - Analise de cotação

Dado que o futuro segurado "Balaji" enviou uma cotação  
Quando o corretor acessar a aba "Cotações"  
E visualiza a cotação enviada por "Balaji"  
Então o estado da cotação será alterado para "em análise"  
E o futuro segurado "Balaji" poderá visualizar o estado da cotação  

Dado que o futuro segurado "Balaji" enviou uma cotação  
Quando o corretor acessar a aba "Cotações"     
E informar as propostas de seguro  
Então "Balaji" poderá escolher qual das cotações ele prefere  

***

## UC15-1 (RF015) - Visualizar meus seguros

#### TC015-01
Dado que o segurado "Pedro" já está cadastrado  
E "Pedro" possui seguros contratados  
Quando "Pedro" realiza o login  
Então "Pedro" pode visualizar seus seguros contratados na aba "Meus seguros"  

***

## UC16-1 (RF016) - Enviar email de contato pelo site

####TC016-1
Dado que um futuro segurado "Pedro" envia uma mensagem de contato pelo site  
Quando "Pedro" clica no botão "Enviar"  
Então o corretor recebe esta mensagem em seu email  

***

## UC17-1 (RF017) - Enviar email sobre aviso de vencimentos

#### TC017.1-01
Dado que o segurado "Pedro" possui um seguro prestes a vencer    
Quando faltam 10 dias para vencer um seguro de "Pedro"  
Então o corretor recebe um email informando sobre o vencimento  

***

## UC17-2 (RF017) - Verificar vencimento da CNH

#### TC017.2-01
Dado que há pelo menos um segurado com CNH para vencer em 10 dias  
Quando o corretor entra no sistema  
Então devo visualizar um alerta "Existem x segurados com CNH vencendo nos próximos 10 dias" é exibida  

#### TC017.2-02
Dado que não há nenhum segurado com CNH para vencer em 10 dias  
Quando o corretor entra no sistema  
Então nenhum banner de alrta deve ser exibido  

***

## UC17-3 (RF017) - Verificar vencimento da CNH

#### TC017.3-01
Dado que há pelo menos um segurado com seguro com vencimento em 10 dias  
Quando o corretor entra no sistema  
Então devo visualizar um alerta "Existem x segurados com seguro vencendo nos próximos 10 dias" é exibida  

#### TC017.3-02
Dado que há pelo menos um segurado com seguro com vencimento em 10 dias  
Quando o corretor entra no sistema  
Então nenhum banner de alrta deve ser exibido  

***

## UC18-1 (RF018) - Chat para contato

Dado que sou "Pedro" um futuro segurado não cadastrado  
Quando eu acesso a página inicial  
Então "Pedro" pode acessar o chat no quanto inferior direito da página  
E quando clico no chat, uma tela de diálogo é exibida e posso me comunicar com a corretora.  

Dado que sou um segurado cadastrado  
Quando eu acesso a página inicial  
Então devo ver no canto inferior direito um chat para conato  
E quando clico nele, posso me comunicar rapidamente com a corretora  

***

## UC019.1 (RF019) - Realizar backup do banco de dados
#### TC019.1-01
Dado que o corretor de seguros está autenticado no sistema  
Quando o corretor clica na aba "Configurações"  
E clica no botão "Efetuar backup"  
Então o corretor deve receber um email com o backup dos dados.  

***

## UC019.2 (RF019) - Restaurar backup do banco de dados
#### TC019.2-01
Dado que o corretor de seguros está autenticado no sistema  
Quando o corretor clica na aba "Segurança"
E clica no botão "Restaurar backup"
E clica no botão "Sim"  
Então o backup dos dados é restaurado  
E o sistema apresenta os dados do último backup  

***

