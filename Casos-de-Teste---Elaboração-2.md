## UC017 - Realizar backup do banco de dados
#### TC017-01
Dado que o corretor de seguros está autenticado no sistema  
Quando o corretor clica na aba "Segurança"  
E clica no botão "Realizar backup"  
Então o corretor deve receber um email com o backup dos dados.  

#### TC017-01
Dado que o corretor de seguros está autenticado no sistema  
Quando o corretor clica na aba "Segurança"  
E clica no botão "Realizar backup"  
E ocorre uma falha  
Então a mensagem de erro "Ops, falha ao realizar backup" é mostrada  

## UC018 - Restaurar backup do banco de dados
#### TC018-01
Dado que o corretor de seguros está autenticado no sistema  
Quando o corretor clica na aba "Segurança"  
E faz upload de um arquivo valido  
E clica no botão "Restaurar backup"  
Então o backup dos dados é restaurado  
E o sistema apresenta os dados do último backup  

#### TC018-02
Dado que o corretor de seguros está autenticado no sistema  
Quando o corretor clica na aba "Segurança"  
E faz upload de um arquivo invalido  
E clica no botão "Restaurar backup"  
Então o backup dos dados não é restaurado  
E o sistema apresenta os mesmo dados anteriores  

## UC013 - Enviar email sobre aviso de vencimentos
#### TC013-01
Dado que existem segurados com a CNH vencendo em 10 dias  
Quando são 00:00  
Então o segurado recebe um email informando que sua CNH vence em 10 dias.  

#### TC013-02
Dado que existem segurados com o seguro vencendo em 10 dias  
Quando são 00:00  
Então o segurado recebe um email informando que seu seguro vence em 10 dias.  

#### TC013-03
Dado que nenhum segurado está com a CNH vencendo em 10 dias  
Quando são 00:00  
Então nenhum email é enviado pelo sistema  

#### TC013-04
Dado que nenhum segurado possui seguro vencendo em 10 dias  
Quando são 00:00  
Então nenhum email é enviado pelo sistema  

## UC007 - Visualizar seguros de um segurado

#### TC007-01
Dado que segurado X possui seguros  
Quando o segurado X está na página de Seguros  
Então uma lista com todos os seus seguros ativos é mostrada  
E ao clicar em um seguros os dados são visualizados  

#### TC007-02
Dado que segurado X possui não seguros ativos  
Quando o segurado X está na página de Seguros  
Então uma lista vazia é mostrada  
