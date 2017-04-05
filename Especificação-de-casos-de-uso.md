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