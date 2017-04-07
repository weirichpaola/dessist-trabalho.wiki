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

### Cenários
Dado que o segurado X já está cadastrado no sistema  
Quando o corretor pesquisa pelo CPF do segurado X  
Então uma lista com o segurado X presente deve ser mostrada  

Dado que existem 2 segurados com o mesmo nome  
Quando o corretor pesquisa pelo nome do segurado  
Então uma lista contentdo os 2 segurados deve ser exibida  


