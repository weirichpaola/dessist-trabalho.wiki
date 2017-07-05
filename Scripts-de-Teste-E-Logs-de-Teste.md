# Scripts de Teste
| TS011-01 - Autenticação  |                                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Nome do Teste:       |  Autenticação de Corretor                                                                                                                                                    |
| Caso de Uso testado: |RF011                                                                                                                                 |
| Descrição:           | Este teste será realizado manualmente a partir da execução do sistema.  Verifica se o usuário cadastrado entra no sistema e o não cadastrado não acessa. |
| Pré-Condições:       | Esta cadastrado no sistema como corretor.  |                                                                                                          | Pós-Condições:       | Corretor acessa tela principal que é apresentada.  |                                                                                                      |
| Resultado:           |     Passou                 |                                                                                                                                    

__________________________________________________________________________________________________________________________

| TS012-01 - Autenticação  |                                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Nome do Teste:       | Autenticação de Segurado|
| Caso de Uso testado: | RF012  |
| Descrição:           | Este teste será realizado manualmente a partir da execução do sistema.  Verifica se o usuário cadastrado entra no sistema e o não cadastrado não acessa. |
| Pré-Condições:       | Esta cadastrado no sistema como segurado.  |                                                                                                          | Pós-Condições:       | Segurado acessa tela principal que é apresentada.  |                                                                                                      |
| Resultado:           |     Passou                 |                                                                                                                                    

__________________________________________________________________________________________________________________________

| TS001-01 - Criação Segurado|                                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Nome do Teste:       |  Criar Segurado                                                                                                                                                    |
| Caso de Uso testado: | RF001                                                                                                                                |
| Descrição:           | Este teste será realizado manualmente a partir da execução do sistema. Criação de um segurado não existente. Cadastro deve ser concluído com sucesso |
| Pré-Condições:       | Não cadastrado no sistema.  |                                                                                                          | Pós-Condições:       | Possuir conta no sistema e aparecer na lista de segurados de um corretor.  |                                                                                                      |
| Resultado:           | Passou                    |                                                                                                                                    

__________________________________________________________________________________________________________________________
| TS006-1 - Criação Seguro|                                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Nome do Teste:       | Criar Seguro                                                                                                                                                  |
| Caso de Uso testado: | RF006                                                                                                                                 |
| Descrição:           | Este teste será realizado manualmente a partir da execução do sistema. Criação de um seguro pelo corretor associado a um segurado específico.|
| Pré-Condições:       | Corretor deve estar logado no sistema. Segurado não deve estar associado a este mesmo seguro.  |                                                                                                          | Pós-Condições:       | Seguro aparece na lista de seguros de um corretor e é associado a um usuário(segurado).  |                                                                                                      |
| Resultado:           | O seguro não está associado ao segurado no banco de dados                   |                                                                                                                                    

_____________________________________________________

|TS006-02 - Criação Seguro|                                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Nome do Teste:       | Criar Seguro                                                                                                                                                  |
| Caso de Uso testado: | RF006                                                                                                                                 |
| Descrição:           | Este teste será realizado manualmente a partir da execução do sistema. Criação de um seguro pelo corretor associado a um segurado específico.|
| Pré-Condições:       | Corretor deve estar logado no sistema. Segurado não deve estar associado a este mesmo seguro.  |                                                                                                          | Pós-Condições:       | Seguro aparece na lista de seguros de um corretor e é associado a um usuário(segurado).  |                                                                                                      |
| Resultado:           | Passou                    |                                                                                                                                    

| Setup de Teste - TS006-02 - Criação Seguro                      | Resultado Esperado   | P | F |
|------------------------------------------|------------------------------------|---|---|
| Digitar Dados   | Corretor deve selecionar segurado, adicionar do que rata-se o seguro, valor e apólice  | X |   |
| Cadastrar | Corretor deve confirmar o cadastro do seguro| X |   |
__________________________________________________________________________________________________________________________

| TS002-01 - Visualizar Segurado|                                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Nome do Teste:       |  Visualizar Segurado                                                                                                                                                    |
| Caso de Uso testado: | RF002                                                                                                                                |
| Descrição:           | Este teste será realizado manualmente a partir da execução do sistema. Ao tele principal de segurados deve mostrar os seguros cadastrado. Corretor ao clicar em editar deve ver todos os dados so segurado |
| Pré-Condições:       | Existir segurados cadastrados no sistema  |                                                                                                          | Pós-Condições:       | Corretor deve poder visualizar os dados do segurado corretamente  |                                                                                                      |
| Resultado:           | Passou                    |                                                                                                                                    

| Setup de Teste -  TS002-01 - Visualizar Segurado    | Resultado Esperado   | P | F |
|------------------------------------------|------------------------------------|---|---|
| Visualização em tabela   | Corretor deve visualizar os dados principais sos segurados em uma tabela  | X |   |
| Tela de edição | Corretor deve ver todos os dados de um segurado, com os dados corretos | X |   |
_________


|TS006-02 - Criação Seguro|                                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Nome do Teste:       | Criar Seguro                                                                                                                                                  |
| Caso de Uso testado: | RF006                                                                                                                                 |
| Descrição:           | Este teste será realizado manualmente a partir da execução do sistema. Criação de um seguro pelo corretor associado a um segurado específico.|
| Pré-Condições:       | Corretor deve estar logado no sistema. Segurado não deve estar associado a este mesmo seguro.  |                                                                                                          | Pós-Condições:       | Seguro aparece na lista de seguros de um corretor e é associado a um usuário(segurado).  |                                                                                                      |
| Resultado:           | Passou                    |                                                                                                                                    

__________________________________________________________________________________________________________________________

| TS019-01 - Backup do Banco de Dados|                                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Nome do Teste:       |  Realizar backup do banco de dados                                                                                                                                                   |
| Caso de Uso testado: | RF019 - 1                                                                                                                                |
| Descrição:           | Este teste será realizado manualmente a partir da execução do sistema. A tela principal de segurados deve mostrar a aba de configurações. Corretor ao clicar nesta é redirecionado a uma página com botão para efetuar backup do banco de dados|
| Pré-Condições:       | Existir pelo menos um corretor cadastrado|                                                                                                          | Pós-Condições:       | Corretor deve poder visualizar a mensagem de sucesso de backup realizado |                                                                                                      |
| Resultado:           | Passou                    |                                                                                                                                    

| Setup de Teste  -  TS019-01 - Backup do Banco de Dados                         | Resultado Esperado   | P | F |
|------------------------------------------|------------------------------------|---|---|
| Abrir aba de configurações   |Corretor deve visualizar botão de backup e restore| X |   |
| Pressionar "backup" | Corretor deve receber mensagem de atenção para verificar que ele tem certeza da ação e no caso positivo receber mensagem de sucesso e um arquivo com o backup é enviado por email e também é criado na aplicação.| X |   |
______________________________________________________________________________________________________
| TS019-01 - Restauração do Banco de Dados|                                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Nome do Teste:       |  Restaurar backup do banco de dados                                                                                                                                                   |
| Caso de Uso testado: | UC019 - 2                                                                                                                             |
| Descrição:           | Este teste será realizado manualmente a partir da execução do sistema. A tela principal de segurados deve mostrar a aba de configurações. Corretor ao clicar nesta é redirecionado a uma página com botão para efetuar restauração do banco de dados|
| Pré-Condições:       | Existir pelo menos um corretor cadastrado e um backup já deve ter sido executado|                                                                                                          | Pós-Condições:       | Corretor deve poder visualizar a mensagem de sucesso de restauração realizada e banco de dados é restaurado a partir do último backup |                                                                                                      |
| Resultado:           | Passou                    |                                                                                                                                    

| Setup de Teste-  TS019-01 - Restauração do Banco de Dados                       | Resultado Esperado   | P | F |
|------------------------------------------|------------------------------------|---|---|
| Abrir aba de configurações   |Corretor deve visualizar botão de backup e restore| X |   |
| Pressionar "restore" | Corretor deve receber mensagem de atenção para verificar que ele tem certeza da ação que apagará os dados atuais e os substituirá pelo do último backup e no caso positivo receber mensagem de sucesso, alterando o banco de dados.| X |   |
__________________________________________________________

| TS010-01 -  Envio de email sobre aviso de vencimentos|                                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Nome do Teste:       | Enviar email sobre aviso de vencimentos                                                                                                                                                  |
| Caso de Uso testado: | UC010 - 1                                                                                                                              |
| Descrição:           | Este teste será realizado a partir da execução do sistema.|
| Pré-Condições:       | Existir pelo menos um segurado com CNH cadastrada|                                                                                                          | Pós-Condições:       | Segurado poderá visualizar um email informando que sua CNH vence em 10 dias.|                                                                                                      |
| Resultado:           | Falhou             |                                                                                                                                    

____________________________________
| TS010-02 -  Envio de email sobre aviso de vencimentos|                                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Nome do Teste:       | Enviar email sobre aviso de vencimentos                                                                                                                                                  |
| Caso de Uso testado: | RF010                                                                                                                               |
| Descrição:           | Este teste será realizado a partir da execução do sistema.|
| Pré-Condições:       | Existir pelo menos um segurado com CNH cadastrada|                                                                                                          | Pós-Condições:       | Segurado poderá visualizar um email informando que sua CNH vence em 10 dias.|                                                                                                      |
| Resultado:           | Passou                    |                                                                                                                                    


________________________________________________________________________

| TS007-01 - Visualização de seguros de um segurado|                                                                                                                                                          |
|----------------------|--------------------------------------------------------------------------------------------------|
| Nome do Teste:       | Visualizar seguros de um segurado                                                                                                                                                  |
| Caso de Uso testado: | RF007                                                                                                                               |
| Descrição:           | Este teste será realizado a partir da execução do sistema a partir da conta de um corretor.|
| Pré-Condições:       | Existir pelo menos um corretor cadastrado|                                                                                                          | Pós-Condições:       | Corretor poderá visualizar todos seguros de seus segurados.|                                                                                                      |
| Resultado:           | Passou                    |                                                                                                                                    


________________________________________________________

# Logs de Teste

| Setup de Teste  TS011-01 - Autenticação      | Resultado Esperado   | P | F |
|------------------------------------------|------------------------------------|---|---|
| Digitar Usuário   | Usuário na caixa de usuário ao pressionar Tab o campo é trocado para campo de senha. | X |   |
| Digitar Senha e pressionar enter ou clicar no botão "Login" | Página principal do corretor aparece página com segurados.                | X |   |
____________________

| Setup de Teste   - TS012-01 - Autenticação   | Resultado Esperado   | P | F |
|------------------------------------------|------------------------------------|---|---|
| Digitar Usuário   | Usuário na caixa de usuário ao pressionar Tab o campo é trocado para campo de senha. | X |   |
| Digitar Senha e pressionar enter ou clicar no botão "Login" | Página principal do segurado (vazia) aparece página com segurados.                | X |   |
_________________________________

| Setup de Teste    - TS001-01 - Criação Segurado                       | Resultado Esperado   | P | F |
|------------------------------------------|------------------------------------|---|---|
| Digitar Dados   | Corretor deve preencher nome, email, telefone e bônus do segurado | X |   |
| Cadastrar | Cadastrar segurado e voltar para página principal do sistema| X |   |
___________________________________

| Setup de Teste - TS006-1 - Criação Seguro                      | Resultado Esperado   | P | F |
|------------------------------------------|------------------------------------|---|---|
| Digitar Dados   | Corretor deve selecionar segurado, adicionar do que rata-se o seguro, valor e apólice  |  |X   |
| Cadastrar | Corretor deve confirmar o cadastro do seguro| X |   |
____________________________
| Setup de Teste - TS006-02 - Criação Seguro                          | Resultado Esperado   | P | F |
|------------------------------------------|------------------------------------|---|---|
| Digitar Dados   | Corretor deve selecionar segurado, adicionar do que rata-se o seguro, valor e apólice  | X |   |
| Cadastrar | Corretor deve confirmar o cadastro do seguro| X |   |
_____________________________


| Setup de Teste - TS010-02 -  Envio de email sobre aviso de vencimentos     | Resultado Esperado   | P | F |
|------------------------------------------|------------------------------------|---|---|
| Segurado com CNH vencendo em 10 dias verifica email   |Email é recebido| X |  |
__________________________________________

| Setup de Teste -  TS010-01 -  Envio de email sobre aviso de vencimentos      | Resultado Esperado   | P | F |
|------------------------------------------|------------------------------------|---|---|
| Segurado com CNH vencendo em 10 dias verifica email   |Email é recebido|  |X  (Rede PUCRS havia bloqueado porta do email) |

_____________________________________________
| Setup de Teste - TS007-01 - Visualização de seguros de um segurado     | Resultado Esperado   | P | F |
|------------------------------------------|------------------------------------|---|---|
|Corretor faz login em sua conta  |Login realizado com sucesso| X |  |
|Corretor abre aba seguros   |Seguros dos segurados aparece em tabela contendo todos segurados e seus respectivos seguros| X |  |